BM25 是 1994 年的算法。2026 年，Elasticsearch 默认打分器还是它，Pinecone、Weaviate、Qdrant、Vespa、OpenSearch、Azure AI Search 的混合检索里都有它，Lucene 的 `BM25Similarity` 是 `IndexSearcher` 的默认实现。

所以第一个问题没有争议：还在用，而且是一等公民，不是兼容性残留。

第二个问题才是真问题：它是"好用"，还是只在 agent 召回里凑合能用？我的判断是第三种——它好用的原因跟语义没关系，就是便宜，且只认字面。这两个属性在任何检索场景里都有价值，只是 agent 把收益放大了。

下面把这件事拆开。公式都给全，数字都给来源。

## 它在算什么

BM25 给"文档 D 和查询 Q 有多匹配"算一个分数。分母里只有词频、文档长度、文档频率三样东西。

单个词的权重是 IDF：

<div class="eq">
<span class="row">IDF(q) = ln( <span class="frac"><span class="num">N − n(q) + 0.5</span><span class="den">n(q) + 0.5</span></span> )</span>
<span class="cap">N 是文档总数，n(q) 是包含 q 的文档数。分母加 0.5 是平滑，避免 n(q)=0 时除零，也让只在少数文档出现的词不至于拿到爆炸的权重。<br>Lucene 实际算的是 ln(1 + 上式)。加这个 1 是为了让 IDF 永远为正——原始形式里，出现在超过一半文档中的词会得到负分，这在长尾语料上会制造噪音。</span>
</div>

整条查询的分数是各词得分相加：

<div class="eq">
<span class="row">BM25(D, Q) = Σ<sub>i</sub> IDF(q<sub>i</sub>) · S(q<sub>i</sub>, D)</span>
<span class="row">S(q, D) = <span class="frac"><span class="num">f(q, D) · (k₁ + 1)</span><span class="den">f(q, D) + k₁ · (1 − b + b · |D| / avgdl)</span></span></span>
<span class="cap">f(q,D) 是词 q 在文档 D 里出现几次，|D| 是这篇文档的长度，avgdl 是全库平均文档长度。k₁ 和 b 是两个可调参数。就是这两个参数决定了 BM25 的全部性格。</span>
</div>

**k₁ 控制词频饱和的速度**。把 f 单独拎出来看，就是 `f·(k₁+1) / (f+k₁)` 这一项：

![](images/bm25-tf-saturation.svg)

它的上限是 k₁+1，永远不会超过。k₁=1.2（Lucene 默认值）时上限 2.2，而第一次出现就已经拿到 1.00，占上限的 45%。第 2 次到第 10 次出现加起来只多 0.96。

这个设计解决的是 TF-IDF 的老毛病：一篇堆了 50 次"退款"的文档不该比出现 5 次的文档重要 10 倍。BM25 认为前几次出现的信息量最大，之后就迅速贬值。k₁=0 时这一项退化成 0/1 指示器（等价于 BIM 模型）；k₁ 趋于无穷时退化成不饱和的纯 TF-IDF。

**b 控制长度归一化的强度**。b=0 完全不惩罚长文档，b=1 完全按长度比例惩罚。Lucene 默认 0.75。Elastic 的实践建议是短文档用低 b（0.3–0.5），长文档用高 b（0.7–0.9），依据是 Lipani 2015、Taylor 2006 和 Trotman 2014 这几篇的参数敏感性实验。

两个参数看起来简单，但 ACL 2026 上那篇 Piika 的结论是：大部分"BM25 效果不行"的报告，是参数没调。

## 它还活着的原因第一个：成本

2026 年 7 月有一篇 arXiv 论文《Which RAG Paradigm Wins at Scale?》，做了 28 层嵌套语料、从 1,000 到 512,000 文档的受控扩展实验，比较四种 RAG 范式。结论里最硬的一条是：BM25 在每个规模档上都定义了 Pareto 前沿的低成本端，中等规模之后准确率还领先。

同一份 150 题测试集，全规模下的分数是：

| 方案 | 分数 |
|---|---|
| Agent + BM25 | 69.4 |
| 原生 BM25（单次检索） | 54.8 |
| File-System Agent（直接读原始文件） | 36.9 |

File-System Agent 在最小的那一档能持平甚至略超，代价是查询 token 多 39 倍。规模一上去就崩，落后近 20 点。

另一个数字更能说明问题：这篇论文里最重的索引构建者，每索引一个 corpus token 要花 24.6 个生成 token，而且只覆盖了前 2% 的语料。撞上了所谓的"构建墙"。BM25 不需要 LLM 建索引，只需要一次倒排，增量更新是加文档，不是重新跑一遍模型。

