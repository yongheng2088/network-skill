# network-skill — Turn Any Cheap VPS into a Stable AI Workstation

**Claude, Gemini, Grok, Antigravity — stable, fast, no dropped connections.**
One skill that turns any small VPS / free regional exit into a reliable network
for AI agents: automatic node selection, latency testing, chain proxy, and
region-locked exit verification.

## Why
AI coding agents die on bad networks: region blocks, dead nodes, IP jumps
mid-session, verification loops. This skill fixes the network layer first,
so Claude Code / Gemini / Antigravity just work.

## What it does
1. **Regional exit, verified** — find a free/cheap exit in the target country,
   verify the exit IP country before any sign-up or payment step
2. **Auto speed-test groups** — Clash / mihomo YAML with automatic fastest-node
   selection and dead-node cleanup
3. **Chain proxy** — stable paid node in front, regional residential exit as
   the final hop (dialer-proxy)
4. **Pinned entry per country** — one fixed entry per region, no mid-session
   country hopping that triggers account risk controls
5. **Self-healing pool** — periodic re-testing, dead nodes rotated out,
   fresh nodes rotated in

## Usage
Give this repo to your AI agent (Claude Code, Antigravity, Codex, Grok Bot):
> Follow SKILL.md to set up a stable regional exit for <country>.

## Safety
- Free public exits are for short jobs only: price checks, sign-ups, recon
- Never route passwords or payments through free public nodes
- No node data or subscription links are included in this repo
