# Orca Web Gemini Paper Copilot

> **Pair Web Gemini's academic prose quality (via Orca's built-in browser) with local agent execution for code inspection, data grounding, figure plotting, de-AI refinement, and verified file write-back — with zero Google Cloud API setup required.**

一个面向 **Orca Bot** 的开源科研论文写作模板仓库。它把「网页版 Gemini 的长文本组织与学术润色能力」和「本地 Agent 读取项目代码/实验数据、画科研图、去 AI 化、格式校验与写回本地文件」结合起来，让你无需配置 Google Cloud API 或额外付费接口，即可直接在 Orca 中完成从大纲构思到逐段精修的论文写作闭环。

---

## 为什么需要这个模板？

在日常科研论文写作中，单纯使用网页版大模型或单纯使用本地 Coding Agent 各有短板：

- **只用网页版 Gemini**：文风自然、段落衔接与学术表达能力强，但看不到本地代码与最新实验日志，极易「一本正经地编数字」，且每次需要手动复制粘贴、重新排版、容易弄坏 LaTeX 公式和 `\cite{}` 引用键。
- **只用本地 Coding Agent**：读取代码、跑统计、画图和改文件极其可靠，但部分模型在长篇中文学术叙事或英文顶会引言润色上容易显得生硬或带有模板味。

本模板利用 **Orca 内置浏览器** 打通两者边界：**让网页版 Gemini 专注大纲逻辑与语言润色，让本地 Agent 专注事实核查、数据绘图、完整性校验与精确回写**，全程零 API 门槛。

---

## 三阶段工作流（3-Stage Workflow）

1. **阶段一（网页版定大纲与逻辑）**
   将研究背景、核心创新点与关键实验要点整理后，通过 Orca 内置浏览器发给网页版 Gemini，先产出结构化大纲与段落级行文逻辑。确认逻辑闭环后保存至本地，再进入写作。
2. **阶段二（本地梳理与初稿/图表）**
   由本地 Agent 直接读取项目源码、配置文件与实验原始数据，生成出版级科研图表并搭建完整初稿骨架，确保所有指标、公式和引用键有据可查。
3. **阶段三（逐章逐段小步润色替换）**
   将初稿拆分为小段落（每次 1–3 段），附带强约束提示词发给网页版 Gemini，强制其只输出可直接替换的正文；等待生成完全结束并在本地校验公式、引用与数值无误后回写本地文件，并可配合本地去 AI 化与论文自检 skill 进行二次把关。

---

## 环境前提（Prerequisites）

- 已安装并运行 **Orca** 桌面端（确保终端或 Bot 会话中可调用 `orca` CLI 与 Orca 内置浏览器）。
- 拥有可访问 `https://gemini.google.com` 的 Google 账号（普通版或 Gemini 会员均可）。

---

## 快速开始（Quick Start）

### 1. 克隆或下载本模板

将本仓库下载到本地，假设你的 Orca Bot 目录名为 `<bot-folder>`（例如 `~/.orca/bots/paper-copilot` 中的 `paper-copilot`）。

### 2. 安装 `SOUL.md` 与 Skill 到 Orca Bot 目录

**macOS / Linux (bash / zsh)：**

```bash
mkdir -p ~/.orca/bots/<bot-folder>/skills/web-gemini-paper-copilot
cp SOUL.template.md ~/.orca/bots/<bot-folder>/SOUL.md
cp -r skills/web-gemini-paper-copilot/. ~/.orca/bots/<bot-folder>/skills/web-gemini-paper-copilot/
```

