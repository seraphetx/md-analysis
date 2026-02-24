# Business Decision Knowledge Base

通过收集、整理和分析商业信息，推导并支撑商业决策的结构化知识库。

## Rules

- **Documentation only**: 仅创建文档文件（.md），不创建任何代码文件。
- **Language**: 文档可使用中文或英文。
- **Format**: 所有新文档使用 Markdown (.md) 格式。
- **Methodology first**: 文档拆解遵循 `knowledge/methodology/document-analysis.md`，决策推导遵循 `knowledge/methodology/decision-framework.md`。
- **Knowledge as ground truth**: `knowledge/facts/` 和 `knowledge/assumptions/` 中的内容作为后续所有分析的默认正确前提。
- **Traceability**: 每条知识标注来源文档、录入日期和可信度评级。

## 目录结构

```
bussiness/
├── CLAUDE.md                              # 本文件：项目说明、工作流、模板
├── sources/                               # 原始文档存放区
│   └── {document-name}.md                 # 原始文档（或摘录）
├── analysis/                              # 拆解分析区（每篇源文档对应一份）
│   └── {document-name}.md                 # 拆解结果：事实/观点/预设条件/结论
├── knowledge/                             # 公共知识库
│   ├── methodology/                       # 方法论与理论依据
│   │   ├── document-analysis.md           # 文档拆解方法论
│   │   ├── decision-framework.md          # 决策推导框架
│   │   └── {method}.md                    # 其他方法按需新增
│   ├── facts/                             # 已验证的事实，按主题拆分
│   │   └── {topic}.md                     # 如 market.md, finance.md
│   └── assumptions/                       # 公认的预设条件，按主题拆分
│       └── {topic}.md                     # 如 market.md, regulation.md
└── decisions/                             # 决策推导与结论
    └── {decision-topic}.md                # 基于知识库推导的决策文档
```

| 目录 | 职责 | 何时写入 |
|------|------|----------|
| `sources/` | 存放待分析的原始文档或摘录 | 用户提供文档时 |
| `analysis/` | 保留拆解过程，一篇源文档对应一份分析 | 分析源文档时 |
| `knowledge/methodology/` | 分析方法论、理论依据、推理框架 | 初始化时创建，后续按需补充 |
| `knowledge/facts/` | 按主题存放已验证事实 | 从分析中沉淀可信事实时 |
| `knowledge/assumptions/` | 按主题存放公认前提假设 | 从分析中沉淀可复用前提时 |
| `decisions/` | 基于公共知识推导的决策文档 | 做决策推导时 |

## 工作流

### Step 1: 录入源文档 → `sources/`

将待分析的成文文档放入 `sources/`，保持原文或关键摘录。文件命名使用描述性名称。

### Step 2: 拆解分析 → `analysis/`

依据 [`knowledge/methodology/document-analysis.md`](knowledge/methodology/document-analysis.md) 中的方法论，对每篇源文档生成一份分析文件，拆解为四个维度：

| 维度 | 说明 |
|------|------|
| **事实** | 可验证的客观数据、事件、数字 |
| **观点** | 作者或来源的主观判断、评价 |
| **预设条件** | 分析中隐含或显式的前提假设 |
| **结论** | 文档得出的推断或建议 |

每条内容标注来源文档和可信度评级（高/中/低）。

### Step 2.5: 搜索查证 → 更新 `analysis/` 和 `knowledge/`

分析完成后，对分析文档中"需进一步验证的内容"使用搜索工具（WebSearch）进行独立查证：

- **查证范围**：事实性数据的准确性、引用来源的机构背景与可靠性、关键数据点的原始出处与争议
- **查证方法**：通过 WebSearch 搜索权威来源（官方数据、学术论文、主流财经媒体）进行交叉验证
- **结果处理**：
  - 将查证结果写回 `analysis/` 对应文档的"需进一步验证的内容"章节，标注验证日期
  - 根据查证结果调整相关条目的可信度评级
  - 将查证中发现的新事实沉淀到 `knowledge/facts/`（标注验证来源链接）
  - 如查证发现原始数据存在争议，在对应的 `knowledge/` 条目备注中注明争议内容和各方观点

