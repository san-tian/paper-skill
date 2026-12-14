---
name: paper
description: 编写、修订和审校系统与 AI Infra 顶会学术论文（OSDI/SOSP/ASPLOS/MLSys 风格）：提炼高层次研究问题、规范章节结构与流畅行文、设计顶会风格图表与实验消融、核查数据诚实边界，并支持同步至飞书等审阅文档。
---

# Paper Skill

把系统研究工作写成符合 OSDI / SOSP / ASPLOS / MLSys 审稿标准的高密度学术论文：立意抽象到位、行文如流水、图表克制直观、实验与主张严丝合缝。

## 文件索引

```text
.
├── SKILL.md                          # 顶会论文写作、图表、实验与审校主流程
├── README.md -> SKILL.md
├── .gitignore                        # 忽略本地化配置与缓存
├── references/
│   ├── writing-craft.md              # 摘要、Intro、Prelim、Design、Impl、Related Work 细则
│   ├── figures-and-tables.md         # 顶会图表风格、信息密度、对齐规范与 Caption 规则
│   └── reviewer-defense.md           # 实验布局、同内核消融、口径诚实与审稿防御清单
└── agents/
    └── openai.yaml                   # Skill 界面配置
```

## 协作分工

本 Skill 主维护学术论文的立意提炼、章节组织、学术行文、顶会图表风格与实验论证规范。通用 Skill 编写与同步规则由 [skill4skill](https://github.com/san-tian/skill4skill/blob/main/SKILL.md) 维护；面向读者或团队的详尽代码教学与 HTML 讲解由 [Teaching](https://github.com/san-tian/teaching-skill/blob/main/SKILL.md) 维护；PR 变更说明由 [PR Statement](https://github.com/san-tian/pr-statement-skill/blob/main/SKILL.md) 维护；GPU kernel 级 CTA/数据流细粒度拆解图可按需参考 [Kernel Visualize](https://github.com/san-tian/kernel-visualize-skill/blob/main/SKILL.md)。

## 核心工作流

1. **立意对齐与基线定界（先框架、后动笔）。**
   - 动笔前先与用户对齐：核心指标、主打对比基线（按学术惯例**不强行与同期工作做主表对比**）、2–3 个高层次 Challenge 与对应 Solution、以及第 3–5 章的大纲框架。
   - 论文只面向外部读者呈现最终统一设计，**不提历史迭代版本、内部实验代号或聊天背景**。
   - 核心主张与指标必须闭环：检查主打机制是否真的直接改善核心指标；若系统同时含“基线加速”和“核心新机制”，先算清二者的独立贡献，避免把次要工程优化包装成核心 idea 的收益。
2. **学术写作与章节分工（细节见 [写作规范](references/writing-craft.md)）。**
   - **Research-level 抽象**：摘要与 Intro 用标准 Infra 术语提炼高层次研究问题，不堆工程参数与实现琐碎，也不写空洞防御性 AI 套话（如“我们证明现有工作未能解决三大根本挑战”）。摘要中 Solution 一句话收束，字数对标同领域标杆。
   - **流畅行文与无列表规范**：句与句、段与段自然过渡，像人类学者写作；**除 Introduction 外，正文与参考文献禁止使用项目列表（bullet / numbered list）**，全部写为连贯学术段落。
   - **边界场景极简引入**：应用/硬件约束（如固定帧率传感器限制）用 1–2 句极短话点出机制，保持全文纯正 Infra 口吻；避免用杂乱多符号公式替代直觉，优先用“1 行核心公式 + 1 张清晰机理图”讲清。
   - **各章职责清晰**：第 2 章（Preliminaries & Motivation）聚焦问题定义与底层细粒度资源瓶颈（不放端到端 SLA/吞吐）；第 3 章（Design）讲抽象机制、动机与端到端链路完整性，节名简洁对仗；第 4 章（Implementation）只写与第 3 章核心 idea 直接相关的实现，辅助工程剪枝一句带过；跨硬件解析外推放 Discussion；Related Work 顺藤摸瓜覆盖直接与间接引用文献。
3. **顶会图表与排版（细节见 [图表规范](references/figures-and-tables.md)）。**
   - 先对标已发表顶会论文真图（如 OSDI/ASPLOS/MLSys 标杆）再画图，**杜绝 AI 味模板**（去掉图内 `Figure N:` 大标题、`!`/`★`/警告卡片、多余边框和冗余数值标注）。
   - **3 秒看懂、信息密度适中、零跨图/左右子图冗余**：多子图须有明确分工（如左图微观机理时间轴、右图宏观趋势对比），图内文字极简；**并排子图的标题基线、顶部边缘、底部坐标轴线和轴标签高度必须严格对齐**。
   - 统一 Caption 格式：`Figure N: Short title. Optional one-sentence description.`（图下表上）。
4. **实验设计与诚实核查（细节见 [实验与审稿防御](references/reviewer-defense.md)）。**
   - 主实验直接佐证核心指标，删除偏离主线的拼凑实验；每个 Evaluation 小节围绕 1 个主问题组织，不机械双拼，也不把单一对比基线单独拆成一节。
   - 必须包含针对核心底层假设的**内部机制实证小节**（以具体机制命名，不用“Mechanism Verification”这类泛泛标题）及**隔离核心 idea 的同内核消融**。
   - 严格区分实测、推导与占位数据：受硬件/容器权限限制暂无法实测的指标必须显式标注计算口径与 TODO；不同测试集或静态/动态口径不得混比成功率。
5. **审阅交付与同步。**
   - 同步飞书等云文档时，剥离与文档标题重复的顶部 H1 及 HTML 注释，保留紧贴图片下方的可见图注行（因飞书隐藏 Markdown 图片 alt-text），推送后核对 `warnings` 为空与图片数量一致。

## 交付前验收清单

- [ ] 摘要与 Intro 中的 Challenge / Solution 为 Research-level 抽象、一一对应，无工程流水账与 AI 防御性套话，未提及历史版本。
- [ ] 引入领域或硬件约束的句子极简凝练，全文保持 Infra 视角，无杂乱冗余公式。
- [ ] 除 Introduction 外，全文（含 §2、§3、§4、§5 与 References）无任何项目列表。
- [ ] §2.3 未放端到端 SLA/吞吐，聚焦底层细粒度硬件资源饱和度并以清晰表格呈现。
- [ ] §3 章节命名简洁对仗、体现整条链路完整感且无小节重复；§4 只含与 §3 核心 idea 相关的实现。
- [ ] 关键指标使用学术界标准术语，Related Work 覆盖直接对比文献及其关键前序文献。
- [ ] 主实验与核心主张严格对齐，每节聚焦单一主问题，含具体命名的内部机制实证与同内核消融。
- [ ] 所有实测、估算占位、静/动态测试口径已明确区分，无跨数据集混比或未验证结论越界。
- [ ] 每张图经肉眼视觉核查：无图内大标题/警示符号/冗余文字，无跨图或左右子图语义重复，并排子图顶/底高度与标题基线严格对齐。
- [ ] 图注/表注遵循 `Figure/Table N: Short title. Optional description.`，全文编号与引用严格连续一致；云文档同步已核对无警告。

## 反馈与沉淀

收到新的论文修改意见后，先落实到当前文稿和图表；将可跨论文复用的写作、构图或实验规范沉淀进本 Skill 对应文档，项目具体数字仅作脱敏或显式标注的 `Example / Case`，通用 Skill 编写规范按 [skill4skill](https://github.com/san-tian/skill4skill/blob/main/SKILL.md#维护约定) 协同维护。

## Git 同步与发布

仓库：[san-tian/paper-skill](https://github.com/san-tian/paper-skill)。通用规则见 [skill4skill](https://github.com/san-tian/skill4skill/blob/main/SKILL.md#git-同步与发布)。

- **当前方式：直推 `main`。** 本 Skill 每次修改后正常提交并直接 push 到 GitHub 的 `main` 分支（不默认使用 force push 或覆盖他人提交；出现远端更新先整合变更，遇到分支保护不绕过）。
- 发布方式由用户决定并记录在本节，持续有效；不因自行判断成熟度而切换，也不逐次重复询问。
- 交付时明确报告提交链接及实际同步状态。
