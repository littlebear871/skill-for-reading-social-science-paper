# Reading Codes for Social Science Papers

[中文](README.md)

Build upon "How to Read Journal Articles in the Social Sciences: A Very Practical Guide for Students".A skill for decoding social science journal articles with a 14-code scheme. It returns page-located verbatim quotes with Chinese summaries, plus reader-side critical reading inferences.

## Structure

| File | Purpose |
| --- | --- |
| `SKILL.md` | Triggers, workflow, output templates, and hard rules |
| `references/codebook.md` | Full definitions of all 14 codes, English signal phrases, and locating notes |
| `references/example-amasawa-2025.md` | Complete worked example on Amasawa et al. (2025) |
| `README.md` | Chinese documentation |
| `README_EN.md` | English documentation |

## Code Scheme

### Reading Codes (10)

| Typical Location | Code | Name |
| --- | --- | --- |
| Introduction | WTD | What They Do |
| Literature Review | SPL | Summary of Previous Literature |
| Literature Review | CPL | Critique of Previous Literature |
| Literature Review | GAP | Gap |
| Literature Review | RAT | Rationale |
| Results / Discussion | ROF | Results of Findings |
| Discussion | RCL | Results Consistent with Literature |
| Discussion | RTC | Results to The Contrary |
| Conclusion | WTDD | What They Did |
| Conclusion | RFW | Recommendations for Future Works |

### Critical Reading Codes (4)

| Code | Name |
| --- | --- |
| POC | Point of Critique |
| MOP | Missed Obvious Point |
| RPP | Relevant Point to Pursue |
| WIL | Will |

## Usage

Invoke `@skill:reading-code-for-social-science-paper` in WorkBuddy with a PDF path or pasted article text, and ask for reading-code extraction. Passages are matched by function rather than section heading, which suits journals that fold the literature review into the introduction and future research into the discussion.

Output uses two tables. The reading codes table has columns for location, code, verbatim quote, page, and Chinese summary. The critical reading codes table has columns for code, inference, basis, and page.

## Sample Output

| Location | Code | Verbatim Quote | Page | Chinese Summary |
| --- | --- | --- | --- | --- |
| Introduction | WTD | This study aimed to characterize a clothing rental service that meets consumer preferences for garments and services as well as reduces the climate change impact relative to ownership. | p. 2 | 研究目标同时覆盖消费者偏好与相对拥有的减排效果 |

| Code | Inference | Basis | Page |
| --- | --- | --- | --- |
| POC | 推断 单一日本样本且实际租赁经验不足，订阅制代表性偏弱，外部效度受限 | 作者自承不足 40% 受访者使用过租赁服务，33% 无兴趣 | p. 7 |

See `references/example-amasawa-2025.md` for the full example, with 29 verbatim quotes checked against the PDF text.

## Rules

- Quotes must match the source verbatim, with no rewriting or stitching across paragraphs
- Pages follow PDF file order as p. X, with printed page numbers noted when they differ
- Keep each quote to 1 to 3 sentences
- Critical reading codes are reader inferences and must be labeled with their basis and page
- Mark weak evidence as tentative or absent rather than inventing a match

## Installation

Copy or unzip this repository into `~/.workbuddy/skills/reading-code-for-social-science-paper/` to make it available in WorkBuddy.

## License

MIT. See `LICENSE`.