**Windows (PowerShell)：**

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.orca\bots\<bot-folder>\skills\web-gemini-paper-copilot" | Out-Null
Copy-Item .\SOUL.template.md "$HOME\.orca\bots\<bot-folder>\SOUL.md"
Copy-Item -Recurse -Force .\skills\web-gemini-paper-copilot\* "$HOME\.orca\bots\<bot-folder>\skills\web-gemini-paper-copilot\"
```

随后打开 `~/.orca/bots/<bot-folder>/SOUL.md`，把显示名称 `<Bot Name>` 以及占位符 `<研究方向/领域>`、`<目标论文类型>` 替换为你的实际信息（`<Bot Name>` 是 Bot 对话中的显示名称，可以与目录名 `<bot-folder>` 不同）。

### 3. 在 Orca 内置浏览器中打开并登录网页版 Gemini

> **使用哪个浏览器？**
> 本模板使用的是 **Orca 客户端自带的内置浏览器标签页**，**不是**系统外部独立安装的 Chrome / Edge / Safari，也**不需要**单独的桌面端 Gemini App。
> 原因：Bot 通过 `orca tab` / `orca snapshot` 等内置浏览器命令直接与网页交互，跨平台开箱即用，不依赖系统级桌面窗口控制权限，也不会被外部安全软件拦截。
>
> **需要去 Orca 设置里配 Google Cloud / Google 连接吗？**
> **不需要。** Orca 里的 Google 连接器是给 Gmail / 日历 / Drive 用的；使用本模板只需在内置浏览器里登录 `gemini.google.com` 即可。

**登录步骤：**

1. **打开页面（任选一种）**：
   - **方式 A（推荐）**：启动 Bot 后直接在聊天框说「帮我在右侧打开 `https://gemini.google.com`」，Bot 会自动在对话旁分屏新建内置浏览器标签页并切换聚焦。
   - **方式 B（手动）**：在 Orca 界面中手动新建一个内置浏览器标签页，访问 `https://gemini.google.com`。
2. **手动登录账号**：在页面中登录你的 Google 账号（支持普通版及 Google One / Gemini 会员账号，如 Gemini Pro / Neon），如遇两步验证或人机校验请亲自完成。
3. **保持登录态与标签页**：登录态会保存在 Orca 内置浏览器会话（profile）中，写作期间保留该标签页即可（若误关，下次让 Bot 重新打开仍会沿用已登录状态）。

### 4. 开始第一次协作（对话示例）

进入你的论文项目目录后，可以直接这样开启阶段一：

```text
请先确认右侧内置浏览器的 https://gemini.google.com 已登录；然后读取我当前项目的文件结构、代码与实验结果，按三阶段工作流先整理背景，发给网页版 Gemini 生成论文大纲与行文逻辑。
```

---

## 目录结构（Repository Layout）

```text
orca-web-gemini-paper-copilot/
├── README.md                                  # 项目说明与三阶段工作流指南
├── SOUL.template.md                           # 通用 Orca Bot 人设与守则模板
├── LICENSE                                    # MIT 开源协议
├── .gitignore                                 # 标准忽略配置
└── skills/
    └── web-gemini-paper-copilot/
        ├── SKILL.md                           # 核心三阶段协同 Agent Skill 定义
        └── prompts/
            ├── stage1-outline.md              # 阶段一：中/英文大纲与逻辑规划提示词模板
            └── stage3-polish.md               # 阶段三：中/英文逐段润色与强约束替换提示词模板
```

---

## 推荐搭配的本地 Companion Skills（需另行安装）

本仓库仅包含上述轻量核心模板与 `web-gemini-paper-copilot` 协同 Skill，**未内置**以下扩展技能。你可以按需在自己的本地环境中搭配安装使用：

- `writing-anti-ai`：去除中文/英文学术文本中的 AI 套话与机械句式，增强自然学术表达。
- `paper-self-review`：投稿前论文结构完整性、论证严谨性与过度声称（overclaiming）自检。
- `publication-chart-skill`：从实验数据自动生成符合期刊/顶会审美规范的科研图表与伴生表格。
- `citation-verification`：核查参考文献真实性与引用对应关系，防止虚假引用或张冠李戴。

---

## 使用守则与安全边界

- **人工登录与验证**：所有账号登录及人机验证均由用户在 Orca 内置浏览器中手动完成，Bot 不会也绝不应尝试自动化绕过。
- **数据不出本地敏感区**：不要把 `.env`、密钥或无关私有配置发送至网页端。
- **先校验再回写**：阶段三润色结果必须经过完整性、数字一致性、公式与引用键校验后再写入本地论文源码。

---

## 常见问题（Troubleshooting）

- **环境支持**：确保已在 Orca 中使用**内置浏览器**打开 `https://gemini.google.com`（若在外部 Chrome/Edge 登录，Bot 无法通过 Orca 内置浏览器会话接管）。
- **网页版提示重新登录或人机验证**：Bot 会在发现登录失效或验证弹窗时暂停，请直接在 Orca 内置浏览器对应标签页中手动完成登录/验证后继续。
- **润色结果被截断或混入多余说明**：将单次发送字数缩减至 1–2 段，并确认未删改 `skills/web-gemini-paper-copilot/prompts/stage3-polish.md` 中的强约束段落。

---

## License

本项目采用 [MIT License](./LICENSE) 开源。
