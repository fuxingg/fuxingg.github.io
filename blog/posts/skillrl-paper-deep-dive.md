最近刷到牧云在抖音发的一条 3 分钟论文解读视频（[原始分享链接](https://v.douyin.com/jdupQHxQ4Os/)），讲的是 NeurIPS 2026 论文 **SkillRL: Evolving Agents via Recursive Skill-Augmented Reinforcement Learning**（[arXiv:2602.08234](https://arxiv.org/abs/2602.08234)，本文核对的是 2026-10-07 修订的 v2 版本）。视频把一个偏强化学习的论文讲得很通俗：用「给下一位同学留一张纸条」比喻经验传递，用「生菜洗没洗」把成功轨迹和失败轨迹的区别讲得明明白白，15 个小节顺着问题往下推，看一遍就能明白它在解决什么问题。

不过视频定位是入门科普，很多关键归因和边界只能点到为止，个别地方还容易让人产生过高预期。这篇文章先接着视频的比喻把主线总结清楚，再对照 **论文 v2 全文（含附录表 1–5、Prompt 模板和 NeurIPS Checklist）** 以及 **官方开源代码 `aiming-lab/SkillRL`**（核对 commit `4d984d4`）逐条核查：哪些数字是论文怎么报的、89.9% 到底由哪几部分组成、代码和正文有哪些没对齐的地方，以及这篇论文 2026 年下半年发表后，社区后续工作又在补它的哪块短板。

论文基本信息先交代一句：作者来自 UNC Chapel Hill、UC San Diego、NEC Labs America、UC Berkeley、UC Santa Cruz 和芝加哥大学，共同一作 Peng Xia、Jianwen Chen，末位作者 Huaxiu Yao。官方在 2026-09-24 宣布被 NeurIPS 2026 接收为 Poster（[GitHub 仓库](https://github.com/aiming-lab/SkillRL)）。它的开源配套做得比较齐：[仓库](https://github.com/aiming-lab/SkillRL)里给了训练代码和初始技能库 JSON，Hugging Face 上公开了 [SFT 数据集 `Jianwen/SkillRL-SFT-Data`](https://huggingface.co/datasets/Jianwen/SkillRL-SFT-Data) 和 ALFWorld、WebShop、Search 三个任务的 SFT/RL 共 6 个 7B 权重（例如 [`Jianwen/Alfworld-7B-RL`](https://huggingface.co/Jianwen/Alfworld-7B-RL)）。

---

## 先给结论：值得读，但 89.9% 不能全记在「递归进化」头上

先用一句话概括 SkillRL 的本质：**它不改 GRPO 的优化算法，改的是策略在训练与推理时看到的上下文 `c`**。把噪声大、冗长的原始轨迹记忆，换成「通用原则 + 类别专用启发式」的分层技能库（SkillBank）；先用强教师（OpenAI o3）产出的示范数据做一轮 SFT 冷启动，教会 7B 小模型「怎么照着技能办事」；再用环境终态奖励跑 GRPO，同时根据验证集失败情况定期让教师往技能库里补新技能。

把视频主线和原文/源码核对完后，我认为最值得记住的是下面五条结论：

1. **它最准的洞察是「为什么给 RL 加更多记忆反而掉分」**。同样用 GRPO，Qwen2.5-7B 在 ALFWorld 上能跑到 **77.6%**，但加上 Mem0 记忆后掉到 **54.7%**，加 SimpleMem 也只有 **62.5%**；换成蒸馏后的分层技能库（SkillRL）则到了 **89.9%**。视频里「带哪张纸条」的比喻抓的就是这个核心：给策略塞原始流水账，往往是在干扰信用分配，而不是提供经验。
2. **真正的大头不是「训练中递归进化」，而是「o3 蒸馏出的初始技能库 + 冷启动 SFT」**。论文表 3 消融写得很清楚：完整模型 89.9%，**冻结技能库不做动态进化还有 84.4%**（差 **5.5** 个百分点）；去掉冷启动 SFT 直接掉到 **65.2%**，把技能库换回原始轨迹掉到 **61.7%**。视频把「固定技能库少 5.5 个点」单独拎出来讲是对的，但只看视频很容易以为 89.9% 主要靠递归进化滚出来。
3. **「与 GRPO 同为优化器，所以 +12.3% 直接归因于技能增强」这句话说得偏满**。SkillRL 相比裸 GRPO（77.6%）绝对提升了 12.3 个百分点，但它同时多了 o3 技能库、o3 生成的约 7.5k 条 SFT 冷启动数据、以及训练和推理时的技能文本注入；而且表 1 里 77.6% 的 `GRPO*` 带星号，是从 GiGPO 论文引用的复现值，不是同一套 SFT 初始化下「无技能 GRPO」的严格对照。论文还在 NeurIPS Checklist 第 7 项亲自勾选 **「No」——没有报告误差棒或统计显著性检验**。
4. **「自进化」目前离不开强外部教师，附录表 5 把这一点量化得很诚实**（视频完全没讲这张表）。让 Qwen2.5-7B **自己当教师**从自己的成败轨迹里提炼技能、生成 SFT 示范，ALFWorld 只能做到 **42.5%**（对比 o3 当教师的 89.9%）；换论文所称 1.1T 参数的 Kimi-K2.5 来自己提炼，不请 o3 也能从底座 71.2% 做到 **88.5%**。作者据此提出「技能抽象存在模型能力门槛」——这对落地选型极其重要：**7B 模型的技能库不是小模型自己悟出来的，主要是 o3 灌进去的。**
5. **论文 prose 和开源代码之间有至少 7 处可核实的差异**，包括：默认检索根本不是向量语义检索、通用技能并非全部带上、代码从不「精修」旧技能只追加、失败轨迹被截断到最后 5 步、新技能全被塞进了通用技能层等。如果你只读论文就去复现，会对 SkillBank 的增长结构和 prompt 内容感到困惑。第五节专门列了对照表。

下面按「为什么记忆会帮倒忙 → 技能怎么表示与检索 → 训练闭环怎么转 → 实验逐项核对 → 源码差异清单 → 社区后续怎么补短板」的顺序展开。文中未特别说明的数字均来自论文 v2 表 1–5 与附录 D；涉及代码行为的部分均指官方仓库 `main` 分支 commit `4d984d4`（2026-09-25）。

---

## 一、为什么给 Agent 加更多记忆，RL 反而掉分？

视频前 5 个小节的核心问题很直白：**Agent 记得越多，就做得越好吗？**

作者先用一个例子立住直觉。假设一个 Agent 前一次做「把洗好的生菜放在台面上」，任务失败，奖励是 0。传统记忆库（或朴素的经验回放）如果只看「这条轨迹发生了什么事」，容易原样存下一长串动作：`go to countertop 1` → `go to fridge 1` → `open fridge 1` → `go to sink 1` → `put lettuce 1 in sink 1` → …。它既可能冗长绕路，也可能在「没洗就放台面」的关键失败点上毫无警示。

视频里把它比作两张纸条：

- **纸条 A（原始轨迹 / 原始记忆）**：前一次完整搜索流水账，比如「我翻了餐桌、翻了柜子、最后打开冰箱才找到目标」，或者「我拿出生菜直接放在了桌上」。你让下一个同学照着抄，很容易把「那次碰巧的房间布局、容器编号、多余动作」当成标准流程。
- **纸条 B（提炼后的技能 / 失败教训）**：不写流水账，写可复用的策略——「看到目标直接拿；没看到先去冰箱里找」；对失败案例则写成「未清洗直接放置会导致任务失败；任何摆放清洁类物品前，先确认已在 sink 清洗」。

把这套比喻落到论文 3.1 节的公式上，就是让 base agent（**Qwen2.5-7B-Instruct**）先在环境里跑 rollout，按终态奖励把轨迹分成两堆：成功轨迹集 `T+`（`r = 1`）与失败轨迹集 `T-`（`r = 0`），再分别交给教师模型 `M_T`（论文指定为 **OpenAI o3**）蒸馏：

<div class="eq">
<span class="row">成功模式：s<sup>+</sup> = M<sub>T</sub>(τ<sup>+</sup>, d)　　失败教训：s<sup>−</sup> = M<sub>T</sub>(τ<sup>−</sup>, d)</span>
<span class="cap">d 为任务描述。成功轨迹提炼关键决策点、推理依据和可泛化战略模式；失败轨迹压缩成简短失败教训，按原文要求包含四点：失败点（failure point）、错误推理/动作（flawed reasoning/action）、本应怎么做（what should have been done）、预防同类失败的一般原则。注意：从成功与失败两类轨迹分别蒸馏，本身就是这篇论文比很多「只存成功经验」的记忆方法更细致的地方。</span>
</div>

### 1.1 用原文表 1 看「记忆 + GRPO」到底掉了多少分

视频里重点引用了 ALFWorld 的三组数：GRPO **77.6%**、Mem0+GRPO **54.7%**、SimpleMem+GRPO **62.5%**。把论文表 1 里其他方法也拉出来看，画面会更完整（下面 `*` 号沿用原文标记，表示论文引自 GiGPO 文献 [8] 的结果）：

| 方法（底座均为 Qwen2.5-7B 档） | 类型 | ALFWorld All (%) | WebShop Score | WebShop Succ. (%) |
| --- | --- | --- | --- | --- |
| Qwen2.5-7B-Instruct（裸模型） | 无训练 | 14.8 | 26.4 | 7.8 |
| GPT-4o（闭源参考） | Prompt 直跑 | 48.0 | 31.8 | 23.7 |
| Gemini-2.5-Pro（闭源参考） | Prompt 直跑 | 60.3 | 42.5 | 35.9 |
| Mem0 | 记忆外挂 | 33.6 | 23.9 | 2.0 |
| ExpeL | 经验反思记忆 | 46.3 | 30.9 | 11.2 |
| GRPO* | 强化学习 | 77.6 | 79.3 | 66.1 |
| MemRL | 记忆 + RL | 21.4 | 29.5 | 9.2 |
| EvolveR | 经验演化 + RL | 43.8 | 42.5 | 17.6 |
| Mem0 + GRPO | 记忆 + RL | 54.7 | 58.1 | 37.5 |
| SimpleMem + GRPO | 记忆 + RL | 62.5 | 67.8 | 46.9 |
| **SkillRL（本文方法）** | **技能增强 RL** | **89.9** | **85.2** | **72.7** |

这里有两个先要说清的口径问题，免得后面读二手解读被绕晕：

- **WebShop 有两列指标：`Score` 和 `Succ.`。**`Score` 是购买目标与商品选项匹配程度的综合得分，`Succ.` 才是完全买到合格目标商品的成功率。视频把 SkillRL 的 **72.7% 叫「成功率」是对的**——它对应表 1 的 `Succ.` 列，表 3 表注也写明是 `Average success rate`；反倒是论文 §4.2 正文某处把 72.7% 混在得分语境里提了一嘴，部分二手转载跟着写成了 average score。做横向对比时一律用 `Succ.` 对 `Succ.`。
- **摘要里的「outperforming strong baselines over 15.3%」不是统一加 15.3 个百分点**。SkillRL 在 ALFWorld All 上比 `GRPO*` 高的是 **12.3 个百分点**（77.6 → 89.9，若按相对增幅折算约为 15.85%）；Heat 子项 74.7 → 90.0 恰好是 +15.3 个百分点。引用摘要数字时别把「百分比」和「百分点」混用。

### 1.2 三个原因解释「记忆进 RL 为什么容易反噬」

只看数字还不够，结合原文机制分析（以及仓库代码里继承自 verl-agent/GiGPO 的环境设置），至少有三种机制在同时起作用：

**第一，上下文里的「实例捷径」稀释了通用策略。**RL 要学的是在未见状态 `o≤t` 下该怎么行动，而原始轨迹记忆把上一次具体场景的细节（特定的柜台名、容器名、甚至某次成功的偶然路径）塞进当前上下文。模型在训练中会被奖励强化「抄近道匹配当前 prompt 里的文本线索」，一旦换成没见过的布局或干扰项，之前死记硬背的动作序列就会失效。这也是作者把记忆内容从「当时具体做了什么」抽象成「什么条件下该遵循什么原则」的原因。

**第二，检索器不在梯度回路里，检索错误却让策略参数背锅。**这点论文没有展开成大道理，但对做 RL 的人非常关键。GRPO 的优势函数只根据轨迹终态奖励 `R_i` 计算：如果检索模块给当前任务拉回几条不相关、甚至互相矛盾的原始记忆，导致策略这次走偏拿了 `R = 0`，策略梯度照样去惩罚这次输出的动作 token——**尽管策略只是被烂上下文带偏了**。MemRL（21.4%）和 Mem0+GRPO（54.7%）在 Table 1 里的低分，本质上就是「外部记忆参与决策、但不承担参数更新责任」的典型症状。第六节讲到的后续工作（SkillRubricsRL、TalentRL）几乎都在正面处理这个信用分配问题。

**第三，上下文长度和方差。**原始轨迹越长、检索条数越不稳定，prompt 越长且噪声比例越高。论文图 4 对比了「原始记忆检索」和「技能库」两种 prompt 的平均长度：原始记忆平均约 **1,450 tokens** 且上下波动明显，技能库 prompt 平均在 **1,300 tokens 以下**。

关于 token 压缩，这里专门提醒一句，因为原文不同位置出现了三个看起来像、其实完全不同的数字：

- 正文 §3.2 写蒸馏有 **「10–20× token compression」**：这是拿「单条原始交互轨迹（几十步观察+动作）」和「单条压缩后的技能文本」比的直觉倍数；
- GitHub README 的 Key Features 写的是 **「10-20% token compression」**；
- 论文图 4 实测的**整个 prompt 长度**对比，则是从平均约 1,450 tokens 降到不足 1,300 tokens，平均减少约 **10.3%**。

为什么差这么多？因为蒸馏能把单条长轨迹压成一两句话（单条层面确实可能有 10 倍以上压缩），但**真正拼进 system prompt 的不止一条技能**，还有通用技能、类别技能、易错点以及最近几步的交互历史，所以整体 prompt 开销只省了大约十分之一。把「10–20×」理解成线上推理 prompt 或训练 rollout token 成本下降 10–20 倍，是严重误读。

---

## 二、技能长什么样，SkillBank 怎么组织和检索？

视频第 07、08 小节讲了两件事：一条技能有三个部分（名称 name、原则 principle、适用条件 when），技能库分「每次都读的通用技能」和「按需挑着读的专用技能」。对照原文与代码，设计思想确实如此，但字段细节和实际拼进 prompt 的内容有不少值得工程师知道的微调。

### 2.1 真实技能 JSON：比正文多一个 `skill_id` 和一层 `common_mistakes`

论文正文说每条技能包含名称、`principle`（一两句话的原则）和 `when_to_apply`（适用条件）。在官方仓库 `memory_data/alfworld/claude_style_skills.json` 里，真实存储的字段如下（下面三条均从仓库原文件原样摘录）：

```json
{
  "skill_id": "gen_001",
  "title": "Systematic Exploration",
  "principle": "Search every plausible surface or container exactly once before revisiting; prioritize unopened or unseen locations to cover the whole room methodically.",
  "when_to_apply": "Anytime the goal object count is not yet met and unexplored locations remain."
}
```

- 字段名在代码和 JSON 里叫 **`title`**，不是正文说的 `name`；外加一个 `skill_id` 用于去重和追踪（初始通用技能是 `gen_001` 这类，任务专用是 `cle_001` 这类，动态生成的新技能统一编号 `dyn_001`、`dyn_002`…）。
- 除了 `general_skills`（列表）和 `task_specific_skills`（按类别 key 分桶的字典），JSON 顶层还有第三个键 **`common_mistakes`**，论文主公式的 `S = S_g ∪ ⋃ S_k` 里没给它画位置。一条 `common_mistakes` 长这样（`err_001` 节选要点）：`mistake_id` 为 `err_001`，`description` 是「反复重访已经搜过的位置或容器」，`why_it_happens` 是「缺乏显式探索记录导致局部打转」，`how_to_avoid` 则给出对应的规避做法。

仓库自带的初始技能库规模也要和正文对一下账：

- 正文 §4.3（图 3 说明）写：初始 **55 条**技能（12 general + 43 task-specific），训练到 Step 150 增长到 **100 条**（20 general + 80 task-specific）。
- 仓库当前自带的 ALFWorld JSON 实测是 **12 条 general + 32 条 task_specific（6 个类别）+ 11 条 `common_mistakes`**。把三个键加起来 `12 + 32 + 11 = 55`（代码里的 `__len__()` 正好就是把这三个键相加），而 `32 + 11 = 43` 也刚好是正文里的专项数。WebShop JSON 则是 15 general + 39 task_specific（7 个类别）+ 12 mistakes。
- 一个合理的猜测是，作者在数图 3 的初始规模时把 11 条 `common_mistakes` 算进了「43 task-specific」（或者论文实验初版 JSON 与仓库后来清理过的 JSON 略有不同）。无论哪种原因，**复现时以你实际加载的 JSON 文件为准，不用纠结 43 这个数字**。

### 2.2 检索公式 vs 代码里的两种真实模式

论文 3.2 节给的形式化很整齐：

<div class="eq">
<span class="row">S<sub>ret</sub> = TopK({ s ∈ S<sub>k</sub> : sim(e<sub>d</sub>, e<sub>s</sub>) &gt; δ }, K)</span>
<span class="row">a<sub>t</sub> ~ π<sub>θ</sub>(a<sub>t</sub> | o<sub>≤t</sub>, d, S<sub>g</sub>, S<sub>ret</sub>)</span>
<span class="cap">原文式 (4)、式 (5) 的写法：按任务描述向量 e_d 与技能向量 e_s 的相似度（过滤大于阈值 δ 的项）取 Top-K 专项技能，再叠加「始终全量提供」的通用技能 S_g。注意这里的 δ 是相似度阈值，而 §3.3 讲进化时又用同一个字母 δ 表示「成功率触发门槛 0.4」——原文符号复用了同一个 δ，读公式时容易打架。</span>
</div>

但打开 `agent_system/memory/skills_only_memory.py`，你会发现默认行为比公式朴素得多，代码支持两种模式（README 默认配置 `retrieval_mode` 是 **`"template"`**）：

**1. Template 模式（默认，官方 `run_*.sh` 脚本用的就是它）**
- **不加载任何向量模型**。用 `_detect_task_type(task_description)` 按硬编码关键词判断任务类别。比如 ALFWorld 里：目标串包含 `'look at'` 且包含 `'under'` 就判为 `look_at_obj_in_light`；含 `'clean'` 判为 `clean`；含 `'heat'` 判为 `heat`；含 `'cool'` 判为 `cool`；含 `'examine'` 或 `'find'` 返回 `examine`；其余默认落到 `pick_and_place`。WebShop 也是按 `shirt/dress` → `apparel`、`shoe/boot` → `footwear` 这类关键词硬匹配的。
- **通用技能只取 `top_k` 条（默认 `top_k=6`），不是全带**：静态通用技能按 JSON 文档顺序取前几条填满预算；凡是 `skill_id` 以 `dyn_` 开头的动态新增通用技能，**无条件全部排在最前面带上**，剩下的名额（`max(0, top_k − len(dynamic))`）才留给静态通用技能。这意味着一个很容易踩的坑：**一旦动态技能涨到 6 条以上，静态初始通用技能会被挤出 prompt（最多只能挤剩 0 条）**。不过它们仍然保留在 SkillBank JSON 里，并没有被删除。
- **任务专用技能直接拿该类别的全部条目**（只要没额外设置 `task_specific_top_k`）。所以默认情况下根本不存在「按相关性挑前 6 条专项技能」，而是「判定你是哪一类，就把这一类所有专项条目都塞进去」。

**2. Embedding 模式（README 单独给了一段启动参数）**
- 用 `Qwen/Qwen3-Embedding-0.6B`（通过 `sentence_transformers` 加载）把 `title + principle + when_to_apply` 拼成一段文本预先算好向量，运行时对任务描述编码算余弦相似度。
- **通用技能和任务专用技能是分开各取 Top-K**：通用取前 `top_k` 条，专项**跨所有类别**取前 `task_specific_top_k` 条（不填时默认同 `top_k`，示例里给的是通用 6、专项 5）。
- **纯 `np.argsort` 取前 k 个，没有代码实现式 (4) 的相似度阈值过滤**。每次动态 `add_skills` 后会把预计算的向量缓存置空（`_skill_embeddings_cache = None`），下次检索时重算全部技能向量——库不大时不慢，但技能库越涨越大后每次更新都会多一笔重编码开销。

### 2.3 真正拼进 system prompt 的文本，连 `when_to_apply` 都不是全带

最后还有一个读代码才能看到的细节。`SkillsOnlyMemory.format_for_prompt()` 返回的字符串会替换附录 Prompt A.1 系统模板里的 `{retrieved_memories}` 占位符，实际拼出来是三个固定小节（示意格式，标题和斜体标记与代码一致）：

```markdown
### General Principles
- **Systematic Exploration**: Search every plausible surface or container exactly once ...
- **Immediate Acquisition**: As soon as a required object becomes visible and reachable ...

### Clean Skills
- **Phase-Ordered Plan**: Always execute clean tasks in the fixed sequence ...
  _Apply when: As soon as the goal specifies the object must be clean before placement._

### Mistakes to Avoid
- **Don't**: Agent repeatedly revisits the same already-searched locations ...
  **Instead**: Maintain an exploration map that records which rooms/containers ...
```

注意这三点：
1. `General Principles` 小节**只拼了 `title` 和 `principle`，把 `when_to_apply` 丢掉了**；只有任务专用技能小节才带 `_Apply when: ..._`。既然 JSON 里每条通用技能明明写了适用条件，格式化成 prompt 时却没渲染出来，这对通用原则的触发精度是个小损失——如果你自己改代码，顺手把通用技能的 `when` 也拼上是一行代码的事。
2. `Mistakes to Avoid` 永远只取 **`common_mistakes` 列表的前 5 条**（`[:5]`），不随任务类别变化，也从不因后面的技能进化而更新（初始 11 条只露出前 5 条）。
3. 外层 Prompt（附录 A.1）则是典型的 verl-agent 格式：给出任务目标、检索到的经验块、最近 `history_length` 步历史（配置默认 2）、当前观察和 `admissible_actions`（当前可行动作列表），强制模型先输出 `<think>...</think>` 推理，再输出 `<action>...</action>` 动作。

所以当你把 SkillRL 和今天 Claude Code / Codex 生态里的「SKILL.md 技能包」对比时，要看到它们的一个本质差异：**SKILL.md 通常靠模型自己在上下文里判断该不该加载，而 SkillRL 这里的「技能检索」默认就是外部代码按关键词分类后直接注入 system prompt**，模型并没有一个 `load_skill` 工具去主动拉取或拒绝某条技能。

---

## 三、训练闭环：o3 冷启动 SFT、GRPO 与递归进化到底怎么串起来？

这一节对应视频第 09–12 小节。视频把「怎么教 Agent 用好技能（情境-动作示范 + SFT）→ 为什么同一件事试好几次（组内比较）→ 技能库能不能跟着进步」讲得挺顺。我们按原文 3.3 节、算法 1、附录 Prompt 与训练代码把闭环接完整，先给一张重绘的全景图：

![](images/skillrl-pipeline.svg)

### 3.1 冷启动 SFT：既是 RL 的起点，也是 KL 锚点 `π_ref`

很多读者只看「Skill-augmented RL」这个名字，容易以为主要工作都在 RL 阶段，或者以为 o3 是 RL 训练时的奖励打分器（LLM-as-a-Judge）。**这两个理解都不对。**

**o3 不负责在线给动作打分。**RL 阶段的环境奖励完全来自环境自身的可验证终态——比如 ALFWorld 的文本环境封装 `agent_system/environments/env_package/alfworld/envs.py` 里，`compute_reward` 文本模式返回的就是 `10.0 * float(info['won'])`：游戏赢了给正奖励（训练聚合优势时表现为二值成功 1 / 失败 0），输了没有正分，非法动作再额外扣 `0.1`（`invalid_action_penalty_coef=0.1`）。o3 只出现在**离线造技能**和**低频造新技能/造 SFT 示范**的位置，从不进入单条 rollout 的奖励回路。这一点是 SkillRL 工程上非常干净、省钱的地方：训练时不需要像很多 rubric-based RL 那样每一步或每条轨迹都调一遍昂贵的教师 API 打分。

真正吃 o3 算力的三件事都在前期和每 5 步的进化点上：
1. 蒸馏初始技能库；
2. 在给定技能库的条件下，让 o3 生成「用上这些技能后应该怎么推理、怎么行动」的成功示范轨迹，组成冷启动 SFT 数据集 `D_SFT = {(d_i, S_i, τ_i^*)}`，用 LLaMA-Factory 做交叉熵微调（表 4：学习率 `1e-4`、batch size `16`、3 个 epoch）；
3. 训练中每次触发进化时，把失败轨迹交给 o3 复盘。

附录 Prompt C.1/C.2 规定了 SFT 数据的合成方式：教师拿到技能后，被要求生成**展示正确运用这些技能的推理轨迹**（不是把技能原样复读一遍，而是让 `<think>` 里的推理逻辑体现出技能的指导）。这就解释了为什么冷启动 SFT 必不可少：没有经过 SFT 的 7B 底座连 `<think>` 里按什么结构拆解目标、怎么对齐 `<action>` 格式都不熟（裸模型 ALFWorld 只有 14.8%），直接往 system prompt 塞技能文本，模型读得懂也不一定会照做。

微调得到的策略记作 `π_θsft`。原文 §3.3 明确交代：**后续 GRPO 的参考策略 `π_ref` 就是 `π_θsft`**（而不是最初的 `Qwen2.5-7B-Instruct`）。含义很直接：RL 在探索新策略的同时，用 KL 散度把它拉在「SFT 教好的技能使用方法」附近，防止 RL 为了短期分数把刚学会的按技能行动习惯冲掉。代码脚本里也对应开了 `actor_rollout_ref.actor.use_kl_loss=True`、`kl_loss_coef=0.01`、`kl_loss_type=low_var_kl`、`algorithm.use_kl_in_reward=False`。

顺带核对一下公开数据量：论文表 4 写的是 Cold-Start SFT 样本数 `7,500 (AlfWorld) / 2,400 (WebShop)`。我们用 Hugging Face Dataset Server 查了官方发布的 `Jianwen/SkillRL-SFT-Data` 实际行数，得到：

- `alfworld` config：**7,486** 行（对应表 4 的约数 7,500）；
- `webshop` config：**2,553** 行（表 4 写的 2,400，实际公开数据多了 153 行）；
- `search` config：**1,214** 行（表 4 干脆没列 Search 的 SFT 条数，但 HF 数据集和 `Jianwen/Search-7B-SFT` 权重都是齐全的）。

三个子集都是 2 列的扁平问答对（对应仓库 `examples/sft_data_generation/postprocess/sharegpt_to_pairs.py` 把 sharegpt 对话转成 alpaca 对的步骤）。想复现 SFT 阶段，不需要再花钱调 o3 生成这批数据。

### 3.2 技能增强的 GRPO：优势函数没变，条件分布变了

原文式 (1)（以及式 8、9 的技能条件版本）和标准 GRPO 在数学结构上完全一样，区别只是上下文里多了检索到的技能：

<div class="eq">
<span class="row">A<sub>i</sub> = (R<sub>i</sub> − mean({R<sub>1</sub>, …, R<sub>G</sub>})) / std({R<sub>1</sub>, …, R<sub>G</sub>})</span>
<span class="row">J<sub>GRPO</sub>(θ) = E[ (1/G) Σ<sub>i=1..G</sub> min(ρ<sub>i</sub> A<sub>i</sub>, clip(ρ<sub>i</sub>, 1−ε, 1+ε) A<sub>i</sub>) ] − β D<sub>KL</sub>(π<sub>θ</sub> ‖ π<sub>ref</sub>)</span>
<span class="cap">其中重要性比 ρ<sub>i</sub> = π_θ(τ^(i) | d, S_g, S_ret) / π_old(τ^(i) | d, S_g, S_ret)（原文式 9 写为技能条件上的概率比）。G 是同一任务下采样的一组轨迹数，ALFWorld/WebShop 官方脚本 group_size=8（Search 脚本里是 4）。因为是组内相对优势，不需要单独训练 critic/value 网络，省显存；但代价也很直白：如果同一题的 8 条轨迹全成功或全失败，std 归一化后优势接近 0，这组样本提供不了区分好坏的梯度信号。</span>
</div>

这带出一个很有意思的机制（也是 SkillRL 能训得动的隐含条件）：在任务很难、裸策略成功率只有百分之十几的时候，如果组内 8 条全失败，GRPO 很难起步；而**技能上下文相当于给这 8 次采样加了一份「如何提高命中率」的提示**，让组内更容易同时出现成功样本和失败样本（比如 2 条做成、6 条做砸），组内有了奖励方差，优势 `A_i` 才非零，策略才有梯度可学。反过来，冷启动 SFT 又把基线拉到了一定水平之上，不至于一上来全组挂零。这就是为什么 SkillRL 把「SFT 冷启动 → 技能增强 GRPO」当成前后咬合的两步，而不是可随便拆掉的装饰。

### 3.3 递归进化：正文写得很丰满，代码做得很克制

视频第 11–12 小节把递归进化讲成一个非常美好的循环：智能体进步了 → 旧技能不够用了 → 看哪类任务成功率低 → 教师复盘失败 → 更新技能库 → 智能体继续进步。

论文 §3.3 正文把这套循环描述为：
1. 每次验证 epoch 监控各类别成功率 `Acc(C)`，仅对 `Acc(C) < δ`（这里 `δ` 是成功率阈值，`§4.1` 给出 `δ = 0.4`）的弱类别触发；
2. 从这些弱类别收集失败轨迹 `T_val^-`，按失败严重程度优先、再用 round-robin（轮询）抽样保持类别多样性（diversity-aware stratified sampling）；
3. 教师根据当前 `SkillBank` 做三件事：找出当前技能没覆盖的新失败模式、提出新技能补缺口、**对已被证明无效的旧技能给出改进建议（refine）**；
4. 用集合并更新：`SkillBank ← SkillBank ∪ S_new`（图 2 也标了 `Create New or Refine` 字样）。

但读 `verl/trainer/ppo/ray_trainer.py` 里的 `_update_skills_from_validation` 和 `agent_system/memory/skill_updater.py`，当前开源代码的实际流程要简单直接得多，我们把顺序原样列出来：

1. **触发频率与开关**：训练脚本里 `trainer.test_freq=5`（表 4 也写 `Validation interval = 5 Steps`），每 5 步在 `val_envs` 上跑一轮验证（验证环境规模 `val_data_size=64`）。只要 `success_rate` 字典里**至少有一个类别的成功率小于 `update_threshold`**（默认 `0.4`），就进入更新流程。
2. **失败轨迹怎么挑**：代码确实算出了 `low_success_tasks`（低分任务列表），但只打印到日志里；接下来调 `_collect_failed_trajectories(...)` 时**根本没把 `low_success_tasks` 传进去**。它只是把验证结果里所有 `score <= 0` 的样本按顺序收进列表，返回前 10 条（`failed[:10]`）——既没有按低分类别过滤，也没有 round-robin 跨类别均衡，更不是按严重程度排序（`score <= 0` 本身就是二值胜负线）。
3. **真正发给 o3 的文本还要再砍两刀**：`SkillUpdater` 的 `_build_analysis_prompt` 里写的是 `failed_trajectories[:5]`——**无论上游传进来 10 条还是更多，真正放进 prompt 的最多前 5 条**；每条轨迹只取**最后 5 步** `traj['trajectory'][-5:]`，且每步的 observation 字符串截断到前 **200 个字符**（`obs[:200]`），prompt 里附上一堆现有技能的 `title` 列表让模型别重复。
   - 这样做的好处是省钱省 token（每次复盘 prompt 开销很小），坏处也很直接：**很多失败根因发生在前 20 步**（比如一开始拿错了物体类型、没检查容器开关导致手一直拿着别的东西），只看最后 5 步，教师看到的往往只是「在台面前反复兜圈子」的表象，容易开出治标不治本的 skill。表 4 里那一行 `Max failures analyzed: 10 (SR < 0.4) / 5 (SR > 0.4)` 也和「只在 `Acc(C) < 0.4` 触发」的正文说法对不齐（代码里根本不存在 `SR >= 0.4` 时的 5 条分支，统统是 `failed[:10]` 再过 `[:5]`）。
4. **只产新技能、强制改号**：`SkillUpdater` 发给 Azure OpenAI（`self.model = "o3"`，`max_completion_tokens=2048`）的提示词和附录 Prompt B.1 一样，只要求 **`Generate 1-3 NEW actionable skills`**（输出 `skill_id, title, principle, when_to_apply` 的 JSON 数组），**没有任何让模型修改或精修旧技能的指令**。返回后，代码用 `_reassign_dyn_ids` 无视模型给的 ID，强制重编成当前未占用的 `dyn_NNN` 编号，再截断到 `max_new_skills`（默认 3）条。如果 API 调用抛异常或 JSON 解析失败，函数只 `print` 一句错误并返回 `[]`，训练继续跑、技能库原样不动。
5. **只追加到训练环境的通用技能层**：`ray_trainer.py` 两处调用入口写的都是 `add_skills(new_skills, category='general')`——**所有新技能都追加到 `general_skills` 末尾，不会分进 `task_specific_skills` 对应类别**。并且为了不在训练中途污染验证曲线，代码**只更新训练环境 `self.envs.retrieval_memory`，故意不更新 `self.val_envs.retrieval_memory`**（代码注释原文解释：避免把专门为验证集调出来的技能加进验证环境、抬高后续验证分数）。更新后的库会落盘保存为 `updated_skills_step{global_steps}.json`。

上面第 5 点直接解释了一个表面矛盾：为什么图 3 画的是「通用技能 12 → 20、任务专用 43 → 80（专项增长为主）」，而开源训练代码里新技能全加进 `general`？合理的解释是论文图 3 对应实验用的代码版本把新技能分类写进了对应桶，而当前开源仓库（2026-09-25 的 `main`）只保留了统一塞进 `general` 的实现。**如果你照当前仓库跑，会看到 `general_skills` 里的 `dyn_*` 条目不断增加（并且在 template 模式下它们永远插队注入、挤占静态通用技能的位置），而不是图 3 里画出的专项技能占比曲线。**

此外还有一个复现时值得留意的闭环问题：代码里演化出来的新技能只加给训练环境 `envs`，`val_envs` 一直拿着初始静态技能库在测；而 `updated_skills_step*.json` 虽然保存了下来，仓库里**没有任何脚本在训练结束后自动加载它去做一次独立测试集终评**（README 里 HF 权重卡也只写了「下载权重后跑 GitHub 上的 training scripts」）。这意味着：
- 如果你想复现表 1 的 89.9%，测试时用仓库初始的 `claude_style_skills.json` 和你自己训练演化保存的 `updated_skills_step150.json`，结果可能不一样；
- 更要紧的是评测隔离：代码里 `envs` 和 `val_envs` 默认都来自配置中的划分（ALFWorld 的 `ppo_trainer.yaml` 默认 `eval_dataset: eval_in_distribution`，对应 ALFWorld 的同房型验证集 `valid_seen` 划分，不是陌生房型的 `eval_out_of_distribution` / `valid_unseen`）。由于进化用的失败样本恰恰采集自 `val_envs` 跑出来的失败轨迹，**如果你最后把演化后的 `updated_skills_stepX.json` 加载回同一批/同一划分的场景去报最终成功率，这部分成绩就不是严格意义上的「对技能未见过场景的泛化」**。新技能没有直接进 `val_envs` 缓解了在线验证曲线作弊的问题，但最终离线报告时把 evolve 集和 held-out test 集分开，依然是必须自己守住的底线。这一点和我们之前写[《Agent 评测基准横评》](#/post/agent-evaluation-benchmarks)时强调的「回测集与线上集隔离」是同一个道理。

---

## 四、实验结果逐项核对：89.9% 的成色与边界

视频第 13、14 小节给了主结果和消融柱状图。下面把表 1、表 2、表 3 以及视频没讲的附录表 5、图 3/图 5 放在一起，把每个提升拆到具体来源。

### 4.1 ALFWorld 分任务拆解：优势来自难任务和长程状态跟踪

把 SkillRL 和最强的纯 RL 基线 `GRPO*`（77.6%）按六个子任务拆开看（表 1 原始数值）：

| ALFWorld 子任务 | GRPO* (%) | SkillRL (%) | 绝对差值 (pp) |
| --- | --- | --- | --- |
| Pick & Place（取放） | 90.8 | 97.9 | +7.1 |
| Look at Obj in Light（灯下查看） | 66.1 | 71.4 | +5.3 |
| Clean & Place（清洗后放置） | 89.3 | 90.0 | +0.7 |
| Heat & Place（加热后放置） | 74.7 | 90.0 | +15.3 |
| Cool & Place（冷却后放置） | 72.5 | 95.5 | +23.0 |
| Pick Two & Place（取两件再放置） | 64.7 | 87.5 | +22.8 |
| **Overall（六类总平均）** | **77.6** | **89.9** | **+12.3** |

这张表比单看 89.9% 更能说明「技能文本到底帮了什么忙」：
- 在 `Clean`（89.3 → 90.0，只差 0.7 个点）这种单一路径相对固定的任务上，GRPO 已经学得很熟了，技能文本几乎没增量；
- 收益最大的恰恰是视频里没细讲、论文 §4.2 点名的三类：**取两件（+22.8）、冷却后放置（+23.0）、加热后放置（+15.3）**——它们的共同点是**步骤序列更长、状态追踪更复杂、多阶段依赖更强**（比如取两件必须先确认第一件已稳妥收好或放置再去找第二件；冷却后放置容易忘「冷却」这个中间状态就直接送终点）。这也正好对应初始技能 JSON 里 `Phase-Ordered Plan`、`when_to_apply` 这类阶段排序和前置条件约束技能的作用场景。

作为参照系，纯 Prompt 的 GPT-4o 在 ALFWorld All 只有 48.0%、Gemini-2.5-Pro 是 60.3%——一个微调 + RL 过的 7B 开源模型在这类受限动作空间任务上超过通用闭源大模型直跑，在 2026 年的 verl-agent 系方法里已经是比较稳定的规律（GRPO* 的 77.6% 同样远超这两个闭源模型）。

WebShop 上，SkillRL 的 `Score = 85.2`、`Succ. = 72.7%`，对比 `GRPO*` 的 `Score = 79.3`、`Succ. = 66.1%`：成功率净增 **6.6 个百分点**，Score 净增 **5.9 分**。相比记忆增强的 Mem0+GRPO（Succ. 37.5%）和 SimpleMem+GRPO（Succ. 46.9%）差距则拉得非常开。

### 4.2 搜索增强 QA：平均分最高，但 OOD 不是全面碾压

论文表 2 在 7 个搜索问答基准上测泛化。训练只用 **NQ**（单跳）和 **HotpotQA**（多跳）两个数据集（标 `†` 为 in-domain），其余 5 个都是域外测试（标 `⋆`）：

| 数据集 | Search-R1 | ZeroSearch | EvolveR | SkillRL |
| --- | --- | --- | --- | --- |
| NQ † | 39.3 | 43.6 | 43.5 | **45.9** |
| TriviaQA ⋆ | 61.0 | 61.8 | **63.4** | 63.3 |
| PopQA ⋆ | 39.7 | **51.5** | 44.6 | 45.9 |
| HotpotQA † | 37.0 | 34.6 | 38.2 | **43.2** |
| 2Wiki ⋆ | 40.1 | 35.2 | **42.0** | 40.3 |
| MuSiQue ⋆ | 14.6 | 18.4 | 15.6 | **20.2** |
| Bamboogle ⋆ | 36.8 | 27.8 | 54.4 | **73.8** |
| 表中 Avg. | 38.5 | 39.1 | 43.1 | **47.1** |

把这张表拆细读，有三个视频没说的客观事实：

1. **SkillRL 的 47.1 均分主要靠两个训练域（NQ、HotpotQA）和 Bamboogle 拉高**，并非在所有域外集合上都领先。在 OOD 里，TriviaQA（63.3 < EvolveR 63.4）和 2Wiki（40.3 < 42.0）其实**略低于 EvolveR**，PopQA 上更是低于 ZeroSearch（45.9 vs 51.5）。论文 §4.2 正文自己的措辞其实也相对克制，用的是 "maintains competitive performance on OOD tasks like TriviaQA and 2Wiki"（在 TriviaQA、2Wiki 上保持有竞争力的表现），而没有说「全面领先所有 OOD」。
2. **Bamboogle 的 73.8 vs 54.4（+19.4 个百分点）看着最炸裂，但它的测试集只有 125 题**。每道题大约值 0.8 个百分点，而且小样本集在不同随机种子下波动大是这类搜索 QA 研究的常识（CoRAG 等论文专门讨论过 Bamboogle 因样本量小而方差显著的问题）。在全文不报告误差棒的背景下，解读 +19.4pp 时要带上这个样本量前提。
3. **表 2 的 `Avg.` 用四舍五入后的 7 个分项直接算术平均对不太齐**。比如 SkillRL 七项相加除以 7 是 `332.6 / 7 = 47.51`，表里印的是 `47.1`（差了 0.4，已经超过四舍五入 ±0.05 能解释的范围）；Search-R1 简单均值是 38.36，表里是 38.5；ZeroSearch 简单均值 38.99，表里 39.1（EvolveR 的 43.1 刚好一致）。可能是按各测试集样本量加权，或沿用了引用来源未取整的不同统计口径——原文没有脚注说明，引用 Avg. 时直接引用表值 47.1 即可，别自己去重算后怀疑表格抄错了一位数。

还有一点复现提醒：仓库里的 `examples/grpo_trainer/run_search_skills.sh` **没有打开 `enable_dynamic_update=True`**（代码默认是 `False`），而且 `group_size=4`（不是 8）、`kl_loss_coef=0.001`（不是 0.01）。这说明表 2 的 Search 结果和当前开源 Search 启动脚本默认配置之间不能直接画等号——要复现 Search 的 47.1，最好先跑官方发布的 `Jianwen/Search-7B-RL` 权重对一下基准，而不是默认脚本参数就等于论文配置。

### 4.3 消融实验（表 3）：把「基本盘」和「进化增量」拆开看

视频第 14 小节展示消融时，重点说了「完整 89.9%，冻结技能库 84.4%（少 5.5 个点），换成原始记录/无技能库 61.7%」。由于视频画面里柱状图没有展开报全所有柱子数值，这里直接按论文表 3 原始数字重绘：

![](images/skillrl-ablation.svg)

表 3 一共 5 行（ALFWorld / WebShop 成功率）：
- 完整 SkillRL：**89.9 / 72.7**
- `w/o Hier.`（去掉分层结构）：**76.8 / 61.4**（比完整低 13.1 / 11.3 pp）
- `w/o Skill Lib.`（表内行名写作无技能库，正文解释为用原始轨迹替代技能库）：**61.7 / 50.2**（低 28.2 / 22.5 pp）
- `w/o SFT`（去掉冷启动 SFT）：**65.2 / 46.5**（低 24.7 / 26.2 pp）
- `w/o Dyn.`（冻结技能库，关闭动态进化）：**84.4 / 70.3**（低 5.5 / 2.4 pp）

这组消融其实讲了一个非常清楚的资源分配故事：
1. **初始分层技能库 + 原始轨迹抽象是最大地基**：把技能库换回原始轨迹（`w/o Skill Lib.`）在 ALFWorld 上掉了 **28.2 个百分点**（顺便纠正一处原文粗略措辞：§4.4 正文说这一项 "degrades performance by up to 25%"，但按表里 89.9 − 61.7 算明明是 **28.2** 个百分点，原文正文写了保守整数约数）。去掉分层结构本身（`w/o Hier.`，只剩单一层次的组织）也掉了 13.1 个点，说明「通用原则」和「专项流程」分开组织确实比混在一起强。
2. **冷启动 SFT 是第二大支柱，绝不是点缀**：去掉 SFT 直接掉 24.7 个点（WebShop 掉 26.2 个点），比去掉动态进化的影响大 4 倍多。也就是说，**「把技能文本放进上下文」本身换不来 89.9%，大头收益来自「先用 o3 教怎么用技能的轨迹做 SFT，再用 GRPO 强化」**。
3. **递归进化的净增量是 +5.5pp（ALFWorld）和 +2.4pp（WebShop）**。视频把它如实报出来了，这点比很多只挑最大涨幅标题的解读诚实。相对冻结技能库，+5.5pp 说明动态补新技能确实有效；但放到「89.9% vs GRPO* 77.6%（+12.3pp）」的全局里看，**进化贡献大约占这 12.3pp 的一半不到，其余部分主要来自初始技能库、SFT 冷启动与技能上下文共同改变了 RL 起点和优化过程**。

所以，回到开头对作者归因的那点保留意见：作者说「因为优化器都是 GRPO，这 12.3% 可以直接归因于技能增强而非算法方差」。这话有一部分道理（奖励形式、GRPO 框架一致），但作为严格实验归因漏了三件事：
- `GRPO*` 是从 GiGPO 文献引来的结果（带 `*`），没有给它做同样的 7,486 条 o3 技能示范 SFT 冷启动；
- 表 3 里的 `w/o Dyn.`（84.4%）虽然同是 GRPO，但它的起点仍然是**带技能的 SFT 冷启动模型**——这才是和「纯 GRPO 77.6%」差 12.3pp 最接近的一组内部对照（89.9 vs 84.4 只差进化，84.4 vs 77.6 差的是初始技能 + SFT + 未冻结部分的差异，而 84.4 vs 77.6 本身仍有 6.8pp）；
- 全文没有误差棒（Checklist Q7 自报 `No`），像 Cool 这类子项的样本量（ALFWorld 每个子类测试局数有限，常见是几十局量级）在几十步训练随机性下几个百分点的波动并不稀奇。

把结论说得公允一点就是：**SkillRL 作为一整套「蒸馏技能库 + 技能示范 SFT + 技能上下文 GRPO + 低频失败进化」的组合方案，效果强且消融链条自洽；但如果你手里已经有一套跑通的 GRPO，只把其中的「技能库动态进化」抄走加进去，合理的预期增量更接近那 +5.5pp（在同等条件下还需自己验证），而不是直接幻想 +12.3pp。**

### 4.4 附录表 5（视频没讲）：教师能力门槛与自蒸馏天花板

论文 v2 的附录 D.3（表 5）回答了每个读 SkillRL 的人都会问的「房间里的大象」：**这套东西到底是小模型自己学会了抽象经验，还是把 o3 的智力通过技能文本和 SFT 数据灌给了小模型？**作者的答案是：现阶段主要是后者，而且模型规模不到门槛时自己干会明显变差。看图（按表 5 原值重绘）：

![](images/skillrl-teacher-threshold.svg)

把表 5 第三列 Search 也补上，六个组合的完整数值是：

| 底座模型 | 教师配置 | ALFWorld | WebShop | Search |
| --- | --- | --- | --- | --- |
| Qwen2.5-7B | Base model | 14.8 | 7.8 | 15.2 |
| Qwen2.5-7B | SkillRL（policy model 自提炼） | 42.5 | 19.6 | 35.7 |
| Qwen2.5-7B | SkillRL（o3 教师） | 89.9 | 72.7 | 47.1 |
| Kimi-K2.5 | Base model | 71.2 | 45.9 | 23.6 |
| Kimi-K2.5 | SkillRL（policy model 自提炼） | 88.5 | 73.4 | 49.0 |
| Kimi-K2.5 | SkillRL（o3 教师） | 91.4 | 77.6 | 52.2 |

这里表 5 的 `WebShop` 数值（72.7、77.6）与表 1 的 `Succ.` 口径一致（不是 Score 85.2），`Search` 与表 2 的 `Avg.`（47.1）一致。`SkillRL (policy model)` 指的是用 policy model 自己替代 o3 来承担技能蒸馏和 SFT 示范生成。作者正文的实验方式还提到 Kimi-K2.5 是在 **Tinker 平台**上做 RL 训练，称其为 1.1T 参数模型。

从这张表能读出三层重要信息：
1. **7B 模型存在「既能完成任务、又能抽象出好原则」的能力瓶颈。**Qwen2.5-7B 自提炼虽然也比不训强（14.8 → 42.5，Search 15.2 → 35.7），说明它的失败轨迹里确实有可学的东西；但离 o3 提炼出来的质量差了十万八千里（42.5 vs 89.9）。换句话说，**让 7B 模型自己总结自己，它很容易把「这一次碰巧有用的具体操作」当成「通用原则」总结出来**，错误归因被写进技能库后再去训练自己，上限自然高不了。
2. **规模跨过去之后，自举蒸馏变得可用。**Kimi-K2.5 不请 o3，纯靠自己的试错经验蒸馏技能 + 生成 SFT 数据，就能把 ALFWorld 从 71.2% 拉到 **88.5%**——不仅逼近 7B + o3 的 89.9%，WebShop 成功率（73.4%）甚至还超过了 7B + o3 的 72.7%。而与请 o3 当教师相比，Kimi 自提炼在三个任务上只差 2.9、4.2、3.2 个百分点。
3. **对工程选型的直接指导**：如果你要用 7B–14B 的本地开源模型落地 SkillRL 路线，**别指望小模型零成本自举出高质量 SkillBank**。最划算的做法是用强模型在目标环境离线跑一次轨迹收集、蒸馏初始技能库并生成几千条 SFT 冷启动数据（o3 这一步花了 API 钱，但只付一次；论文 D.2 写技能蒸馏本身在 8×H100 集群计时里只占 0.5h 的整理训练相关环节），后续高频的 rollout 和 RL 训练全部在本地小模型上完成。而且作者已经把 o3 产出的 SFT 数据和 6 个微调后权重公开在 Hugging Face 上了，**中小团队第一次尝试完全可以先白嫖公开数据和权重，跳过 o3 账单**。

### 4.5 训练动力学曲线：进化不是全程顺风，而是后期拉开差距

正文图 5（Evolution Dynamics）和图 1(b) 给了两条训练曲线视角（视频没展开）：
- 图 5 比较「带技能进化（w/ Skills Evolution）」和「不带技能进化（w/o Skills Evolution）」在 ALFWorld 训练过程中的成功率：带进化的曲线在大约 **60 个训练步内就突破 80%**（图上读数约 0.87），不带进化的曲线要到 **约 90–95 步**才爬到峰值（约 0.82）。
- 值得细看的是，**前 0–40 步带进化那条曲线并不比不带进化高，甚至有短暂波动/略低的阶段**。这很符合机制：新技能是在训练中后期根据验证失败临时插入 prompt 的，策略正在学旧技能时突然换了几条新规则，短期会有一个适应扰动；等 RL 训练把新技能的使用方式消化进策略后，后期的上升速度和最终上限才体现出来。
- 图 1(b) 把 SkillRL 和 Vanilla GRPO、GRPO+Memory 放到「达到各自成功率里程碑所需 training steps」的横轴上对比（Vanilla GRPO 终点约 105 步、GRPO+Memory 约 90 步到约 62%、SkillRL 约 75 步左右到约 89%）。注意横轴是**训练步数（steps），不是墙钟时间**——SkillRL 每 5 步还要跑一次验证，外加每次触发时调用 o3 API 的延迟，以及 system prompt 里多出的技能文本都会让单步 rollout/训练的实际墙钟时间变长。D.2 给出的总算力开销是 **8 张 NVIDIA H100 80GB**，单实验轨迹收集 3 小时 + 技能蒸馏 0.5 小时 + 冷启动 SFT 2 小时 + RL 训练 24 小时，合计约 **30 小时**。对个人或小团队来说，用 8×H100 全量复现一轮成本不低，所以前面才反复强调「优先用公开 SFT 数据和权重做验证」。

---

## 五、「论文 vs 代码」核对清单与复现最短路径

为了方便想动手试的人少踩坑，把全文提到的正文/表格与当前开源代码（commit `4d984d4`）差异汇总成一张表。表里的代码行为不是猜测，都是对应文件里直接读到的逻辑：

| 核对项 | 论文正文 / 表格的写法 | 开源代码 main（4d984d4）实际行为 |
| --- | --- | --- |
| 默认检索方式 | 式 (4) 向量相似度 `sim(e_d, e_s) > δ` 过滤后 Top-K，限 `S_k` 类别 | 默认 `retrieval_mode="template"`：关键词规则判类别，不调向量模型；可选 `embedding` 模式用 `Qwen3-Embedding-0.6B` 跨类别纯 Top-K 排序，**无阈值 δ 过滤** |
| 通用技能注入 | §3.2、式 (5)：`S_g` 每次「始终全量」提供 | template 模式：静态通用技能只取前 `top_k=6` 条，但所有 `dyn_*` 通用技能强制全带插队（`dyn_*` 超过 6 条时静态通用技能一条都进不去）；另固定注入前 5 条 `common_mistakes` |
| Prompt 字段渲染 | 技能含 name（代码叫 `title`）、`principle`、`when_to_apply` | `format_for_prompt` 给专项技能渲染 `title + principle + _Apply when_`，给通用技能只渲染 `title + principle`（**漏了 `when_to_apply`**） |
| 进化触发与抽样 | 仅对 `Acc(C) < δ(0.4)` 的类别，按严重度优先 + round-robin 分层均衡抽失败轨迹；表 4 写最多分析 10（SR<0.4）/ 5（SR>0.4）条 | 任一类别验证成功率 `< 0.4` 就触发；不按低分类别过滤，直接取所有 `score<=0` 的前 10 条；`SkillUpdater` 内再硬截为**前 5 条、每条最后 5 步、每步 obs 截 200 字符** |
| 旧技能精修 / 删除 | §3.3 正文写「给无效旧技能提改进建议」，图 2 标 `Create New or Refine` | 提示词和代码都只生成并追加**新**技能（强制重编 `dyn_NNN` 编号）；虽然类里定义了 `remove_skill()` 方法，但全仓库训练流程没有任何地方调用它，**技能库只增不减** |
| 新技能归层与存放 | 图 3 显示任务专用技能从 43 涨到 80（增长主力），通用从 12 到 20 | 两处更新入口均写死 `add_skills(new_skills, category='general')`，只加进**训练环境 `envs`** 的通用层；`val_envs` 不更新；落盘 `updated_skills_stepX.json` 后无自动终评加载脚本 |
| 数据量与脚本超参 | 表 4：SFT 7,500 / 2,400 条；RL batch size 64、max prompt 6,000；§4.1 写 batch 16 + 4 步梯度累积 | HF SFT 实测 ALF **7,486**、WS **2,553**、Search **1,214** 行；ALF 脚本 `train_data_size=16, group_size=8, ppo_mini_batch_size=128`（单步 16×8=128 条轨迹）、`max_prompt_length=4096`、`max_response_length=512`（WS 为 6000 / 768）；ALF 默认 `eval_dataset=eval_in_distribution`（同房型划分） |
| Search 进化开关 | 表 2 统一以完整 SkillRL 报告 Search 平均 47.1 | `run_search_skills.sh` **未设置** `enable_dynamic_update=True`（默认 False），`group_size=4`、`kl_loss_coef=0.001` |

关于 batch size 一项再多解释半句：§4.1 写 `batch size 16, group size 8, and 4 gradient accumulation steps`（16 × 4 = 64，所以表 4 写了 64），而 ALF 脚本里实际出现的是 `train_data_size=16`（每次环境任务 prompt 数）乘 `group_size=8` = 128 条并发 rollout 轨迹，`ppo_mini_batch_size` 设的是 128、`ppo_micro_batch_size_per_gpu` 是 4。三套数字指的是环境任务数、单步总轨迹数还是梯度累积后的有效 mini-batch，不同文件口径没对齐，复现时建议直接用公开权重先验证脚本默认行为，再决定要不要手动对齐到某个数字。

### 动手验证的两条现实路径

**路径 A：先验证效果，不花一分钱 API（适合绝大多数读者）**
1. 按 README 安装环境：`verl`/`verl-agent` 依赖、`vllm==0.11.0`、`flash-attn==2.7.4.post1`、ALFWorld 或 WebShop 环境包（README 里给了完整 apt/pip 与 `alfworld-download -f`、WebShop `./setup.sh -d all` 命令）。
2. 从 Hugging Face 拉已发布权重：`Jianwen/Alfworld-7B-SFT`（看冷启动水平）或 `Jianwen/Alfworld-7B-RL`（看 RL 后水平），WebShop 对应 `Jianwen/Webshop-7B-SFT`、`Jianwen/Webshop-7B-RL`。技能库 JSON 仓库已经自带在 `memory_data/alfworld/claude_style_skills.json`。
3. 跑评测而不是继续训练时注意：仓库 `examples/grpo_trainer/run_alfworld_skills.sh` 默认 `enable_dynamic_update=True` 且会进入训练循环。只想对固定权重做一次干净评估，最简单的方式是把 `$MODEL_PATH` 指向下载的 checkpoint，在脚本里把 `+env.skills_only_memory.enable_dynamic_update=True` 改为 `False`（防止 `_validate` 末尾顺手触发 o3 技能更新），并在末尾追加 `trainer.val_only=True`——这是 `ray_trainer.py` 的 `fit()` 内置支持的参数，跑完初始 `_validate()` 就直接 `return`，不会进入训练循环。同时建议用「初始 JSON」和你手头的演化 JSON 各测一遍，看结果对技能库版本有多敏感。
4. 如果要对齐表 1 的泛化能力，把 `env.alfworld.eval_dataset` 显式设为 `eval_out_of_distribution`（陌生房型 `valid_unseen`）再测一次，和默认的 `eval_in_distribution`（`valid_seen`）对比——**同场景技能检索能不能迁移到陌生房间，才是检验 SkillBank 是否学到真策略的试金石**。

**路径 B：从零跑自己的业务 Agent**
1. **先离线跑一批 base 模型的成败 rollout**（仓库 README 的 SFT 数据生成管线 `examples/sft_data_generation/run_alfworld.sh` 支持读你自己 dump 的 rollout txt 文件：解析轨迹 → 去重复动作循环 `dedupe_repetitions.py` → 逐条生成经验记忆并聚合技能库 → 用 `o3`（可用环境变量 `DISTILL_MODEL` 换其他模型）蒸馏带技能轨迹 → 转成问答对）。这一步意味着你不一定非要买 Azure o3——管线里留了 `DISTILL_MODEL` 参数，你可以换成自己手里可用的强推理模型试效果（注意 `SkillUpdater` 在线进化脚本里则把 `self.model = "o3"` 写死了，换模型要改这一行）。
2. **SFT 冷启动**：用 LLaMA-Factory 按表 4（lr `1e-4`、batch 16、3 epochs）先训出 `π_θsft`。
3. **RL + 冻结进化对照**：第一版实验建议把 `enable_dynamic_update` 关掉（即 `w/o Dyn.` 配置）先跑通「静态分层技能库 + 技能 SFT + GRPO」，确认能拿到接近 84% 这一档的基本盘后，再打开动态进化测那 +5.5pp 增量——这样你自己的业务上就能直接分离出进化的真实贡献，而不用把所有提升混成一团。

---

## 六、放回 2026 下半年的技术版图：SkillRL 之后，大家在修哪两个短板？

如果把 SkillRL 放进 2026 年「Agent 技能库 / 上下文自进化」这条技术线里看，它的位置其实很清晰。我们可以把它和几条相邻路线做个对比：

- **纯上下文记忆/反思路线**（Reflexion、ExpeL、Mem0、ReasoningBank 一类）：不动模型权重，靠检索历史经验塞进 prompt。部署轻，但受限于底座模型「临场读懂并执行」的能力，而且检索器和记忆质量不受梯度约束。视频开头「为什么多了记忆反而降」正是在说这条路线叠在 RL 上时的失效。
- **纯 RL 内化路线**（裸 GRPO、RLOO、GiGPO 等）：不给额外技能文本，全靠环境终态奖励把策略练进权重里。上限同样很高（表 1 里 GRPO* 已到 77.6%，RLOO* 75.5%），但在长程多步任务早期冷启动慢、探索难。
- **SkillRL 的折中路线**：用文本技能库作为**人和可验证奖励之间的中间表示**——技能对人类可读、可审计、可增量补充；对模型又足够抽象、能直接塞进上下文。再通过 SFT 和 GRPO 把「会用技能」这件事慢慢内化进权重。

顺着第三条路线往后看，2026 年下半年已经有几篇论文专门针对 SkillRL 暴露出的短板做了正面改进，读原文时把它们的参考文献/社区后续串起来看，会比单看一篇 89.9% 收获更大。

### 6.1 短板一：「这条技能到底有没有被执行、有没有帮上忙」——SkillRubricsRL

SkillRL 的 GRPO 只监督整条轨迹的最终结果 `R_i`，而技能是从外部检索出来塞进上下文的。模型完全可能「无视了检索来的第 3 条技能但任务碰巧做对了」，或者「照着错误的技能做了但碰巧任务简单也拿了满分」。对单条技能来说，奖励信号是含糊的。

EMNLP 2026 Findings 的 **SkillRubricsRL**（Huang et al., *SkillRubricsRL: Evolving Skill-Grounded Agents with Rubric-Guided Reinforcement Learning*, 2026 年 10 月）直接把这个问题命名为 **per-skill credit assignment（单技能信用分配）**：给技能库里的每条技能配一个「判断是否适用（applicability-aware）的轨迹级 rubric」，从 rollout 中提炼两类互补信号——**技能履行信号（fulfillment signal）**用来训练模型正确执行技能，**反事实效用信号（counterfactual utility signal）**用来指导检索和技能库演化。

官方摘要报告的数字是：ALFWorld 成功率 **97.7%**、WebShop 成功率 **84.4%**、WebShop Score **92.7**，比其对比的最强多技能基线分别高 2.8、2.1、1.6 个百分点，同时把**技能执行率提升了超过 50 个百分点**。这组数字非常有说服力：很多技能库系统看起来塞了一大堆原则，模型真正照着做的比例并不高；把「执行没执行技能」显式监督起来，比单纯往库里加更多技能条目收益更大。（当然跨论文报分要注意各自基线和环境配置，不要拿 97.7% 简单当成所有场景下的无条件上限。）

### 6.2 短板二：「技能检索/路由错了，怎么优化检索而不是只罚模型」——TalentRL

SkillRL 代码里的检索器（关键词规则或固定 embedding）是完全冻在训练回路外的。TalentRL（Chen et al., arXiv:2610.41143，2026-10-30）提出了一个更细的层级：**粗粒度的「策略天赋 / 战略模板」（talent，类似「这类题该用什么套路」）负责指导检索倾向，细粒度的「技能」提供具体执行步骤**。模型先选一个 talent 作为路由，再让相似度检索软性地偏向它关联的技能。

针对「终态奖励分不清是选错了套路、检索错了技能，还是模型自己执行烂了」这个问题，TalentRL 的做法是**在相同任务下对 talent 条件上下文做受控干预的对照 rollout（matched interventions）**，用对照组之间的奖励差来单独训练路由决策，下游具体执行再用组相对优势训练。论文摘要报告在其对比方法中 ALFWorld 成功率达到 **99.3%**、WebShop **score 达到 90.7**（注意这里它摘要报的是 WebShop score 90.7，不是成功率 Succ.，前面刚强调过这两个指标不能混比）。

把 TalentRL 和 SkillRL 放在一起，给做 Harness 的工程师一个共同启示：**当 SkillBank 从几十条涨到几百上千条时，核心瓶颈就会从「有没有好技能」转向「检索/路由准不准、一次注入几条最合适」。**SkillRL 默认「关键词命中就把整个类别全塞进去」的做法在 32–80 条的小库上问题不大，但库一大上下文就会重新臃肿回去。

### 6.3 短板三：「只加不删、只进化不正则」必然过拟合吗？——作者团队自己的后续 RRSI

最有意思的是，SkillRL 一作 Peng Xia 在 2026 年 9 月（和 Google 团队合作的后续工作）发表的一篇论文 **RRSI: Regularized Recursive Self-Improvement of Agent Harnesses**（arXiv:2609.24972），开头就直面了不受约束的递归自进化（Recursive Self-Improvement）的问题：

> 循环地让 Agent 改自己的 prompt / 工具 / 记忆等 harness 组件，本质上就是在做系统层的递归自进化。但**这种进化很容易过拟合——记住训练集任务的具体特征**，在用于演化的那批任务（evolve split）上大涨，到了分布外（OOD）基准上收益大幅缩水甚至消失。

RRSI 给出的药方是「正则化进化」：提议端加一个随时间退火的修改预算（限制每次提案捆绑多少处改动，鼓励探索尚未走过的轨迹方向），筛选端配一个 **critic（审查是不是 benchmark 专属的小聪明改动）** 和一个 **pruner（剪掉改动收益太小、token 成本太贵、或者已经不再有用的历史改动）**。最新 v3 摘要报告：它在用于演化的划分上最多提升 6.0 分，在 5 个 OOD 基准上最多提升 4.3 分，同时最终产出的 harness **策略 token 消耗比不加正则约束的进化方案少了 30%**。

把 RRSI 的 critic + pruner 对照 SkillRL 当前开源实现里「每次最多追加 3 条 `dyn_` 新技能、永不修改、从不调用删除、库从 55 涨到 100」的单向膨胀机制，能看到作者自己后来的研究思路也在演进：**递归进化不能只管「生」，还得管「退火约束」和「剪枝淘汰」**，否则库越涨越大，重复、过时甚至互相矛盾的技能会把上下文重新塞满（届时检索只能靠那种会把静态通用技能挤没的插队机制，反而引入新的不稳定性）。

### 6.4 最后一个冷水提醒：不是把技能文件塞进任何 Agent 都必涨分

前面说的后续工作大多还是在「技能库 + 训练」这条链路上做增强。还有一组第三方的独立观察值得放在一起平衡视角：2026 年 9 月的一篇 coding agent 研究（*Before the Rollout Ends: Early Terminal Reward Prediction for Long-horizon Coding Agents*, arXiv:2609.31995）在附录里实现了一个**推理期（不更新权重）的 SkillRL 式分层技能库变体**，在 100 题子集上比较：SkillRL 式策略技能库在 Nemotron 3 Ultra 上解出 **58%**（不带技能库为 **58.5%**），在 Qwen 3.6 27B 上为 **68%**（不带技能库为 **68.1%**）——基本打平甚至略降，明显低于该文自己的评估记忆方法（63% / 73%）。

作者对该现象的归因挺中肯：像代码仓库修复这类任务，**不同任务所需的修复流程高度特异，很难单靠几条文本技能就泛化到没见过的代码库**；而「怎么高效探索代码库、别漏看失败的测试输出、保持 patch 格式正确」这类跨任务的行为准则反而更通用。同样，那篇工作也专门提了一个评测细节：因为 SkillRL 式技能库默认会融合所有历史任务的经验，他们在融合技能时特意剔除了全部 100 个被评测任务，避免把评测实例本身的解法蒸馏进技能库再测同一批题。

这两点放在一起，恰好就是给所有想照搬 SkillRL 的工程团队最实用的边界提醒：
1. **在 ALFWorld、WebShop 这种有限动作集、固定环境规则、奖励干净的封闭仿真里跑通的「蒸馏技能 + RL」，不能直接等价于在你公司私有业务 SOP、私有代码库上免费再涨 20 个点**。业务环境里如果有不可验证的噪声奖励、任务高度异构、或技能来源和测试样本重叠，翻车点全在评测设计和技能质量上。
2. **对今天做 Agent Skills（SKILL.md）生态的人来说，SkillRL 最大的借鉴反而不是那套 8×H100 的 RL 管线，而是它技能条目的「颗粒度」**：`principle`（一两句可执行原则）+ `when_to_apply`（触发条件）+ 附带的失败规避清单（`Don't ... Instead ...`），比把一整段失败的聊天记录塞进 reference 文件要有效得多。哪怕不做 RL，用强模型把团队的 bad case 复盘成「通用原则 + 类别步骤 + 避坑清单」这种三件套结构，就已经吸收了 SkillRL 一半以上的实用价值。

---

## 结语：怎么向同事用三句话讲清楚 SkillRL？

如果回到牧云视频那个「给下一位同学留纸条」的比喻，SkillRL 讲的故事一句话就能说完：**别给下一位同学塞一沓前任翻箱倒柜的监控录像，给他写一沓精炼的「办事准则和避坑便签」，并在他每次摔跟头之后，让一位经验丰富的老师傅看看要不要往便签本里再添一条新规矩。**

而读完整篇论文和开源代码之后，工程师版本的三句话应该是：

1. **技能是从成败轨迹里蒸馏出来的可读文本，但要靠 o3 级别的强教师才能蒸得好**。7B 小模型自己总结自己的轨迹存在明显能力门槛（表 5 自提炼只有 42.5% vs o3 的 89.9%），因此现阶段「递归自进化」更准确的名字是「强教师蒸馏 + 低频失败复盘补库」。
2. **89.9% 的基本盘来自「初始分层技能库 + 带技能示范的冷启动 SFT + 技能上下文下的 GRPO」，训练中的动态进化再贡献约 +5.5pp（WebShop +2.4pp）**。它的奖励完全来自环境终态而非 o3 打分，训练成本可控；但相比裸 GRPO 的 12.3pp 提升里混有 SFT 初始化和引用基线差异，且全文没有误差棒。
3. **复现前请以开源代码的真实行为为准，并把「演化集」和「独立测试集」严格分开**。当前仓库默认检索是关键词模板而非向量阈值检索、通用技能并非全带、新技能只追加不精修且全部写进通用层；只有把技能库当成会膨胀、会过时的工程资产管理起来（按需精简、验证隔离、关注检索质量与单技能执行信用），它才可能在 benchmark 之外真正帮到你的业务 Agent。

---

## 参考与原始资料

1. **牧云（抖音）**，论文解读视频（分享口令指向 `https://v.douyin.com/jdupQHxQ4Os/`）— 本文的缘起与「纸条」比喻参考；正文所有公式、表格数字与机制细节均按论文 v2 与官方代码重新核对，并对视频未展开的表 2 细项、表 5 教师消融、源码实现做了补全。
2. **Xia, P., Chen, J., Wang, H., Liu, J., Zeng, K., Wang, Y., Han, S., Zhou, Y., Zhao, X., Chen, H., Zheng, Z., Xie, C., & Yao, H.** [SkillRL: Evolving Agents via Recursive Skill-Augmented Reinforcement Learning](https://arxiv.org/abs/2602.08234)（arXiv:2602.08234；v1 2026-02-09，本文核对 v2 2026-10-07；NeurIPS 2026 Poster）— 全文 HTML：[arxiv.org/html/2602.08234v2](https://arxiv.org/html/2602.08234v2)。对应表 1–5、式 (1)–(9)、附录 A Prompt、附录 B 技能生成 Prompt、附录 C SFT Prompt、附录 D 超参与算力、表 5 自蒸馏对比，以及 NeurIPS Checklist 第 7 项（无误差棒自报）。
3. **aiming-lab / SkillRL 官方代码仓库**：[https://github.com/aiming-lab/SkillRL](https://github.com/aiming-lab/SkillRL) — 本文核对 commit `4d984d455b9b02f0bad283cbe9ab3d66a7e5b89d`（2026-09-25）。重点文件：`agent_system/memory/skills_only_memory.py`（template/embedding 检索、动态插队、`common_mistakes[:5]`、`format_for_prompt` 三段拼接、`add_skills`）、`agent_system/memory/skill_updater.py`（Azure o3、强制重编 `dyn_NNN`、只生成新技能、`[:5]` 与 `[-5:]` 与 `obs[:200]` 截断）、`verl/trainer/ppo/ray_trainer.py`（`_validate` 每 5 步触发、`_collect_failed_trajectories` 前 10 条、`add_skills(..., category='general')` 只写训练环境）、`memory_data/alfworld/claude_style_skills.json` 与 `webshop` 同名文件（初始技能库条目计数）、`examples/grpo_trainer/run_alfworld_skills.sh` 与 `run_search_skills.sh`（训练默认超参和进化开关）。
4. **官方 Hugging Face 公开资产**：[SFT 数据集 `Jianwen/SkillRL-SFT-Data`](https://huggingface.co/datasets/Jianwen/SkillRL-SFT-Data)（经 Dataset Server 核实 alfworld 7,486 / webshop 2,553 / search 1,214 行）；模型权重 [`Jianwen/Alfworld-7B-SFT`](https://huggingface.co/Jianwen/Alfworld-7B-SFT)、[`Jianwen/Alfworld-7B-RL`](https://huggingface.co/Jianwen/Alfworld-7B-RL)、[`Jianwen/Webshop-7B-SFT`](https://huggingface.co/Jianwen/Webshop-7B-SFT)、[`Jianwen/Webshop-7B-RL`](https://huggingface.co/Jianwen/Webshop-7B-RL)、[`Jianwen/Search-7B-SFT`](https://huggingface.co/Jianwen/Search-7B-SFT)、[`Jianwen/Search-7B-RL`](https://huggingface.co/Jianwen/Search-7B-RL)。
5. **基础框架与引用基线来源**：Feng, L. 等维护的 [verl-agent 代码库](https://github.com/langfengQ/verl-agent)（SkillRL 仓库多个核心文件版权头注明继承自 NTU `verl-agent (GiGPO)` 团队）；Feng, L., Xue, Z., Liu, T., & An, B. [Group-in-Group Policy Optimization for LLM Agent Training（GiGPO, arXiv:2505.10978，NeurIPS 2025）](https://arxiv.org/abs/2505.10978) — 论文表 1 中带 `*` 的 `GRPO*`、`ReAct*`、`Reflexion*`、`RLOO*` 等基线数值引用自该文献。
6. **Huang, Z., Pan, J., Zhang, Y. et al.** [SkillRubricsRL: Evolving Skill-Grounded Agents with Rubric-Guided Reinforcement Learning](https://aclanthology.org/2026.findings-emnlp.471/) — *Findings of EMNLP 2026*, pages 9870–9885, 2026 年 10 月。用于第六节单技能信用分配（fulfillment signal 与 counterfactual utility signal）与 ALFWorld 97.7% / WebShop Succ. 84.4% / Score 92.7 数据引用。
7. **Chen, H., Sun, X., Huang, Z., Chang, M., & Lu, J.** [TalentRL: Strategy-Guided Reinforcement Learning for Hierarchical Skill Routing](https://arxiv.org/abs/2610.41143)（arXiv:2610.41143，2026-10-30）— 用于分层 talent 路由、matched-intervention 奖励对照与 ALFWorld 99.3% / WebShop score 90.7 数据引用。
8. **Xia, P., Han, R., Wang, Z. et al.** [RRSI: Regularized Recursive Self-Improvement of Agent Harnesses](https://arxiv.org/abs/2609.24972)（arXiv:2609.24972，核对 v3 2026-10-04 摘要）— 用于无约束递归进化的 OOD 过拟合问题、退火编辑预算、critic + pruner 机制及「演化集最多 +6.0、OOD 最多 +4.3、策略 token 少 30%」数据引用。
9. ***Before the Rollout Ends: Early Terminal Reward Prediction for Long-horizon Coding Agents***（[arXiv:2609.31995](https://arxiv.org/html/2609.31995)）— 附录中推理期 SkillRL 式技能库在 100 题 coding 子集上的第三方测试（58% vs 58.5%、68% vs 68.1%）及技能库构建时的评测任务隔离讨论。
10. **Bamboogle 数据集规模参考**：Press, O. et al. Bamboogle（125 道人工构造双跳问题测试集）；样本量小导致跨随机种子方差较大的讨论可参看 [Chain-of-Retrieval Augmented Generation（CoRAG, arXiv:2501.14342）](https://arxiv.org/html/2501.14342v1) 数据集部分。
