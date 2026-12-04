# 阶段三提示词模板：逐章逐段小步润色替换

> 使用原则：每次仅发送 **1–3 段**（约 200–500 字/词）的原文片段，强制网页版 Gemini 只输出可直接替换的正文，便于本地校验与安全回写。

---

## 模板 A：中文学术论文 / 学位论文润色版

```text
请对下面 `<<<原文开始>>>` 与 `<<<原文结束>>>` 之间的中文学术论文段落进行学术润色。

【核心目标】
提升句式严谨度、学术规范性与上下文逻辑连贯性，消除口语化、重复冗余以及空泛套话，使其符合中文学位论文 / 学术期刊的表达标准。

【硬性约束（必须全部遵守）】
1. **只输出润色后的正文**：不要输出任何开场白、结束语、修改说明、对比列表或标题（除非原文中本身带有小节标题）。输出必须可以直接整段替换原文。
2. **严禁修改事实与数据**：所有数字、百分比、实验指标、样本量、参数取值、时间与单位必须与原文完全一致，不得增删或四舍五入。
3. **原样保留代码与排版标记**：所有 LaTeX 命令、数学公式（`$...$`、`$$...$$`、`\begin{equation}...\end{equation}`）、引用键（如 `\cite{...}`、`[1]`）、交叉引用与标签（如 `\ref{...}`、`\label{...}`、`图 3-1`、`表 2`）以及英文专业术语/代码标识符必须原封不动保留。
4. **保持技术语义不变**：不得脑补原文未提及的实验结论、机制解释或因果断言。
5. **去套话**：避免使用「值得注意的是」「总而言之」「不难发现」「近年来随着……的飞速发展」等空洞过渡词。

【上下文语境（仅供理解，不要改写或输出）】
- 所在章节：<例如：第 3 章 3.2 节 方法设计与实现>
- 前一段落核心句：<可选：粘贴前一段最后 1–2 句，帮助保持衔接>

<<<原文开始>>>
<在此粘贴待润色的 1–3 段原文>
<<<原文结束>>>
```

---

## 模板 B：英文会议 / 期刊论文润色版（IEEE / ACM / Springer 等）

```text
Please polish the academic English passage between `<<<ORIGINAL>>>` and `<<<END ORIGINAL>>>` for a <Target Venue, e.g., IEEE Transactions / CVPR / NeurIPS> paper.

[Objective]
Improve clarity, conciseness, formal academic tone, and sentence-to-sentence flow while preserving the exact technical meaning.

[Strict Constraints — MUST Follow All]
1. **Output ONLY the polished body text**: Do NOT include greetings, commentary, bulleted explanations, markdown code fences, or extra headings (unless a heading is inside the original block). The output must be a direct drop-in replacement.
2. **Zero factual or numerical drift**: Keep every number, metric, percentage, p-value, hyperparameter, unit, and comparative claim strictly identical to the original.
3. **Preserve all markup and identifiers verbatim**: Do NOT alter or drop any LaTeX commands, inline/display math (`$...$`, `$$...$$`, `\begin{equation}`), citations (`\cite{...}`), cross-references or labels (`\ref{...}`, `\label{...}`, `Fig.~1`, `Table~2`), or code/symbol names.
4. **No hallucinated claims**: Do not invent new causal explanations, citations, or experimental results not present in the original text.
5. **Avoid AI-sounding clichés**: Avoid inflated filler phrases (e.g., "delve into", "pivotal role", "in the realm of", "it is worth noting that", "testament to"). Prefer active, precise scientific prose.

[Context (for coherence only — do NOT include in output)]
- Section: <e.g., Section III-B: Adaptive Feature Fusion>
- Preceding sentence (optional): <Paste the last 1–2 sentences before this chunk>

<<<ORIGINAL>>>
<Paste 1–3 paragraphs here>
<<<END ORIGINAL>>>
```
