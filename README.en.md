# aijob-reliable-automation: Reliable Scheduled Task Design Skill

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Claude Code Skill](https://img.shields.io/badge/Claude%20Code-Skill-8A2BE2)](https://claude.com/claude-code)
[![GitHub stars](https://img.shields.io/github/stars/AIJobpublic/aijob-reliable-automation?style=social)](https://github.com/AIJobpublic/aijob-reliable-automation/stargazers)

> [繁體中文版 README](README.md)

**If your scheduled task quietly breaks one day, how long before you notice?** This isn't a tutorial on "how to set up a schedule" — tools like Claude Code and Codex already handle that natively, and the setup itself isn't the hard part. This is a free, open-source judgment framework for making sure that once a scheduled task ships, you'll actually find out when it breaks — instead of it failing silently until the damage is already done.

> Built by [AIJOB](https://aijob.com.tw), distilled from real incidents hit after shipping an automation system for our own consulting firm ([Jacky Chen](https://aijob.com.tw/consultant/jacky)).

## Why this isn't another cron tutorial

A scheduled task failure isn't like a normal logic bug: a logic bug usually produces an obviously wrong result, which gets noticed quickly. A task that fails to trigger produces *nothing* — no error message, no broken screen, just work that silently didn't happen. The most dangerous failure mode is usually the quietest one. This skill deals specifically with that problem, not with re-explaining "how to configure cron," which the tool docs already cover.

## Who this is for

- **Developers/consultants turning a one-off script into a scheduled task**: you want to know what to check before shipping, not just whether it can run once.
- **Teams running automation through AI agents**: a failed AI-driven scheduled task often costs more than a failed traditional script (missed notifications, cascading effects from duplicate runs).
- **Anyone who doesn't want to find out their system broke only after someone asks "why didn't I hear back?"**

## What this skill does

- 🔔 **Failures should be loud, not silent**: design active failure notifications, not just log lines nobody reads.
- 🔁 **Idempotency checks**: make sure processing the same record twice doesn't cause duplicate side effects (duplicate notification emails, duplicate charges, etc.).
- 🎯 **A framework for deciding whether to automate at all**: distinguishes "fully automate," "automate with a review gate," and "don't automate this."
- ✅ **A stability-verification period before full launch**: passing once isn't the same as running reliably — gives a concrete verification process.
- 🧯 **Operations and deployment principles after launch** (seven rules distilled from real incidents): detect "ran but didn't finish"; never let a status flag alone trigger a customer-facing message — require evidence; restart long-running daemons through the supervisor (cron/systemd), not an ad-hoc `nohup`; deploy from a fresh checkout of the deploy branch, never from a stale local copy; staging first, production only with explicit human approval; run `whoami` to verify the cloud account before deploying; every fix should look system-wide, not patch one case.

## Install

```bash
git clone https://github.com/AIJobpublic/aijob-reliable-automation.git
ln -s "$PWD/aijob-reliable-automation" ~/.claude/skills/aijob-reliable-automation
```

Once installed, prompts like "help me design a scheduled task" or "how do I make sure this automation stays reliable" will trigger it automatically.

## FAQ

**Will this teach me cron syntax or how to set up scheduling?**
No. The technical setup of scheduling itself is already documented better in whatever tool you're using (Claude Code, Codex, etc.). This skill is specifically about making sure a scheduled task stays reliable *after* it ships.

**Does every scheduled task need this level of care?**
No. Low-impact, reversible tasks where a failure doesn't hurt anyone don't need the full framework. This skill is for situations where a scheduled task failing would cause real damage.

## License

MIT License — free to use, modify, and distribute.

## Found this useful?

A ⭐ is the easiest way to show support. If you want a more complete automation system design — not just scheduling reliability, but how the whole workflow connects and integrates with your existing systems — that's literally what [AIJOB](https://aijob.com.tw) does — [free technical consultation](https://lin.ee/ZTgJbYG).
