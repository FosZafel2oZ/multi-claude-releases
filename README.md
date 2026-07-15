# Multi-Claude

A Windows desktop app for running **multiple Claude Code accounts side by side** — embedded terminals, one-click account switching, a session sidebar with your full history, and live plan-usage meters.

> **Unofficial.** Multi-Claude is a third-party wrapper around Anthropic's [Claude Code](https://claude.com/claude-code) CLI. It is not affiliated with or endorsed by Anthropic.

## Download

**[⬇ Get the latest installer](https://github.com/FosZafel2oZ/multi-claude-releases/releases/latest)** — download `Multi-Claude-Setup-<version>.exe` under **Assets** and run it.

Multi-Claude keeps itself up to date: it checks this repository on startup and installs new versions automatically.

## Requirements

- **Windows 10 / 11** (64-bit)
- **[Claude Code](https://claude.com/claude-code) installed** — Multi-Claude drives the real `claude` CLI; it doesn't bundle it. Install Claude Code and run `claude` once in a terminal to sign in before launching Multi-Claude.
- A Claude account (Pro/Max or Team) for each profile you want to add.

## First run

1. **SmartScreen:** the installer is unsigned, so Windows shows *"Windows protected your PC"* the first time. Click **More info → Run anyway**. Updates after that install silently.
2. Open **Settings → Accounts** and add your account(s) — each one signs in through its own contained browser window.
3. Pick a projects folder in **Settings → Projects root folder** and start a session.

Your sign-in tokens are stored **encrypted, locally, per account** — they never leave your machine.

## Highlights

- **Multi-account:** switch the whole app between accounts, or hot-swap a single tab's account mid-conversation from the footer.
- **Sessions sidebar:** resume, pin, archive, and rename past conversations across all your projects.
- **Terminal done right:** GPU-rendered xterm with modern ConPTY — the same terminal stack VS Code uses — plus optional full-conversation history when resuming.
- **Live footer controls:** model, reasoning effort, and permission mode stay in sync with the CLI's real state.
- **Usage at a glance:** 5-hour and weekly plan limits as a live donut, per account.
- **Auto-updates** from this repository.

## Getting help

Found a problem? [Open an issue](https://github.com/FosZafel2oZ/multi-claude-releases/issues) with what you did, what happened, and your Windows version.
