<div align="center">

# HorongHorong

**Horong** — *the little vessel that holds the flame in your menu bar.*

A horong is a small vessel that protects a quiet flame from going out. <br>
That flame represents hope, aspiration, $\color{#D97706}{\textbf{focus}}$, and personal goals. <br>
Like a horong gathers and shelters its light, this app helps hold scattered $\color{#D97706}{\textbf{focus}}$, collect $\color{#D97706}{\textbf{interests}}$ in one place, and create an $\color{#D97706}{\textbf{environment}}$ where small experiments can begin.

<img src="./Assets/intro/yagyong_jeong4.png" alt="HorongHorong" width="450"/>

<br />

[![Platform](https://img.shields.io/badge/platform-macOS%2014.0%2B-blue)](#requirements)
[![Swift](https://img.shields.io/badge/Swift-6.0-orange?logo=swift)](https://swift.org)
[![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue)](LICENSE)
[![Assets: All Rights Reserved](https://img.shields.io/badge/assets-All%20Rights%20Reserved-red)](Assets/LICENSE)
[![Release](https://img.shields.io/github/v/release/Jungjihyuk/horong-horong?style=flat)](https://github.com/Jungjihyuk/horong-horong/releases)
[![Stars](https://img.shields.io/github/stars/Jungjihyuk/horong-horong?style=flat&logo=github)](https://github.com/Jungjihyuk/horong-horong)

<sub><a href="README.md">한국어</a></sub> · <sub>English</sub>

</div>

> [!IMPORTANT]
> **HorongHorong is now Lantern.** Download `Lantern-<version>.dmg` from [Releases](https://github.com/Jungjihyuk/horong-horong/releases/latest).
> HorongHorong 0.3.3 and earlier can't update in place — install the DMG instead. Quit HorongHorong first; Lantern imports your records and settings on its first launch.

---

<div align="center">

> *With one small lamp — illuminate focus, gather interests, and light up small experiments.*

<br />

<a href="https://github.com/Jungjihyuk/horong-horong/releases/latest"><strong>📥 Download Latest Release</strong></a>
 · 
<a href="#b-build-from-source"><strong>Build from Source</strong></a>

<sub>Official releases are still being prepared. For now, you can try the app by building it from source.</sub>

</div>

<br>

**HorongHorong** is a multi-purpose productivity app that lives in the macOS menu bar. <br>
It brings together a `Pomodoro timer`, `record hub`, `achievement goals`, `app usage tracking`, `news curation`, and `AI Agent experiments` under one menu bar icon.

The app is currently developed with a Korean UI. Memos, usage records, statistics caches, and settings are stored locally with SwiftData. News and Agent features call CLI tools installed by the user.

### Why This Exists

- **To reconnect scattered $\color{#D97706}{\textbf{focus}}$** — Jumping between a timer, usage tracker, memo app, and news reader can keep breaking the shape of your work. HorongHorong keeps those tools in one lightweight menu bar surface, so you can return to focus without leaving your flow.
- **To gather $\color{#D97706}{\textbf{interests}}$ quickly** — Videos, articles, and trends become heavier as they pile up. HorongHorong collects sources, lets an LLM classify and summarize them, and keeps your interests gathered in one place.
- **To create an $\color{#D97706}{\textbf{environment}}$ for small experiments** — Seeing good information is easy; turning it into something you build is harder. HorongHorong connects AI Agent CLI tools from planning to execution, shortening the path from consumption to creation. Data is stored locally with SwiftData, and AI calls run through CLI tools installed by the user.

## At a Glance

<table>
<tr>
<td align="center" width="60%">
<img src="./Assets/overview/menubar.png" alt="HorongHorong popover from the menu bar" width="380" />
<br />
<sub>Click the menu bar icon to open timer, memo, statistics, news, Agent, and settings in one place.</sub>
</td>
<td align="center" width="40%">
<img src="./Assets/logos/horonghorong.png" alt="HorongHorong app icon" width="150" />
<br />
<sub>HorongHorong app icon</sub>
</td>
</tr>
</table>

## 📌 Features

<table>
<tr>
<td width="45%" valign="middle">

### 🕐 Pomodoro Timer
Manage focus and break cycles with presets: 50/5, 100/10, and custom. Choose a focus category so completed sessions are recorded in statistics, and configure how the remaining time appears in the menu bar. When a session ends, HorongHorong shows both a system notification and a floating toast.

</td>
<td width="55%" align="center">
<img src="./Assets/features/popover-timer.png" alt="Timer" width="280" />
</td>
</tr>

<tr>
<td width="45%" valign="middle">

### 📝 Record Hub
Capture a quick note or todo from any app with a global shortcut, then manage **Quick Note, Diary, Todo, Knowledge, Works, and References** from one window. Diary records sleep and multiple moods throughout the day, with calendar and emotion insights. Knowledge and Works browse and edit Markdown files in Obsidian vaults, Todo supports natural-language dates, schedules, and Reminders links, and References collects links and floating sticky notes.

</td>
<td width="55%" align="center">
<table>
<tr>
<td align="center" width="50%"><img src="./Assets/features/hub-memo-quick.png" alt="Quick notes" width="190" /><br /><sub>Quick Note</sub></td>
<td align="center" width="50%"><img src="./Assets/features/hub-memo-diary.png" alt="Diary and mood insights" width="190" /><br /><sub>Diary</sub></td>
</tr>
<tr>
<td align="center" width="50%"><img src="./Assets/features/hub-memo-todo.png" alt="Todos and schedules" width="190" /><br /><sub>Todo</sub></td>
<td align="center" width="50%"><img src="./Assets/features/hub-memo-knowledge.png" alt="Knowledge documents" width="190" /><br /><sub>Knowledge</sub></td>
</tr>
<tr>
<td align="center" width="50%"><img src="./Assets/features/hub-memo-works.png" alt="Work documents" width="190" /><br /><sub>Works</sub></td>
<td align="center" width="50%"><img src="./Assets/features/hub-memo-refs.png" alt="Reference archive" width="190" /><br /><sub>References</sub></td>
</tr>
</table>
</td>
</tr>

<tr>
<td width="45%" valign="middle">

### 📊 App Usage Statistics
Track the active app in the background and automatically aggregate time by category: Work / Development / Study / Research / Log / Communication / Entertainment / Other. Detail views analyze app usage and Pomodoro focus records by day, week, or month. Focus statistics show category totals, day-by-day immersion patterns, and reflection status, with a shortcut to write missing reflections. Daily records can be added, edited, or deleted manually, and vacation periods are shown separately.

</td>
<td width="55%" align="center">
<table>
<tr>
<td align="center" width="50%">
<img src="./Assets/features/popover-stats.png" alt="Summary statistics" width="190" />
<sub>Summary</sub>
<br />
</td>
<td align="center" width="50%">
<img src="./Assets/features/stats-detail-daily.png" alt="Daily statistics" width="190" />
<br />
<sub>Daily</sub>
</td>
</tr>
<tr>
<td align="center" width="50%">
<img src="./Assets/features/stats-detail-weekly-warm.png" alt="Weekly app usage statistics" width="190" />
<br />
<sub>Weekly</sub>
</td>
<td align="center" width="50%">
<img src="./Assets/features/stats-detail-focus-weekly.png" alt="Weekly focus statistics" width="190" />
<br />
<sub>Focus</sub>
</td>
</tr>
</table>
</td>
</tr>

<tr>
<td width="45%" valign="middle">

### 📰 News Curation
Collect data from YouTube channels/playlists, Google News, yozmIT, and other sources, then let an LLM classify, filter, rank, and summarize it. Codex, Claude, Antigravity, Opencode, Hermes, and Ollama are supported, with pipeline progress and estimated usage shown while running. Read generated Markdown reports in a searchable archive or open them in Finder and external editors. A monthly timeline synthesizes topics across reports, highlights how interests evolved, and suggests what to explore next.

</td>
<td width="55%" align="center">
<table>
<tr>
<td align="center" width="40%"><img src="./Assets/features/popover-news.png" alt="Run news curation" width="160" /><br /><sub>News run</sub></td>
<td align="center" width="60%"><img src="./Assets/features/news-report-archive.png" alt="News report archive" width="240" /><br /><sub>Report archive</sub></td>
</tr>
<tr>
<td align="center" colspan="2"><img src="./Assets/features/news-timeline.png" alt="Monthly news timeline" width="400" /><br /><sub>Monthly timeline</sub></td>
</tr>
</table>
</td>
</tr>

<tr>
<td width="45%" valign="middle">

### ⚡ AI Agent Experiments
Call Codex / Claude / Antigravity / Opencode / Hermes CLI to generate an N-day experiment plan, then run only today's section from the most recent plan. The Agent tab shows three quick-select agents chosen in settings, while the default agent can be selected from all five providers. The experiment root is split automatically into `ideas` and `outputs`.

</td>
<td width="55%" align="center">
<img src="./Assets/features/popover-agent.png" alt="Agent" width="280" />
</td>
</tr>

<tr>
<td width="45%" valign="middle">

### ⚙️ Settings Window / Category Mapping
Manage General, Appearance, Timer, Hotkey, Category Mapping, Statistics, News, AI Agent, Achievement, Companion, Memo, Data, and About pages in a separate Settings window. It includes settings search, per-page reset to defaults, light/dark appearance modes, the warm lantern theme, app-to-category rules, idle thresholds, category pairs that are ignored for context-switch counts, news sources and interest keywords, and data paths.

Goal suggestions can run on **Apple's on-device model, MLX, or Ollama**. MLX and Ollama models are downloaded and deleted right from Settings, with progress and remaining time shown while downloading. Models too large for the machine's memory are marked so you can skip them.

</td>
<td width="55%" align="center">
<img src="./Assets/features/settings-achievement.png" alt="Achievement suggestion models" width="420" />
<br />
<sub>Recommendation model management</sub>
</td>
</tr>

<tr>
<td width="45%" valign="middle">

### 🎯 Achievement Goals
Group scattered memos and todos into weekly goals, then connect those to monthly goals, personas, and a vision. Apple's on-device model, MLX, or Ollama can suggest goals from current records; suggestions can be refined before applying, and manual entry is always available. Arrange linked todos by weekday on the achievement timeline, then review long-term direction and completed goals in Journey and Records. Points earned by completing goals can be redeemed for rewards you define yourself.

</td>
<td width="55%" align="center">
<table>
<tr>
<td align="center" width="50%">
<img src="./Assets/features/achievement-detail-goal-ai-warm-lantern.png" alt="AI goal suggestions" width="190" />
<br />
<sub>AI suggestions</sub>
</td>
<td align="center" width="50%">
<img src="./Assets/features/achievement-detail-reward-warm-lantern.png" alt="Point rewards" width="190" />
<br />
<sub>Point rewards</sub>
</td>
</tr>
<tr>
<td align="center" width="50%">
<img src="./Assets/features/achievement-detail-journey.png" alt="Journey" width="190" />
<br />
<sub>Journey</sub>
</td>
<td align="center" width="50%">
<img src="./Assets/features/achievement-detail-records.png" alt="Records" width="190" />
<br />
<sub>Records</sub>
</td>
</tr>
</table>
</td>
</tr>

<tr>
<td width="45%" valign="middle">

### 🪔 Lumirong (AI Companion)
Talk to the companion wandering across your screen to decide what to work on next. The chat model can be **Apple's on-device model, MLX, or Ollama**, and MLX/Ollama models are downloaded and deleted right from Settings. Conversations and inference stay on this machine and never leave it. Once past a set time, the companion briefs today's schedule the first time it appears, and any reply you like can be saved straight to a memo. You can confine it to a rectangular roaming area, or hide it automatically during Pomodoro focus.

</td>
<td width="55%" align="center">
<table><tr>
<td align="center" width="50%"><img src="./Assets/features/companion-chat.png" alt="Chatting with Lumirong" width="180" /><br /><sub>On-device chat</sub></td>
<td align="center" width="50%"><img src="./Assets/features/companion-schedule.png" alt="Lumirong schedule briefing" width="180" /><br /><sub>Today's schedule</sub></td>
</tr></table>
</td>
</tr>
</table>

---

## 🚀 Installation

There are two ways to use HorongHorong — choose **A. Download and Run** if you want the quickest path, or **B. Build from Source** if you want to build the app yourself or contribute.

### A. Download and Run

Official releases are still being prepared. Once a release is available, you will be able to download a `.dmg` or `.zip` file from the link below.

[**📥 Download Latest Release →**](https://github.com/Jungjihyuk/horong-horong/releases/latest)

> ⚠️ **First launch notice** — HorongHorong is not yet signed with an Apple Developer certificate or notarized. On first launch, macOS may show an "unidentified developer" or "damaged app" warning. In that case:
> 1. Go to **System Settings → Privacy & Security** and click "Open Anyway".
> 2. Or run this once in Terminal:
>    ```bash
>    xattr -dr com.apple.quarantine /Applications/호롱호롱.app
>    ```

### B. Build from Source

Use this path when you want to build the app directly or contribute to the codebase.

#### Requirements
- macOS 14.0 or later
- Xcode 16.0 or later
- Swift 6.0
- UI language: Korean
- Data storage: SwiftData (local)
- [`xcodegen`](https://github.com/yonaskolb/XcodeGen) — `brew install xcodegen`
- Metal toolchain — `xcodebuild -downloadComponent MetalToolchain` *(the companion's MLX chat compiles Metal kernels)*
- [`uv`](https://github.com/astral-sh/uv) — *(required for the news feature)* `brew install uv`
- Python 3 — *(required for the news feature)*
- At least one LLM CLI
  - News: `codex`, `claude`, Antigravity (`agy`), `opencode`
  - Agent experiments: `codex`, `claude`, Antigravity (`agy`), `opencode`, `hermes`

<sub><font color="#6B7280">Note: Support for the Gemini provider has been removed as of v0.2.6.</font></sub>

#### Build Steps

```bash
git clone https://github.com/Jungjihyuk/horong-horong.git
cd horong-horong
make build
open ~/Library/Developer/Xcode/DerivedData/HorongHorong-*/Build/Products/Debug/호롱호롱.app
```

#### News Pipeline Environment (Optional)

```bash
cd Agents/news_report
uv sync
```

#### Tests

```bash
make app-test
```

---

## 🪔 Usage

Detailed behavior and options for each feature are documented separately.

| Document | Description |
|------|------|
| [`USER_GUIDE.md`](USER_GUIDE.md) | Basic guide for each menu bar tab |

### Data Locations

- Timer sessions, memos, app usage records, statistics caches, and category rules: local SwiftData store
- News reports, logs, and metadata: `data/reports`, `data/logs`, and `data/meta` under the news report path
- Agent experiment plans and outputs: `outputs` under the Agent experiment root
- Agent idea files: `ideas` under the Agent experiment root

---

## 🤝 Contributing

Contributions are welcome.

1. **Open an issue first** — bugs, features, documentation, and questions are all welcome.
2. Once the discussion is clear, fork the repository, create a branch (`feature/#issue-number-short-description`), and open a PR against `dev`.
3. Follow the recommended PR body format in [`CONTRIBUTING.md`](CONTRIBUTING.md).
4. You can use the repository's `.claude` skills to generate commits, issues, and PRs that follow the project conventions.

> For the full contribution guide — including project direction, the fast-merge PR checklist, development setup, and commit/PR conventions — see [`CONTRIBUTING.en.md`](CONTRIBUTING.en.md) ([한국어](CONTRIBUTING.md)).

### Code of Conduct

Please review the Code of Conduct before participating in the project.

- [English Code of Conduct](CODE_OF_CONDUCT.en.md)
- [한국어 행동 강령](CODE_OF_CONDUCT.md)

---

## 📄 License

HorongHorong applies separate licenses to **source code** and **image/character assets**.

| Area | License | Summary |
|------|----------|------|
| Source code | [Apache License 2.0](LICENSE) | Free to use, modify, and redistribute, including patent grant |
| Image/character assets (`Assets/`) | [© All Rights Reserved](Assets/LICENSE) | May only be used to identify or refer to the HorongHorong project |
| "HorongHorong" name and logo | Unregistered trademark of Jihyeok Jung | See the [trademark policy](Assets/LICENSE) |

### Quick Summary

- ✅ **Source code** — Free to use, modify, redistribute, and use commercially under Apache 2.0. You must preserve license, copyright, and NOTICE information.
- ✅ **Assets** — You may use them to introduce, review, report on, or cite HorongHorong, and you may share screenshots from your own environment.
- ❌ **Assets** — Do not impersonate the project character/mascot, reuse it as an identifier for unrelated products, modify it and present it as your own work, or make commercial goods with it.
- 📩 For other uses, contact [wlgur278@gmail.com](mailto:wlgur278@gmail.com).

### Third-Party Components

This project depends on [HotKey](https://github.com/soffes/HotKey) (MIT License, © Sam Soffes). See [`NOTICE`](NOTICE) for details.

---

## ✨ Contributors

<div align="center">
<a href="https://github.com/Jungjihyuk">
<img src="https://avatars.githubusercontent.com/u/33630505?v=4" width="100px;" alt=""/><br />
<sub><b>Jihyeok Jung</b></sub></a><br />
<a href="https://github.com" title="Code">🛠️</a>


🪔 *Made with a small flame.*

</div>