这不是"BM25 更聪明"，是"BM25 的边际成本接近零"。在 RAG 里，索引成本是前置的、一次性的、但会随语料线性增长的，而 BM25 那一项几乎是常数。

## 它还活着的原因第二个：它只认字面

这是更本质的原因，也是它不会被向量检索替代的部分。

InfoQ 有篇文章讲了一个案例。某公司的内部 omni-search，有人搜 "runbook to enable the payment_v2_enforce feature flag in production"，系统的 top 结果让他去 **disable** 这个 flag。因为 enable 和 disable 两份 runbook 的文本几乎一模一样：同一个 flag 名、同一个服务、同一批术语、同样的上下文结构。embedding 落在几乎同一个点上，区分不出来。

这类错误在工程环境里是致命的。PingCAP 那篇讲向量检索和全文检索分工的文章举的例子更典型：数据库错误码 E-4012 和 E-4021，差一个字符；零件号、SKU、版本号、函数名，全都是这样。它们在向量空间里几乎重合，但在业务语义上完全是两回事。

BM25 在这里不会犯错，因为它根本没在算"意思差不多"。`payment_v2_enforce disable` 里的 `disable` 必须在文档里真的出现过，IDF 才会给分。这是缺点也是保障。

一家做金融 RAG 的团队在 2026 年发过一个基准：23,088 个金融问题、7,318 个混合文本加表格的文档，比较十种检索策略，BM25 超过了他们所评估的所有 SOTA dense 方法。他们列了词法检索擅长的清单，基本就是工程语料的构成：错误码、合同标识符、法条引用、产品编号、函数名、股票代码、缩写、医学术语、数据库字段名、精确的人名和日期。

## 它在哪不行

两种失败模式不一样，也不互补：

![](images/bm25-failure-modes.svg)

BM25 的失败在词汇层：同一个意思换了词，它一分不给。用户搜"怎么退订"，文档里写的是 "terminate your plan"，零命中。你可以靠同义词扩展和 stemming 补一部分（run / runs / running 归一），但补不了真正的改写。

还有一个常被忽略的：它是 bag of words，词序和邻近性完全丢失。"New York" 和 "York New" 同分。短语查询要靠额外的位置索引，那是另一套机制。

形态丰富的语言上退化更明显。BEIR-PL（波兰语版）上的复现实验里，BM25 的排名掉了不少，因为没有可靠的 stemming，词形变化直接切断匹配。

Dense 的失败在分辨率层：它知道两份文档"差不多"，但分不出差的那一个字符。

## BEIR 那件事，得说清楚

经常被引用来证明 BM25 过时的是 BEIR 基准（arXiv 2104.08663）：在域内的 MS MARCO 上，BM25 落后神经方法 7 到 18 个点。这是事实。

但同一篇论文的另一半结论经常被略过：零样本泛化上，BM25 是强基线，在多数数据集上超过了更复杂的神经方法。而且域偏移越大，dense 掉得越狠——BioASQ 和 Touché-2020 上，dense 反而不如 BM25。论文里给出了相关性：域重叠程度和 dense 表现之间的 Spearman ρ 是 0.77（SBERT）和 0.71（ANCE）。换句话说，dense 的优势高度依赖"训练分布和你的数据长得像"。

SIGIR 2024 有一篇复现研究，结论更直接：在标准实验设置下，没有任何一个神经检索模型能在所有数据集上一致超过 BM25，所以它们不能被当作可靠替代。这句话在检索圈争议不小，但它至少说明，把 BM25 从生产系统里删掉是没道理的。

## 为什么 agent 召回特别吃这一套

上面说的是通用场景。agent 场景有几个特殊性，让 BM25 的权重更高。

**第一，agent 的查询是碎片，不是句子。** 人写"我想了解退款流程"，agent 从日志里抄出来的是 `payment_v2_enforce disable`、`E-4012`、`TypeError: cannot read property 'id' of undefined`。这类查询里，字面匹配的命中率远高于语义匹配，因为语义匹配需要上下文才能收敛，而 agent 只有半行日志。

**第二，agent 会在检索上做迭代。** 单次检索失败可以重试，但重试的成本是 token。arXiv 2608.12888 的 ReFind 就是极端案例：完全不做语义结构，只对原始对话按 turn 粒度建词法索引，让 agent 自己迭代关键词搜索。在 MemoryAgentBench 上均值 58.2，超过 HippoRAG 2 的 53.2，同一个 GPT-4o-mini 骨干。LongMemEval-S/M 上分别是 93.2±3.3 和 89.3±6.0（GPT-5-mini）。

这个方法没有任何"智能"的部分，就是把 BM25 的检索过程暴露给模型，让它自己改查询词。

