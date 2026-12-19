> 本文是对 Anthropic / Claude 文章《Building always-on agents》（William Hu，2026-11-13）的中文总结，按“结论先行 + 实现细节 + 参考资料”整理。

## 一句话结论

“永远在线”的 Agent **并不是真的一直运行**，而是“长时间休眠、被事件短暂唤醒、跑完一个 run 再睡去”的无限循环；要让这个循环可靠运转，需要五个后端原语：**事件收件箱（Inbox）、定时器（Timers）、记忆（Memory）、权限（Permissions）和发件箱（Outbox）**。模型负责 agent loop，而产品的稳定性、主动性和安全感主要由这层外围架构决定。

## 先记住这张全景图

```text
什么唤醒 run          一次 run 依赖什么              run 结束后
Timers ──到期──► Event Inbox ──► Run（在 Session 中）──► Outbox ──► 用户
                     ▲              │  ▲                    │
                     │              ▼  │                    │
                  用户回复等事件    Memory  Permissions      延迟调用/审批
                     └──────────── 结果再作为事件回到 Inbox ──┘
```

- 每个 run 都由 inbox 中的一个事件启动（用户消息、webhook、定时触发等）。
- 需要延续上下文的事件（如用户回复）**恢复已有 session**；其他事件开启新 session。
- run 中读写记忆、逐次过权限检查；结束后向 outbox 写消息，或发起一个被延迟的工具调用。
- run 可以设置 follow-up 定时器；用户的回答最终又作为新事件回到 inbox，形成闭环。

---

## 一、底层循环：Run、Session 与休眠

- **Run**：Agent 收到事件、执行任务、保存结果的一次短暂工作周期。
- **Session**：承载这次工作的消息与工具调用记录（transcript）。
- run 结束后 Agent 不消耗 token，直到下一个事件到来。

文章提到，这一轮 always-on Agent 回潮有两个模型侧原因：新模型对“何时该自主行动、何时该找人确认”的判断更可靠；同时长程任务的推理成本明显下降（文中称 Opus 5.5 在某长程编码基准上，每个解决任务的成本比 Opus 5 低 78%，而普通工作负载约低 40%）。

## 二、五个核心原语

### 1. Event Inbox：所有触发源的唯一入口

不要让每个事件源直接调用 Agent。并发事件会启动互相竞争的 run，进程崩溃还可能丢事件。正确做法是：

- 一张持久化的事件表（通常是关系型数据库），每个事件追加为一行；
- 一个 HTTP handler 负责快速写入并唤醒 worker；
- 一个后台 worker 拉取 pending 事件、执行 run、完成后标记 done。

关键工程规则：

1. **Handler 快速 ACK**：webhook 提供方会把慢响应判为失败；轻量校验可以做，但 prompt injection 等深度检查放到 run 内部。
2. **Inbox 是唯一事实来源**：worker 被唤醒后先从库里拉最新事件；worker 中途死掉，新 worker 可以重试同一事件。
3. **同一 inbox 同时只有一个活跃 worker**，避免重复执行和互相覆盖。run 进行中到达的新事件，可以并入当前 run、留给下一轮，或中断重启。
4. **批量合并事件**：用户连续发多条消息时合并成一次 run，只回复一次。
5. 用事件源的唯一 ID 做幂等去重；建议初期“每用户一个 inbox”，需要更高并行度再拆分。

### 2. Timers：让 Agent 主动行动

定时器分两类：

| 类型 | 含义 | 例子 |
| --- | --- | --- |
| **Follow-up（跟进）** | Agent 给自己设的一次性截止时间 | “18:00 检查对方是否回复” |
| **Schedule（日程）** | 按固定节奏重复的任务 | 每天 9 点生成简报 |

定时器独立建表，与 inbox 分开：**inbox 只放“已经可以处理”的事件，timer 放“还没到点”的时间承诺**。Schedule 还要记录重复规则和下一次触发时间。

定时器本身不会直接启动 run，而是由 scheduler 轮询：

1. 扫描到期 timer；
2. follow-up 标记完成，schedule 更新到下一次时间；
3. 往 inbox 写入一个事件并唤醒 worker。

调度器可以自建，也可以使用持久化执行引擎。

### 3. Memory：跨 run 延续身份、任务和教训

Always-on Agent 由大量离散 run 组成，记忆是连续性的来源。记忆同样需要独立持久化（数据库或对象存储上的“文件目录”），不能只存在 worker 本地。

一条经验法则：**只存 Agent 无法重新查到的东西。** 如果信息已经存在于 issue 系统等外部工具中，记忆里保存指针即可，而不是复制一份会过期的内容。

推荐的最小文件结构：

| 文件 / 目录 | 存什么 | 加载方式 |
| --- | --- | --- |
| `instructions.md` | 用户对 Agent 行为的明确指令 | 每次 run 全量加载 |
| `index.md` | `notes/` 与 `progress/` 的索引 | 每次 run 加载 |
| `reported.md` | 已经告诉过用户的内容，避免重复 | 每次 run 加载（或加载最近几条消息） |
| `notes/` | 用户画像、偏好、被纠正过的点，小而聚焦的文件 | 需要时按索引读取 |
| `progress/` | 每个进行中任务的进展、已完成与待办 | 一任务一文件，需要时读取 |

