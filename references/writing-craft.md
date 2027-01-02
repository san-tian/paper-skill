# 论文各章节写作与行文规范

本文件沉淀系统 / AI Infra / ML / NLP 顶会论文（OSDI / SOSP / ASPLOS / MLSys / ICML / ACL）的结构化写法、去 AI 味语言禁区与各章节逻辑流规则。

## 1. 全文语言、标点与命名硬规范（去“AI 味”）

- **禁用 AI 味标点与滥用连字符**：
  - 禁止在正文使用**破折号（em-dash `—`）**。
  - 禁止在正文句子中使用**冒号（`:`）**（改用完整从句或分句表达）。
  - 禁止使用**分号（`;`）**（改用逗号连接或拆成两个短句）。
  - **克制短连字符（hyphen）**（*Case: ACL*）：除学术界约定俗成的固定术语（如 `multi-LoRA`、`long-context`、`encoder-decoder`、`low-rank`、`feed-forward`、`fine-tuning`）和模型专名外，禁止随手拼造生硬的临时复合连字符（如 `quality-preserving`、`prefill-time`、`local-window`、`decoder-half`），优先使用自然英语词序。
- **禁用非学术/口语/AI 味句式**：
  - 避免句首用土气连接词（如 `Because ...` 起句）或生硬空泛起手（如 `Our design rests on a ... property`）。
  - 禁止在正文中使用**设问句/反问句**（如 `Why naive concurrency stalls stems from...`）。
  - 禁止空洞清单式过渡句（如 `Three findings stand out.`）。
  - 禁止把系统目标写成模糊副词（如 `co-execute cleanly`、`harmoniously`）。
  - 禁止**防御性写作**（如被前文语境污染而写出的反驳式废话：`Higher rate is not inherently better for responsiveness`）以及空洞吹捧（“首次系统性地”“未能解决三大根本挑战”）。
  - 禁止把写给审稿人的内部意图赤裸直白写进正文（如 `We evaluate X around its two primary goals, lowering ... and raising ...` 或粗暴直给 `Our primary metrics are ...`）。
- **区分 Intro 与 Methods / Evaluation 的叙事语气**：
  - Intro 可适度具备问题推进感；**Methods 与 Evaluation 必须平实、严谨、客观陈述机理与结果**，严禁使用中文悬疑故事式的叙述腔（如 `Co-execution is first impossible unless ...`、`To verify why X adapts ...`）。
  - 把握**学术性与清晰简洁的平衡**：不能写成口语化的 normal 表达，也不堆砌晦涩拗口的自造词把简单逻辑绕复杂。
- **标题、小标题与术语命名铁律**：
  - **标题高度、选词与克制命名**（*Case: ACL*）：标题须提炼工作的范式意义而非罗列底层做法，但也严禁浮夸口号（如 `Next Frontier`）；核心形容词必须取自同领域已发表顶会论文常用词（如 `Transparent`、`Zero-Cost`），禁用博客/营销词（如 `Seamless`）。不强行给工作造拗口浓缩名或缩写（如 `CED-LoRA`、`InvarLoRA`）；自然多词概念短语更直观时不必起浓缩名，也不必把方法名硬塞进标题。
  - **警惕跨子领域术语撞车**（*Case: ACL*）：动笔前对齐目标社区与团队惯用词（如在 LLM / Agent 语境下，`Memory` 特指长期记忆机制，绝不能把 KV Cache / Prompt Context 称为 `Memory`；同时遵循社区通用短语如 `Multi-LoRA Serving`）。
  - **小标题（`\subsection` / `\paragraph`）学术规范**（*Case: ACL*）：
    - 严禁出现 `and`；若一节确实包含两件独立的事，直接拆成两节，不硬挤在一起。
    - 严禁使用**问句形式**的小标题（如 `What Does Cache Preservation Cost During Adaptation?`），一律使用平实客观的陈述性名词短语。
    - 保持 **2–3 个词**、平实克制、同级抽象平行的标准学术路标（*Example*：`Preliminaries`、`Overview`、`Experimental Setup`、`Architectural Comparison`、`Placement Ablations`、`Downstream Benchmarks`、`Serving Throughput`、`Concurrency Scaling`、`Replay Fidelity`、`Adapter Switching`）。
    - **严禁把具体超参数/规模数字（如 `Rank-32`、`1,000-RPM`）、具体模型版本号或括号代号（如 `DeepSeek-V4.1-Flash`、`(NST-100)`）、以及工程/博客黑话（如 `Deployed`、`Live`、`Prefix-Key`、`Three-Phase`）塞进小标题**。
  - 核心方法/系统命名须对标领域顶会（如 *PagedAttention*、*NanoFlow*、*POD-Attention*），做到简短直白且带硬件/系统锚点（*Example*：`Intra-SM VLM–FM Multiplexing` 优于生硬的 `static resource-bounded co-execution`）。
  - 不在正文或附录暴露内部函数/算子实现代号、实验脚本标识或批次名（*Example*：不写 `pod_fm_attn`、`Campaign A/B`、`decoder-half`、`part3c_...`），不造模糊黑话（*Example*：不用含义不明的 `resource-rule violations`）。
  - 绝不以尚未在前文定义过的新概念直接开段（*Example*：未定义 `serial wall` 前不能在段首突然以它主语起句）。
