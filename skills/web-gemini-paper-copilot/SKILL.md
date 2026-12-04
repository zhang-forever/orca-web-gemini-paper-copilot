---
name: web-gemini-paper-copilot
description: >-
  Three-stage scientific paper writing workflow pairing Web Gemini (via Orca's
  built-in browser, no Google Cloud API needed) with local agent execution for
  code/data inspection, figure plotting, chunk-by-chunk polishing, verification,
  and file write-back. Use when drafting, structuring, or polishing academic
  theses or conference/journal papers inside Orca.
---

# Web Gemini Paper Copilot

Coordinate **Web Gemini** (high-quality long-context prose & academic polish inside Orca's built-in browser) with **local agent tools** (reading real source code and experiment metrics, generating figures, verifying fidelity, and editing files cleanly) — without requiring any Google Cloud API key.

---

## Prerequisites

1. **Orca Built-in Browser (NOT external Chrome/Edge or standalone Gemini desktop app)**:
   - Load the `orca-cli` skill (or run `orca skills get orca-cli` / `orca browser --help`) before calling browser commands so you use the exact subcommands supported by the installed Orca version.
   - If the user has not opened `https://gemini.google.com` yet, open a tab beside the chat (`orca tab create --url https://gemini.google.com --split right`) and focus it so they can sign in there.
2. **Manual Login to Web Gemini (No Google Cloud API Setup Needed)**:
   - Ensure the user has signed in manually inside Orca's built-in browser at `https://gemini.google.com` (standard or Google One / Gemini Pro / Neon membership). Do NOT send them through Google Cloud OAuth setup (that is only for Gmail/Calendar/Drive).
   - **Never** automate login credentials, bypass CAPTCHAs, or work around anti-bot/human-verification gates. If Gemini asks for login or verification, focus the tab and ask the user to complete it in the browser.
3. **Local Project Workspace**:
   - Access to the paper source (`.tex`, `.md`, etc.), experiment code, logs/metrics, and figure scripts.
   - Never send `.env` files, API keys, passwords, or unrelated private paths to the browser.

---

## 3-Stage Workflow

### Stage 1: Outline & Narrative Logic (Web Gemini)
**Goal**: Lock down structure, section transitions, and figure/table placement before writing prose.

1. **Synthesize local inputs**: Read the user's research notes, code README, or experiment summary locally to collect:
   - Research domain & target venue (e.g., Chinese thesis, IEEE journal, top CS conference)
   - Motivation & problem gap
   - Core method components & contributions
   - Datasets, baselines, metrics, and verified experimental takeaways
2. **Draft the Stage 1 prompt**: Use `prompts/stage1-outline.md` (relative to this skill directory; Chinese or English variant) populated with the collected points.
   - Before sending, verify no `.env` values, secrets, or unrelated private details are included in the prompt.
3. **Send to Web Gemini via Orca Browser**:
   - Keep one dedicated Gemini chat thread for Stage 1 planning so context stays coherent.
   - Wait until Web Gemini finishes streaming completely before reading the response.
4. **Review & persist locally**:
   - Present the outline and any highlighted logical gaps to the user for confirmation.
   - Save the approved outline locally (e.g., `outline.md`) as the anchor for Stage 2.

---

### Stage 2: Local Grounding, Figures & First Draft (Local Agent)
**Goal**: Build a factually grounded first draft and publication figures directly from real code and data.

1. **Inspect local code & results**:
   - Read training scripts, model definitions, config files, and raw evaluation outputs directly from disk.
   - Extract exact numbers, hyperparameters, dataset splits, and ablation tables. Never extrapolate or invent unverified values.
2. **Generate figures & tables locally**:
   - Write or run local plotting scripts to produce crisp, publication-ready figures (PNG/PDF/SVG) and LaTeX/Markdown tables from actual data.
   - If the user has `publication-chart-skill` or similar local skills installed, follow them for styling and layout.
3. **Assemble the full draft skeleton**:
   - Follow the Stage 1 `outline.md` strictly.
   - Populate every section with complete, factually accurate draft prose, preserving exact LaTeX equations (`$...$`, `\begin{equation}`), citation keys (`\cite{...}`), cross-references (`\ref{...}`), and numerical values.
   - Mark any genuinely missing data or pending experiments with explicit `[TODO: ...]` markers rather than guessing.

---

### Stage 3: Chunk-by-Chunk Polish & Verified Write-Back (Web Gemini + Local)
**Goal**: Polish prose section-by-section using Web Gemini while guaranteeing zero corruption of formulas, citations, or numbers.

1. **Chunk small**:
   - Split the target section into small, self-contained chunks of **1–3 paragraphs** (~200–500 words/characters).
   - Never dump an entire chapter into a single Stage 3 prompt; large payloads increase truncation risk and silent edits to formulas or numbers.
2. **Attach strict Stage 3 constraints**:
   - Wrap each chunk using the matching template from `prompts/stage3-polish.md` (relative to this skill directory; Chinese thesis or English IEEE/conference/journal).
   - Before sending, verify the chunk contains no `.env` values, secrets, or unrelated private details.
   - Include 1–2 preceding sentences in the read-only context block when helpful for transitions.
   - Enforce: **output ONLY directly replaceable body text**, with zero conversational preamble, commentary, or markdown wrappers.
3. **Send & wait for full completion**:
   - Submit the prompt in Orca's built-in browser.
   - Poll or wait for the browser's generation-complete state (verify the streaming indicator has stopped and the final sentence is complete) rather than guessing with a short fixed sleep.
4. **Run mandatory Verification Guardrails before writing back**:
   Before applying the polished text to the local manuscript file, check ALL four items:
   - **Completeness**: Confirm the output is not cut off mid-sentence or missing closing braces/environments (`\end{...}`, `$`).
   - **Numeric fidelity**: Compare every number, percentage, unit, hyperparameter, and p-value against the original chunk. Reject or restore any altered values.
   - **Markup & citation fidelity**: Verify every `\cite{...}`, `\ref{...}`, `\label{...}`, `Fig.`, `Table`, inline/display math expression (`$...$`, `$$...$$`, `\begin{equation}`), and technical symbol matches the original chunk.
   - **Clean replacement**: Strip or reject any leaked conversational filler (e.g., "Here is the polished version:" / "以下是润色后的段落：").
5. **Write back & post-polish checks**:
   - Replace only the verified chunk in the local manuscript file.
   - Periodically compile or lint the document (e.g., LaTeX build check) to catch syntax issues early.
   - If the user has optional companion local skills installed (`writing-anti-ai`, `citation-verification`, `paper-self-review`), run them after completing a chapter or full draft.

---

## Quick Verification Checklist

- [ ] Stage 1 outline approved and saved locally before full drafting?
- [ ] All numbers, tables, and figures in Stage 2 traced to real local files?
- [ ] Outbound Stage 1 / Stage 3 prompts free of `.env` values, secrets, or unrelated private paths?
- [ ] Stage 3 chunks kept small (1–3 paragraphs) with strict drop-in replacement prompt?
- [ ] Generation confirmed complete before extracting browser text?
- [ ] Numbers, formulas, citations, and cross-references verified identical before file write-back?