运行期还可以加入 **Dreaming**：在空闲时回顾历史 session，替换过期条目、发现跨多个 run 才显现的模式。

上下文窗口方面：

- 每次 run 都要承担 system prompt、工具定义和记忆文件这些“固定开销”，应保持精简并使用 prompt caching 降本。
- 新 session 只带这些开销和本次触发事件；旧 session 会恢复历史消息与工具调用。
- session 过长时，压缩旧消息或重开 session 都会丢失细节，因此**需要长期保留的内容必须在过程中写入记忆**，而不是指望压缩。

### 4. Permissions：无人值守下风险最高的一层

Always-on Agent 持有用户授权，且默认在无人监督时运行。每个工具调用都要在“自动执行 / 阻断 / 等待批准”之间做决定。三个常用组件：

- **凭证代理（Credential proxy）**：Agent 环境不直接持有密钥，请求先发到代理，由代理注入真实凭证后转发。
- **自动模式（Auto mode）**：用分类器审查高风险动作并拦截危险操作，让模型换更安全的方案；但最重要的决定仍需人工确认。
- **延迟工具调用（Deferred tool call）**：需要澄清或审批时，hook 可以挂起调用、结束当前 run 并保存现场；通过交互卡片向用户请求输入，用户的回答作为 inbox 事件启动新 run、恢复被挂起的 session。等待期间 worker 可以处理其他事件，不会被阻塞。

### 5. Outbox：交付结果，而不是直播每一步

普通对话 Agent 把思考和工具调用流式展示给用户；后台运行的 always-on Agent 更适合只交付“结果和少量关键细节”。

一个 run 只有三种结局：

1. 向 outbox 发送一条消息；
2. 判断没有值得打扰用户的内容，不发送；
3. 通过延迟工具调用请求权限或补充信息。

初期一个直接发送的 `send` 工具往往就够了；只有在需要**控制消息节奏、错误恢复、重试和多渠道分发**时，才需要正式的 outbox 表 + dispatcher。

消息频率需要用评测调优：发得太多是噪音，发得太少会漏掉重要事项。文章的建议是**默认从安静开始，用可靠表现逐步“赢得”更多打扰用户的权限**。

## 三、Managed Agents 与自建的取舍

文章以自建（Messages API / Agent SDK）为主线，同时给出 Claude Managed Agents 的对应能力：

- **记忆**：托管 memory store，跨 run 同步、版本化，可设为只读（处理不可信外部内容时尤其重要），并支持研究预览阶段的 Dreaming。
- **有状态执行**：harness、sandbox、session 日志解耦；sandbox 挂了可以重建，harness 挂了可以从日志最后一个事件恢复。
- **安全**：vault 管理凭证，权限策略审查危险动作并支持延迟调用。
- **定时器**：schedule 类周期任务可用 scheduled deployment 直接启动 session；但 follow-up timer、inbox、outbox 通常仍需自己实现。

选型上，文章建议**绝大多数系统先从单 Agent 开始**，只有任务广度确实足以抵消额外 token 与协调成本时，再拆成多 Agent。

## 四、可以直接落地的检查清单

- [ ] 所有触发源（webhook、定时、后台任务、用户消息）都写入同一个持久 inbox，而不是直接调用 Agent。
- [ ] 事件有唯一 ID、状态字段、重试与死信处理；同一 inbox 串行消费。
- [ ] follow-up 与 schedule 分表，scheduler 轮询后转成 inbox 事件。
- [ ] `instructions.md`、记忆索引、已发送记录保持精简；细节按需读取。
- [ ] 外部系统只存指针；任务进展实时落盘，不依赖 session 压缩。
- [ ] 密钥走代理；高风险动作有分类器拦截和人工审批；审批通过“延迟调用 + 事件恢复”实现，不阻塞 worker。
- [ ] 出站消息有频率控制与失败重试；默认少打扰。
- [ ] 为“事件重复、worker 崩溃、定时器重复触发、审批超时”准备幂等与恢复测试。

## 参考资料

1. Anthropic / Claude — [Building always-on agents](https://claude.com/resources/articles/building-always-on-agents)（原文，2026-11-13）
2. Anthropic — [The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory)（记忆分层与 Dreaming）
3. Claude Code Docs — [How Claude remembers your project](https://code.claude.com/docs/en/memory/)（`MEMORY.md` 索引与加载限制）
4. Letta — [Sleep-time Compute](https://www.letta.com/blog/sleep-time-compute)（空闲期整理上下文的思路来源）
5. Claude Cookbook — [Dreaming with a dynamic workflow](https://platform.claude.com/cookbook/managed-agents-cma-dreaming-with-a-dynamic-workflow)（自建记忆整理工作流）