- **列表唯一允许处**：全文仅 Introduction（如末尾 Contributions）可使用项目列表；**Intro 之后正文、Method、References 与附录一律禁用项目列表与编号段落列表（`1. ... 2. ... 3. ...`）**，全部写为连贯学术段落或规范小节（*Case: ACL*）。
- **修改已有定稿段落的协作原则**：对用户已经打磨认可的段落（尤其是摘要），禁止擅自推翻重写；如需压缩或调整，优先通过 PR 句内 Diff 呈现具体删改对照，不靠大段口头文字解释改了哪里。

## 2. 会议模板、页数预算与摘要（Abstract）

- **尽早切入目标会议 LaTeX 模板与结构规范**：
  - 初稿完成后尽快切到目标会议官方模板（如 ICML 8 页、**ACL / ARR 长文审稿版正文严格 ≤ 8 页**），参照同赛道近年代表作校准各章篇幅与排版密度；正文凑满页数上限但严格不溢出，若有空位优先补充高价值单栏机制示意图而非凑字数。
  - **ACL / ARR 专属结构规范（Venue: ACL）**：
    - 8 页硬上限覆盖 Title/Abstract 至 `Conclusion` 及全部正文图表（短文 ≤ 4 页；Camera-Ready +1 页），多出一行即存在 desk-reject 风险。
    - `Limitations`（强制必填，紧随 `Conclusion` 之后、`References` 之前）、`Ethical Considerations`（可选）、`References` 与 `Appendices` 均不计入 8 页正文页数。
    - 推荐 8 页 ACL 6 章布局：`1 Introduction` → `2 Preliminaries` → `3 Method`（含 `Overview`、原理/架构分析与完整推理系统设计，如 `Prefix Cache Sharing` / `Local Window Replay` / `Multi-Adapter Execution`，**绝不把推理方法拆到后面的实验章，也不让推理方法单薄失衡**）→ `4 Experiments`（含统一 `Experimental Setup`，将模型实验与 Serving 实验统一收束在同一章下，**不单独另起平行的 `Serving Evaluation` 大章**）→ `5 Related Work`（置于 Conclusion 前可保持前半篇叙事冲力）→ `6 Conclusion` → `Limitations` & `Ethical Considerations` → `References` → `Appendices`。
- **摘要黄金节奏（对标 vLLM / DistServe / NanoFlow / POD-Attention / RLinf / ACL 顶会）**：
  - **长度与比例平衡**（*Case: ACL*）：约 **150–175 词（约 22–26 行）**，避免臃肿塞满首页整左栏，也避免“背景过短、实验过长”的头轻脚重；推荐背景与痛点（~25%–30%）→ 方法范式与架构匹配（~30%–35%）→ 精炼量化结论（~25%–30%）→ **1 句收尾总结**（~10%，呼应标题与核心立意，不能戛然而止在某个局部实验指标上）。
  - **早亮工作**：`We present` / `We propose` 必须出现在摘要前 **30%–40%**（约第 3 句、第 7–10 行），不能拖到后半段。
  - **逻辑严丝合缝与可读性**（*Case: ACL*）：摘要中每一项实验结论都必须直接验证前句已交代的方法机制，不得凭空跳出未铺垫的模型或指标；非人人皆知的系统缩写首次出现写全称（如 `time to first token` 优于直接抛 `TTFT`）。
  - **痛点段不提前剧透具体解法**：在 `We present` / `We propose` 之前只陈述共性问题与并发瓶颈，不要先抛出偏具体的实现手段（如“在单卡上重叠相邻两帧”）再否定它，否则读感突兀且与后文撞词。
  - **摘要严禁塞入工程实现细节**：对标顶会原文，摘要只写**高层设计范式与核心抽象**，绝不写 buffer 槽位、CUDA Graph 捕获、single-wave、L2 eviction、DRAM pacing 等 Implementation 底层细节。
  - **旧稿推倒重写优先于局部微调**（*Case: ACL*）：当原始草稿逻辑本身杂乱或博客味过重时，不要在旧句上反复微调，应直接按顶会摘要范式彻底重写。
  - **反 AI 禁忌**：不在摘要反复点名某篇前人工作，不加无信息量限定词，绝不提及自身历史版本或迭代过程。

## 3. 引言（Introduction）

- **篇幅与收尾**：在 8 页会议模板中，Intro 通常控制在 **Page 2 左栏底左右收束**，避免冗长拖沓。
- **写作 Flow**：`应用价值与核心指标 → 现有串行方案瓶颈（配 Teaser 图）→ 直观并发机会与现有共享局限 → 2 个结构性 Challenge → 方法洞察与三层概览 → Contributions`。
- **篇幅倾斜原则（简单观察少写、核心方法略多但克制）**：若前置硬件观察较为直观简单，用极少字数点出即可，把相对多一点（但也克制）的字数留给我们的系统设计与实现。
- **自然引入部署约束**：应用或传感器硬约束（如固定帧率相机丢帧）必须顺着上下文逻辑自然引入，不得凭空突兀硬插。
- **Contributions 严格呼应摘要**：贡献列表与摘要的核心主张、范式命名及量化结果保持一致。

