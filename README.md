# 社会科学期刊文献阅读密码提取

[English](README_EN.md)

基于《会读才会写-导向论文写作》的社会科学文献阅读 skill。按 14 个阅读密码拆解社会科学期刊论文，输出带 PDF 页码的逐字原文摘录与提炼，并推导读者视角的批判性阅读密码。

## 目录结构

| 文件 | 用途 |
| --- | --- |
| `SKILL.md` | 触发场景、工作流程、输出模板与硬性规则 |
| `references/codebook.md` | 14 个密码的完整定义、英文识别信号与定位注意事项 |
| `references/example-amasawa-2025.md` | Amasawa et al. (2025) 的完整提取示范 |
| `README.md` | 中文说明 |
| `README_EN.md` | 英文说明 |

## 密码体系

### 阅读密码 10 项

| 位置 | 缩写 | 名称 |
| --- | --- | --- |
| 前言 | WTD | 他们要做什么（What They Do） |
| 文献综述 | SPL | 现有文献综述（Summary of Previous Literature） |
| 文献综述 | CPL | 现有文献批评（Critique of Previous Literature） |
| 文献综述 | GAP | 空白（Gap） |
| 文献综述 | RAT | 理论依据（Rationale） |
| 研究结果/讨论 | ROF | 研究结果（Results of Findings） |
| 讨论 | RCL | 与现有文献观点一致的研究发现（Results Consistent with Literature） |
| 讨论 | RTC | 与现有文献观点相反的研究发现（Results to The Contrary） |
| 结论 | WTDD | 他们做了什么（What They Did） |
| 结论 | RFW | 对未来研究的建议（Recommendations for Future Works） |

### 批判性阅读密码 4 项

| 缩写 | 名称 |
| --- | --- |
| POC | 批评点（Point of Critique） |
| MOP | 明显的遗漏点（Missed Obvious Point） |
| RPP | 待探讨的相关问题（Relevant Point to Pursue） |
| WIL | 能否（Will） |

## 使用方式

在 WorkBuddy 中输入 `@skill:reading-code-for-social-science-paper`，附上论文 PDF 路径或正文，并说明按阅读密码提取。按功能而非章节名扫描，适配文献综述并入前言、未来研究并入讨论的期刊体例。

输出分两张表。阅读密码表包含位置、密码、原文摘录、页码、中文提炼。批判性阅读密码表包含密码、推断内容、推断依据、页码。

## 输出片段

| 位置 | 密码 | 原文摘录 | 页码 | 中文提炼 |
| --- | --- | --- | --- | --- |
| 前言 | WTD | This study aimed to characterize a clothing rental service that meets consumer preferences for garments and services as well as reduces the climate change impact relative to ownership. | p. 2 | 研究目标同时覆盖消费者偏好与相对拥有的减排效果 |

| 密码 | 推断内容 | 推断依据 | 页码 |
| --- | --- | --- | --- |
| POC | 推断 单一日本样本且实际租赁经验不足，订阅制代表性偏弱，外部效度受限 | 作者自承不足 40% 受访者使用过租赁服务，33% 无兴趣 | p. 7 |

完整示范见 `references/example-amasawa-2025.md`，共 29 条逐字摘录，均已与 PDF 文本核对一致。

## 规则

- 原文摘录逐字准确，不改写，不跨段拼接
- 页码采用 PDF 文件页序 p. X，印刷页码不同时单独注明
- 每项摘录控制在 1 至 3 句
- 批判性阅读密码属于读者推断，须标注推断与页码依据
- 证据不足时标记疑似或未出现，不凭主题补写

## 安装

将本仓库复制或解压到 `~/.workbuddy/skills/reading-code-for-social-science-paper/` 即可在 WorkBuddy 中调用。

## 许可

MIT，详见 `LICENSE`。