**第三，也是最有说服力的一条：BM25 的上限比大多数人以为的高。** ACL 2026 的 Piika 在 BrowseComp-Plus 上把 BM25 调到 83.1% 的答案准确率和 94.7% 的证据召回。消融实验显示，**只调参数**就带来 18.0 个点的答案准确率和 11.1 个点的证据召回提升；再加深检索深度，又提 25.3 个点。

它的接口设计值得抄：三个工具，`search`、`read_search_results`、`read_document`。本地缓存把"检索深度"和"上下文占用"解耦了——agent 可以翻十页结果而不把十页都塞进 prompt。

所以 agent 场景不是"BM25 刚好够用"，是"BM25 加一个好的检索接口，就是很强的方案"。

## 工程上怎么落地

**混合检索 + RRF 已经是一等能力。** 不要自己做加权平均，分数尺度不一样，权重没法调。RRF 只用排名：

<div class="eq">
<span class="row">RRF(d) = Σ<sub>r ∈ R</sub> <span class="frac"><span class="num">1</span><span class="den">k + rank<sub>r</sub>(d)</span></span></span>
<span class="cap">R 是各路的检索结果列表，rank_r(d) 是文档 d 在第 r 路里的名次，k 常取 60。好处是不用关心 BM25 分数是 2.3 还是 23、余弦相似度是 0.81 还是 0.42——只比名次。</span>
</div>

**参数先调再用。** k₁ 从 1.2 起步，短文档往 2.0 试；b 短文档 0.3–0.5，长文档 0.7–0.9。Piika 的 18 个点就藏在这里，比换模型便宜得多。

**analyzer 决定一半效果。** stemming、停用词、连字符处理、大小写归一。`payment_v2_enforce` 如果不做分词策略，会被切成 `payment`、`v2`、`enforce` 三段，反而丢失了它作为一个标识符的整体性。标识符多的语料，值得单独配一条不分词的字段。

**该不用它的时候。** 纯语义问答（用户描述现象找概念）、跨语言检索、口语化长查询、需要理解否定的场景。这几种情况 BM25 的零命中率高得没必要救，直接交给 dense，或者交给 agent 自己改写。

## 结论

BM25 今天还在用，不是因为没人替换它，是因为它占的位置别的东西占不了：索引成本接近零，字面匹配不会错。它的天花板由 k₁ 和 b 决定，而这两个参数在很多团队里从来没被调过。

对 agent 来说，这三点更重要：查询是碎片、检索可以迭代、上下文预算紧张。BM25 在这三件事上都不吃亏，配一个好的检索接口甚至领先。

如果想看它在 RAG 里的位置，可以顺着看这两篇：[RAG 没死，死的是它当初的假设](/#/post/rag-is-not-dead)、[Agent 的记忆该怎么分层](/#/post/agent-memory-architecture)。

## 参考

- Robertson & Zaragoza, *The Probabilistic Relevance Framework: BM25 and Beyond* — BM25 原始推导
- [Which RAG Paradigm Wins at Scale?（arXiv 2607.26497）](https://arxiv.org/html/2607.26497v1) — 嵌套语料扩展实验、Pareto 前沿、构建墙
- [Piika: Is Lexical Retrieval Sufficient?（ACL 2026.realm-1.104）](https://aclanthology.org/2026.realm-1.104.pdf) — 参数调优带来的 18 个点
- [ReFind（arXiv 2608.12888）](https://arxiv.org/html/2608.12888v1) — 纯词法 + turn 粒度索引的 agent 记忆
- [BEIR（arXiv 2104.08663）](https://arxiv.org/html/2104.08663v3) — 零样本泛化与域重叠相关性
- [Why Vector Search Alone Isn't Enough（InfoQ）](https://www.infoq.com/articles/vector-search-hybrid-retrieval-rag/) — enable/disable runbook 案例
- [Vector and Full-Text Search for AI Agents（PingCAP）](https://www.pingcap.com/blog/vector-and-full-text-search-for-ai-agents/) — 错误码与标识符的分工
- [Why RAG Complexity Should Be Earned（Towards Data Science）](https://towardsdatascience.com/why-rag-complexity-should-be-earned/) — 23,088 题金融基准
- [Practical BM25 Part 3: picking b and k1（Elastic）](https://www.elastic.co/blog/practical-bm25-part-3-considerations-for-picking-b-and-k1-in-elasticsearch) — 参数区间与实验依据
- [Lucene BM25Similarity API](https://lucene.apache.org/core/9_1_0/core/org/apache/lucene/search/similarities/package-summary.html) — 默认 k₁=1.2、b=0.75，IDF 的 ln(1+x) 形式
