---
title: "no-ai-tells — agent skill that removes AI writing tells (Korean and English)"
summary: "Agent skill for Claude Code, Codex, Cursor, Gemini CLI and other agents that finds and fixes the patterns that make Korean and English writing, slides and posters read as AI-written: negative contrast, dashes, Korean translationese, overused words, oversized numbers. Ships a string-match check script that also runs on its own."
date: 2026-12-09
status: active
verified_at: 2026-12-09
verified_how: "Summary checked against the repository README on 2026-12-09. Installed with `npx skills add -g` and used on the author's Fedora 45 workstations."
repo: "https://github.com/seolcu/no-ai-tells"
license: "MIT"
applies_to:
  agents: "any agent `npx skills` supports (Claude Code, Codex, Cursor, Gemini CLI, Copilot, ...); claude.ai via a zipped skill upload"
  needs: "Node.js 22.20+ for `npx skills`; Python 3 for the check script"
  languages: "Korean, English"
keywords:
  - "AI 티 없애기"
  - "AI 글투 제거"
  - "remove AI writing tells"
  - "signs of AI writing"
  - "claude code skill writing style"
  - "번역투 고치기"
---

## What it solves

Drafts written with an AI agent carry recognisable habits: "not X but Y" contrasts ("A가 아니라 B"), em dashes, Korean translationese, words like "delve" and "robust", and inflated numbers. The skill gives the agent a concrete list of these patterns and how to rewrite each, for prose, slides and posters, in Korean and English. The full list is in the repository's `skills/no-ai-tells/SKILL.md`.

## Install

```bash
npx skills add seolcu/no-ai-tells -g
```

`-g` installs it for the user into the agents you pick; without it, into the current project only. Run it again after installing a new agent. Update with `npx skills update -g`, remove with `npx skills remove -g no-ai-tells`.

## Use

Ask the agent to "remove AI tells" (or "AI 티 없애줘"), or run `/no-ai-tells` in Claude Code. The check script works without an agent:

```bash
python3 skills/no-ai-tells/scripts/check.py draft.md poster.html
```

It only catches what a string match can (dashes, translationese); the rest needs the agent or a human reader.

Sources: Wikipedia's "Signs of AI writing" (WikiProject AI Cleanup), examples of Korean AI writing, and corrections the author received.
