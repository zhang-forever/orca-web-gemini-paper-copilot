# 阶段一提示词模板：网页版 Gemini 定大纲与行文逻辑

> 使用说明：将 `<...>` 占位符替换为你的真实研究内容后，通过 Orca 内置浏览器发送给网页版 Gemini。确认输出的大纲与逻辑链条后，保存至本地作为阶段二的写作骨架。

---

## 模板 A：中文学术论文 / 学位论文版

```text
你是一位在【<研究领域/方向>】具有丰富审稿与写作经验的资深学者。我正在撰写一篇【<论文类型：如硕士学位论文第 X 章 / 博士学位论文 / 中文核心期刊论文>】，目标读者是该领域的同行与评审专家。

请根据以下研究背景与核心要素，为我设计一份**结构严谨、逻辑递进清晰、可直接指导后续逐段写作的详细大纲**，暂不要撰写具体正文。

【研究背景与核心痛点】
<简述当前领域背景、现有方法的主要局限以及本文要解决的核心问题>

【本文核心方法与创新点】
1. <创新点/模块一：核心思想与技术细节>
2. <创新点/模块二：核心思想与技术细节>
3. <创新点/模块三（如有）>

【已有实验设计与核心结论】
- 数据集与评价指标：<列出数据集、指标与对比基线>
- 主要发现：<简述关键实验结果与消融验证结论，无需展开具体代码>

【输出要求】
1. 给出完整的分级目录结构（一级、二级、三级标题）。
2. 为每个小节标注 **2–4 句核心写作意图**（说明该段要论证什么观点、如何承上启下）。
3. 明确指出各章节之间（尤其是「问题提出 → 方法设计 → 实验验证」）的逻辑衔接点。
4. 给出建议插入图表的位置及每张图/表应承担的论证任务（如：`图 X：方法整体框架图`、`表 Y：主实验对比结果`）。
5. 如发现当前研究逻辑链条中存在论证缺口或容易被审稿人质疑的地方，请在最后单独列出提醒。
```

---

## 模板 B：英文会议 / 期刊论文版（IEEE / ACM / Springer 等）

```text
You are a senior researcher and experienced reviewer in <Research Area>. I am preparing a paper for <Target Venue, e.g., IEEE Transactions / CVPR / NeurIPS / ICLR>.

Based on the research summary below, please produce a **detailed, publication-grade paper outline and narrative flow plan**. Do NOT draft full prose yet.

[Motivation & Problem Statement]
<Describe the real-world/scientific problem, limitations of prior work, and the specific gap this paper addresses.>

[Proposed Method & Contributions]
1. <Contribution / Component 1>
2. <Contribution / Component 2>
3. <Contribution / Component 3>

[Experimental Evidence]
- Benchmarks & Baselines: <Datasets, metrics, and compared methods>
- Key Takeaways: <Main quantitative/qualitative findings and ablation insights>

[Output Requirements]
1. Provide a structured section/subsection outline (Abstract through Conclusion) tailored to <Target Venue> conventions and typical page budget (<Page Limit, e.g., 8 pages>).
2. For each subsection (and each paragraph in Introduction and Method), specify the **narrative goal** (topic sentence intent, logical transition from the previous part, and key claim).
3. Recommend exact placements and roles for Figures and Tables (e.g., teaser figure, architecture overview, main comparison table, ablation figure).
4. Highlight any potential logical gaps, unsupported claims, or reviewer objections we should address before drafting.
```