## 4. 背景与动机（§2 Background / Preliminaries）

- **裁剪无关模型细节**：只保留与后续系统设计直接相关的执行阶段与数据依赖；对后续论证没有影响的模型子模块/变体细节果断删简。
- **概念定义严格先后递进**：先形式化最核心指标（*Example*：先讲清楚异步推理下的 `reaction latency`），再展开建立在其上的次生机制（*Example*：再讲 `drop` 丢帧量化），避免因果倒置。
- **聚焦核心机会与单一清晰逻辑链**：§2.2 紧扣核心机会（*Example*：*Cross-Frame Overlap Opportunity*），按“串行受限 → 跨帧无依赖 + 阶段资源互补 → 现有共享机制为何难以释放该机会”一线贯通，避免两段反复兜圈子。
- **公式极简且配图**：只保留 1 行直觉公式，复杂时序或离散跳变用清晰机理图替代多行代数推导。
- **§2.3 边界约束**：分析现有共享机制局限时，不提前放端到端 SLA / P95 / 吞吐曲线，聚焦细粒度底层硬件瓶颈与结构性对比矩阵。

## 5. 系统设计（§3 Design）与实现（§3.5 / §4 Implementation）

- **大改前先对齐整章大纲与逻辑顺序**：确认各小节先后关系（例如由内而外：`Overview → Per-SM → Dispatch → Memory → Implementation`，或 ACL 范式：`Overview → Theoretical Condition → Architectural Regimes → Prefix Cache Sharing → Local Window Replay → Multi-Adapter Execution`）；整套方法（算法/理论与推理系统设计）须统一收束且篇幅均衡地放在 Method 章内，避免推理方法单薄或被割裂到实验章节。
- **单开 Overview（§3.1）的学术美学**：
  - 开章首句须有高层学术承接（先承接核心硬件饱和前提，再自然过渡到静态资源约束，不生硬以 `Our goal is ...` 或土气句子直接开篇）。
  - 交代各小节路线时，必须讲清它们之间的**内在因果或层级递进逻辑**（为什么先做 A、再做 B、再做 C），不能干巴巴枚举。
  - **Design 章不提前塞实验结果数字**（具体实测帧率/延迟留给 Evaluation），且通用架构描述避免过度绑定 low-level 应用词（*Example*：用 `arrival period` / `control rate` 替代反复强调 `camera`）。
- **次要辅助机制归位**：服务于核心 idea 的辅助工程机制（*Example*：双槽 KV 缓冲）不放首位、不单占主章节标题，统一收进 Implementation 简要说明。
- **每个设计小节必须“Why + How”闭环且符号规范**：
  - 必须讲透**为什么这样设计（必要性与理论/物理依据）**，以及**公式/约束确立后具体如何施加到系统中**，防审稿人 challenge 经验公式无依据。
  - SM/资源建模符号与公式写法参照同领域 Infra 顶会惯例，多行方程居中对齐排版整洁，不把多个不等式丑陋挤在一行。
  - 叙述线性清晰，读者一遍即可看懂，避免长句套娃或前后跳跃。
- **Implementation 保持适度抽象**：
  - 尤其在 8 页会议中，Implementation 应呈现补充性的高层次系统思想，而不是把底层工程老底全抖出来。
  - 若内容精炼，直接写为**一整段连贯文字**，避免堆砌多个加粗小标题把一节切碎让人头晕；纯辅助工程剪枝一句带过。

## 6. 相关工作（Related Work）、讨论与附录规范

- **Related Work 写法**：
  - 按研究脉络**归纳分类与评述**，严禁清单式枚举论文；小标题同样**禁止含 `and`**，且**每个小段严格聚焦单一主题**（不把两类独立文献硬拼在同一段，如把 `Multi-LoRA serving and KV-sharing models` 拆为两段各自展开，*Case: ACL*）。
  - **拿捏提及自身工作的分寸**：既不要露骨地写“本工作基于前人拓展”，也不要删到完全不提自己；每段末尾用 1 句自然点出本文相对该路线的差异或互补定位即可。
  - 溯源完整覆盖直接对比引擎、关键前序工作与相邻 GPU 共享/异步控制方向。
- **Discussion 与 Draft 边界**：
  - 跨硬件架构解析外推归入 Discussion；**在论文草稿阶段，若某项硬件实测（如裸机计数器）计划后续补齐，不要在 Limitations 中提前写死“缺少该实测”**。
- **附录克制与同级质量**：
  - Extended Related Work 控制体量，对照同领域已发论文（不无故铺陈过长）；系统范式对比表等归入附录相关工作。
  - 按目标会议规范补齐 Impact Statement、AI Use Statement 等声明。
  - **附录的文字、表格与图片必须达到与正文同等的清晰度与排版标准**，绝不允许敷衍粗糙。
