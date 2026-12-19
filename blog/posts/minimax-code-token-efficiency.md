> 本文是对 MiniMax Code 技术报告《MiniMax Code: Harness Engineering for Agent Efficiency》（2026-12-08 arXiv，中文解读见沙丘社区）的整理。数据与结论主要来自 MiniMax 官方报告，属于厂商自评，阅读时建议结合评测口径一起看。

## 一句话结论

当底层模型能力跨过门槛后，Agent 的竞争焦点从“模型聪不聪明”转向 **Harness（外层运行框架）的通用效率**：MiniMax 把“模型 + Harness”当作一个整体，只优化 `效率 = 交付的有效工作 / 付出的稀缺成本`，并把成本从 token 扩展到**人的注意力**和**经验复用**，形成 Token、Attention、Leverage 三层框架；其公布的 230 任务盲测中，MiniMax Code 与 Claude Code 质量统计接近（57.59% vs 58.18%），但单任务 token 少约 57%、加权成本低约 55%。

## 核心要点

1. **效率有两条硬约束**：失败任务消耗的成本照样计入分母，不能靠“放弃难题”刷低消耗；优化不能以降低交付质量为代价。
2. **最大的隐性开销是“上下文税”**：Agent 每推进一步都要重新发送系统前缀、工具定义和不断累积的历史，输入量随步数近似平方膨胀。
3. **四个具体省 token 手段**：Window Freeze（固定前缀命中缓存）、Compact History（压缩冗长工具输出）、Tool Search（工具按需检索而非全量内联）、Multi-step Programs / PTC（用一段程序批量执行多步操作，减少模型请求轮数）。
4. **浏览器与桌面场景收益最大**：报告称 Browser 任务请求数 132 → 26、token 15.9M → 1.43M；Desktop 任务请求数 439 → 79、token 129.7M → 16.9M。同一套机制在三个模型上有 1.8×–3.5× 的效率提升，说明优化的是交互结构而非给单一模型打补丁。
5. **注意力也是成本**：Coordinator + Worker 架构让主 Agent 只做意图理解、任务拆分和验收，Worker 在独立会话执行，仅关键决策找人；可拆分任务用“强模型协调（约 10% token）+ 便宜模型执行（约 90% token）”，强一致复杂任务则用强模型端到端。
6. **复用产生复利**：跑通的流程沉淀为 Skills、Plugins、Mini Apps；工具懒加载降低了封装新能力的上下文成本，报告称新能力的“回本复用次数”降低约 23 倍。

---

## 一、评测口径：数字该怎么读

报告称在统一底层模型（M4）、统一自动判分器下，对 8 款主流 Harness 使用官方默认配置，在 230 个覆盖软件工程、终端、浏览器/桌面操作和深度检索的任务上盲测。

| 指标 | MiniMax Code | Claude Code |
| --- | --- | --- |
| 得分 | 57.59% | 58.18% |
| 候选 token 总量 | 4.755B | 11.092B |
| 单任务 token（图中口径） | 约 20.7M | 约 48.2M |
| 单任务 token 变化 | **−57.1%** | 基准 |
| 加权成本变化 | **−55.1%** | 基准 |

报告的关键说法是：前六名分差仅 1.31 个百分点，MiniMax Code 与最高分 Claude Code 在统计上无显著差异，并且位于“得分—token”帕累托前沿——没有对手能用更少 token 拿到更高分。

需要注意：

- 这是**同一模型、不同 Harness** 的对比，结论不能外推到其他模型或真实生产流量。
- 自动判分、任务集、默认配置和成本权重都由厂商定义；“统计无显著差异”的具体检验方式需查论文附录。
- 成本数字依赖模型单价与加权方式，token 少不等于最终账单一定同比例下降（缓存命中、输出 token、工具调用计费都可能影响）。

## 二、目标函数与三层效率

MiniMax 没有把 Harness 当作“功能套壳”，而是定义：

```text
Efficiency = 交付的有效工作（accepted work） / 稀缺资源成本（scarce resource）
```

并设置质量门槛（quality gate）：不允许用更低完成率换取更低消耗，也不允许通过跳过困难任务美化均值。

围绕“人”，效率被拆成递进的三层：

```text
1. Token Efficiency      替人类省算力账单
   Prefix Freeze · Tool Search · PTC · CU/Batching
            │ 更瘦的上下文 → 更长的自主运行
            ▼
2. Attention Efficiency  替人类省盯屏与切换
   Coordinator · Non-blocking · Self-check
            │ 释放注意力 → 把流程打包复用
            ▼
3. Leverage Efficiency   替人类攒复利
   Skills · Plugins · Mini Apps · Shared Context
```

### 1. Token Efficiency：拆掉重复付费

标准多轮 Agent 循环中，第 N 次请求的输入包含：

- 每轮不变的 system prompt；
- 全量工具定义；
- 前 N−1 轮的消息与工具输出；
- 本轮新增输入。