### Step 3: 沉淀到公共知识库 → `knowledge/`

将经过验证、有复用价值的内容按主题归入：
- `knowledge/facts/` — 已验证的事实
- `knowledge/assumptions/` — 公认的前提假设

规则：
- 主题文件按需创建（如第一次出现市场相关事实时创建 `facts/market.md`）
- 每条知识标注：来源文档、录入日期、可信度
- 公共知识库中的内容作为后续所有分析的**默认正确前提**

### Step 4: 决策推导 → `decisions/`

依据 [`knowledge/methodology/decision-framework.md`](knowledge/methodology/decision-framework.md) 中的推导框架，基于 `knowledge/` 中的公共知识进行推导，输出决策文档。

---

## 文档模板

### 源文档模板 (`sources/`)

```markdown
# {文档标题}

- **来源**: {来源名称/链接}
- **日期**: {文档日期}
- **录入日期**: {录入日期}
- **类型**: {研究报告/新闻/分析文章/内部文档/...}

---

{原文内容或关键摘录}
```

### 分析文档模板 (`analysis/`)

```markdown
# 分析：{源文档名称}

- **源文档**: `sources/{document-name}.md`
- **分析日期**: {日期}
- **分析方法**: 参照 `knowledge/methodology/document-analysis.md`

## 文档概述

{简要说明文档的主题、目的和来源背景}

## 事实 (Facts)

| # | 内容 | 可信度 | 验证来源/备注 |
|---|------|--------|---------------|
| F1 | {事实描述} | 高/中/低 | {备注} |

## 观点 (Opinions)

| # | 内容 | 持有者 | 可信度 | 备注 |
|---|------|--------|--------|------|
| O1 | {观点描述} | {谁的观点} | 高/中/低 | {备注} |

## 预设条件 (Assumptions)

| # | 内容 | 类型 | 可信度 | 备注 |
|---|------|------|--------|------|
| A1 | {预设描述} | 显式/隐式 | 高/中/低 | {备注} |

## 结论 (Conclusions)

| # | 内容 | 依赖的前提 | 可信度 | 备注 |
|---|------|-----------|--------|------|
| C1 | {结论描述} | A1, F1 | 高/中/低 | {备注} |

## 沉淀建议

{标注哪些内容建议沉淀到 knowledge/facts/ 或 knowledge/assumptions/，以及归入哪个主题}
```

### 知识条目模板 (`knowledge/facts/` 和 `knowledge/assumptions/`)

```markdown
# {主题名称}

## 条目

| # | 内容 | 来源 | 录入日期 | 可信度 | 备注 |
|---|------|------|----------|--------|------|
| 1 | {描述} | `sources/{doc}.md` | {日期} | 高/中/低 | {备注} |
```

### 决策文档模板 (`decisions/`)

```markdown
# 决策：{决策主题}

- **决策日期**: {日期}
- **推导框架**: 参照 `knowledge/methodology/decision-framework.md`
- **状态**: 待定/已决策/已执行/已复查

## 决策问题

{一句话描述需要做出的决策}

## 背景

{决策的背景和上下文}

## 依据的知识

### 事实依据
- {引用 knowledge/facts/ 中的条目}

### 前提假设
- {引用 knowledge/assumptions/ 中的条目}

### 知识缺口
- {标注缺少哪些信息}

## 选项分析

### 选项 A: {名称}
- **描述**: ...
- **前提条件**: ...
- **收益**: ...
- **成本与风险**: ...

### 选项 B: {名称}
（同上结构）

### 选项 C: 不行动
（同上结构）

## 推荐

- **推荐方案**: {选项名称}
- **核心理由**: {1-3条}
- **关键前提**: {该推荐成立所依赖的最重要前提}
- **主要风险**: {及应对措施}
- **触发复查条件**: {在什么条件下应重新评估}

## 下一步行动

1. {具体步骤}
```
