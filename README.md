# 🛰️ EdGe: AI Command Center for Trading Research

A self-hosted, Bloomberg-terminal-style command center with a Claude agent and two-way voice built in. It brings live
futures data, news, an economic calendar, options and correlation views into one place, and the agent answers
questions, opens any screen and writes reports by text or voice. I built it for Edge Capital Research, the research
firm I co-founded, working mostly with Claude Code.

**[Portfolio →](https://dachisu.github.io/)**

![The Command Center: live NQ futures chart, key levels panel and the EdGe AI box](assets/edge-command-center.webp)

<sub>The Command Center on Dec 4, 2026, captured from the running app. Account figures, level grades and engine notes
are blurred.</sub>

---

## 🔍 What it does

- **Answers by text or voice.** EdGe AI is a Claude agent with 12+ typed tools. It queries live data, reads the
  codebase, opens any screen and writes reports. Press Ctrl+Space on any screen, speak, and it answers out loud.
- **Puts every view behind a function code**, like a Bloomberg terminal: type `GEX`, `CORR`, `ECO` or `TOP` (or say
  it) to open options and gamma, correlation, the economic calendar or top news. 20 screens in all, plus a Ctrl+K
  command palette that also searches every file in the workspace.
- **Tracks the trading account rules.** It pulls live trade data from an undocumented, token-authenticated REST API and
  tracks drawdown and daily loss against the account limits in real time.
- **Runs on its own.** A watchdog restarts the servers if they go dark, background jobs send alerts and an end-of-day
  report to our phones, and a nightly job backs everything up.

---

## ⚙️ How it works

```mermaid
flowchart LR
    you["You<br/>(text or voice)"] --> ui["React terminal UI<br/>20 screens · function codes"]
    ui --> api["FastAPI server<br/>token-gated"]
    api --> agent["Claude agent<br/>12+ typed tools"]
    api --> voice["Voice<br/>ElevenLabs, then fallbacks"]
    api --> gw["Read-only engine gateway<br/>allowlisted reads"]
    gw --> engine[("Futures data engine<br/>separate server")]
    api --> feeds["News, calendar and macro feeds<br/>cached"]
    api --> jobs["Background jobs<br/>watchdog · backups · alerts · reports"]
```

- The **React UI** is a dark, chart-first terminal. Every screen has a function code, and voice commands map to the
  same codes, so "open the calendar" never needs a model call.
- The **FastAPI server** owns all access: the UI can't reach the trading engine directly. Reads go through an
  allowlisted, cached gateway, so EdGe can show the engine's data but can never send it a write.
- The **Claude agent** runs in a tool loop with a cached system prompt that holds the platform's knowledge.
- **Voice** uses ElevenLabs first and falls back to other voices if it isn't available.

---

## 📊 Key numbers

| | |
|---|---|
| Agent tools | 12+ typed tools: live data, files, reports, screen control |
| Voice navigation | about 0.3 s, down from 12-18 s |
| Speech output | 3.1 s → 0.36 s after switching to a faster voice model |
| Local request delay | 2.05 s → 0.014 s, traced to Windows resolving `localhost` to IPv6 first |
| Screens | 20, each with a function code |
| Code review | 18 verified defects found and fixed by a multi-agent adversarial review |

---

## 🧪 How it's kept safe

- **Locked by default.** Every API route except a bare health check needs an access token, compared in constant time.
  The auto-generated API docs are turned off.
- **Read-only where it matters.** The file vault can't change or delete anything, and the engine gateway only reads.
- **Secrets stay out of git.** Keys live in an untracked config file; the repository ships a placeholder copy.
- **Review before it ships.** Each major build gets an adversarial code review by several agents. One pass found 18
  real defects, including race conditions and an auth information leak, and all 18 were fixed and checked.
- **It comes back on its own.** A watchdog checks the servers every 60 seconds and restarts them, and nightly backups
  keep 14 days of history.

---

## 🖥️ More screens

| | |
|---|---|
| ![EdGe AI: ask by text or voice](assets/edge-ai.webp) | ![World Markets: futures, rates, volatility and a market-hours globe](assets/edge-world-markets.webp) |
| **EdGe AI**: ask by text or voice, with voice settings | **World Markets**: futures, rates, FX, volatility and market hours |
| ![Correlation: NQ against ES, YM and gold](assets/edge-correlation.webp) | ![Options and Gamma: gamma walls and unusual options activity](assets/edge-options-gamma.webp) |
| **Correlation**: NQ against ES, YM and gold, with a plain-English read | **Options & Gamma**: gamma walls and unusual options activity |

![Top News: market headlines from four feeds](assets/edge-top-news.webp)

---

## 🛠 Tech stack

`Python` · `FastAPI` · `React` · `Vite` · `Claude API` · `ElevenLabs` · `Tailscale` · `Windows`

---

🔒 Source code is private (company IP of Edge Capital Research). Happy to walk through the code on a call.

[Portfolio](https://dachisu.github.io/) · [GitHub profile](https://github.com/DachiSu)