因此历史部分随轮次累积，长任务的输入 token 增长接近 O(N²)。报告给出的优化对应关系：

- **Window Freeze / Prefix Freeze**：冻结系统前缀与工具区，使其稳定命中 prompt cache，避免每轮重新处理固定内容。
- **Compact History**：保留关键结果与决策，丢弃大段命令输出、网页快照等冗余转储。
- **Tool Search**：工具不全部内联，而是按任务检索加载；报告称输入 token 降低约 46.4%。
- **Multi-step Programs / PTC（Programmatic Tool Calling）**：让模型生成一段带循环、条件和批量操作的程序，一次完成多个动作，而不是“一步一请求”；报告称请求轮数降低约 28%–45%。
- **Batching 与 Semantic Diff**：把多个同类 UI 操作合并为一批，并只反馈界面的语义变化，而不是每步回传完整截图/DOM 噪声。

跨模型实验（M4、M3.1-Flash、DeepSeek-V4.1-Flash）均报告 1.8×–3.5× 的效率提升，这是“机制可迁移”说法的主要依据。

### 2. Attention Efficiency：减少“注意力税”

省 token 但需要人一直盯屏、复制报错、手动纠偏的系统，只是把算力成本转成了人的注意力成本。报告采用：

- **Coordinator + Worker**：协调者负责理解目标、拆解、验收；执行者在独立会话中干活，避免主上下文被细节淹没。
- **Non-blocking**：耗时任务后台运行，不阻塞用户与其他工作。
- **Self-check**：执行后自行验证结果，把常见纠错闭环在 Agent 内部，只在关键决策点找人。

在 111 个工程与知识工作任务上，他们给出的路由经验是：

- **可并行、可拆分的任务流**：强模型做 Coordinator（约 10% token）+ 便宜/快速模型做 Worker（约 90% token），性价比最优；
- **强全局一致性的复杂任务**：单强模型端到端，避免多 Agent 消息中转、状态不一致和协调 token 开销。

这与“多 Agent 不是默认答案”的业界共识一致：拓扑应由任务的耦合度决定。

### 3. Leverage Efficiency：让一次跑通变成长期资产

第三层关注复用：

- 把验证过的流程封装为 **Skill / Plugin / Mini App**；
- 通过 **Shared Context** 在任务和 Agent 间共享背景；
- Tool Search 的懒加载让“多封装一个工具”不必在每次会话都付出全量定义成本，从而降低新能力的盈亏平衡复用次数（报告称约 23 倍）。

这一层的逻辑是：单次任务省 token 是线性收益，可复用工作流的边际成本递减才是复利。

## 三、对自己做 Agent 的可执行启发

不必照搬其实现，但可以直接借鉴度量方式：

1. **先建成本台账**：按任务记录请求数、输入/输出 token、缓存命中率、工具调用次数、失败重试次数、人工介入次数；失败任务也计入成本。
2. **优先治理上下文税**：固定前缀以利缓存；工具定义按需检索；大输出先落盘/摘要，只把引用和关键结果留在历史里。
3. **减少模型轮数**：把可循环、可批量的操作写成程序或批处理工具，避免每个点击、每条记录都走一次模型推理。
4. **按任务耦合度选拓扑**：可拆分任务用“强协调 + 便宜执行”，强一致任务不要为了架构好看硬拆多 Agent。
5. **度量注意力成本**：统计人工接管率、纠错轮数、任务完成后的返工率；这些指标恶化时，token 下降可能是假优化。
6. **沉淀复用资产**：把反复出现的操作流程做成技能/脚本，并记录复用次数，用“节省的执行成本 vs 构建成本”判断是否值得封装。
7. **做受控对照**：一次只改一个机制（如开关 Tool Search、开关压缩），在同一任务集上比较质量与成本，避免凭体感判断。

## 参考资料

1. arXiv — [MiniMax Code: Harness Engineering for Agent Efficiency](https://arxiv.org/abs/2612.13801)（2026-12-08）
2. GitHub — [MiniMax-AI/minimax-code](https://github.com/MiniMax-AI/minimax-code)（MIT 开源）
3. 技术报告 PDF — [MiniMax_Code_Technical_Report.pdf](https://github.com/MiniMax-AI/minimax-code/blob/main/docs/MiniMax_Code_Technical_Report.pdf)
4. MiniMax Code 主页 — [code.minimax.cn/about](https://code.minimax.cn/about)
5. 沙丘社区中文整理 — [MiniMax Code 技术报告：以 Token 效率为唯一目标的 Agent Harness 实践](https://www.shaqiu.cn/tracking/engineering%3Aminimax%3Aminimax-code%3Aharness-efficiency-tech-report%3A20261209)
6. 第三方报道（数据交叉参考）— [Neurohive: MiniMax Code: Open Harness Twice as Lean as Claude Code](https://neurohive.io/en/news/minimax-code-open-source-agent-harness/)
