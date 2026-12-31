---
name: reading-code-for-social-science-paper
description: Extract reading-code content from social science journal papers using the 14-code scheme WTD, SPL, CPL, GAP, RAT, ROF, RCL, RTC, WTDD, RFW, POC, MOP, RPP, WIL. This skill should be used when a user asks to read, annotate, decode, or summarize an academic paper with reading codes, or to identify its claims, literature critique, research gaps, contributions, and future research opportunities. Outputs page-located verbatim quotes plus Chinese summaries.
agent_created: true
---

# 社会科学期刊文献阅读密码提取

按阅读密码表逐项提取论文内容，输出带页码的原文摘录与中文提炼。

## 触发场景

用户给出期刊论文 PDF 或正文，要求按阅读密码提取内容、做文献解码笔记、找研究空白或未来选题。

## 工作流程

1. 读取 `references/codebook.md`，掌握 14 个密码的位置、名称、含义与识别线索。
2. 输入是 PDF 时先按 `workbuddy-pdf` 流程提取正文，保留 PDF 文件页序。正文过长时先定位章节结构再分段读，不要把全文塞进上下文。
3. 按功能而非按标题扫描。社会科学期刊常把文献综述并入前言，把研究局限与未来研究并入讨论与结论。同一密码可命中多处，按出现顺序排列。
4. 提取阅读密码 10 项 WTD、SPL、CPL、GAP、RAT、ROF、RCL、RTC、WTDD、RFW。每条给出精确原文摘录、页码，以及一句中文提炼。原文没有对应内容时标记未出现，不补写。
5. 推导批判性阅读密码 4 项 POC、MOP、RPP、WIL。这四项不是作者原文，须标注推断，并给出支撑该推断的原文页码依据。
6. 参照 `references/example-amasawa-2025.md` 的格式与颗粒度输出。默认交付中文 Markdown 表格，表头齐全。

## 输出模板

阅读密码

| 位置 | 密码 | 原文摘录 | 页码 | 中文提炼 |
| --- | --- | --- | --- | --- |
| 前言 | WTD | 原文短句 | p. X | 中文概括 |

批判性阅读密码

| 密码 | 推断内容 | 推断依据 | 页码 |
| --- | --- | --- | --- |
| POC | 可批评的缺陷 | 对应原文或论证缺口 | p. X |

## 硬性规则

- 原文摘录必须逐字准确，不改写，不合并不同段落的句子。
- 页码一律用 PDF 文件页序格式 p. X，印刷页码不同时单独注明。
- 摘录控制在 1 至 3 句，优先取最能体现密码功能的句子。
- 阅读密码与批判性阅读密码分表输出，批判性阅读密码每条都标注推断。
- 密码之间概念相邻时按主导功能归类。CPL 侧重指出前人不足，GAP 侧重指出缺失成分，RAT 侧重论证本研究的必要性，RCL 与 RTC 侧重与既有结论的方向关系。
- 证据不足时标记疑似或未出现，不凭主题猜测。
