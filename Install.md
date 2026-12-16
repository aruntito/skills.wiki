# Install

99 Agent Skills, locked. One command for all 99, or pick a category. The skill content is the same for every AI; installation is per AI.

Browse and search all 99 at [aruntito.com/skills](https://aruntito.com/skills/). Repo: [github.com/aruntito/skills](https://github.com/aruntito/skills). See also [Home](Home), [Categories](Categories) and [FAQ](FAQ).

## All 99 (one stop)

```bash
npx skills add aruntito/skills --all
```

## Install by category

Foundation (start here):

```bash
npx skills add aruntito/skills -s brief-first think-first verify-first human-voice stay-safe
```

Build (frontend to ops):

```bash
npx skills add aruntito/skills -s ui-states api-contracts auth-basics readable-code test-matters fast-default a11y-default clean-commits debug-evidence fix-system design-system db-design observability mobile-basics devops-basics ci-helps safe-migrations queues-jobs realtime search-works payments architecture refactor-safe legacy-code
```

Security:

```bash
npx skills add aruntito/skills -s threat-model secrets-safe validate-input deps-audit incident-ready privacy-first secure-review rate-limits
```

Business & growth:

```bash
npx skills add aruntito/skills -s price-value sell-clean support-calm cashflow-first metrics-matter honest-charts distribute-first content-fresh seo-basics landing-pages email-honest user-interviews analytics ab-tests onboarding retention store-converts community brand-identity sales-calls
```

Planning & team:

```bash
npx skills add aruntito/skills -s plan-backwards honest-roadmap honest-estimates risk-list decision-log goals-work status-updates scope-guard focus-one ship-small handover-clean backup-first ship-verified account-truth reply-batch hiring remote-work meetings-end feedback-lands negotiate-fair plain-contracts team-rituals
```

Writing & publishing:

```bash
npx skills add aruntito/skills -s edit-hard publish-check docs-clear
```

AI & career:

```bash
npx skills add aruntito/skills -s eval-ai agent-guards prompt-patterns rag-basics learn-building portfolio-proof interview-prep deep-work memory-system deep-research clean-data clean-sheets automate naming oss-maintain money-basics store-ready
```

## Any AI, per-AI route

Works with Muse, Dots, Grok Bot, Grok Build, Claude Code, Claude apps, ChatGPT, Codex, Cursor, GitHub Copilot, Gemini CLI and any AI that reads Agent Skills (SKILL.md). Each AI has its own skills folder and install route; the per-AI routes and a paste-in fallback for any AI without skills support are in [PORTABILITY.md](https://github.com/aruntito/skills/blob/main/PORTABILITY.md).

No terminal? Use the copy-paste prompt for any AI at [aruntito.com/skills](https://aruntito.com/skills/) and paste it into your AI.

## Just one skill

Every skill also has its own dedicated repo if you want just one, for example `aruntito/brief-first`. This repo is the source of truth; dedicated repos are mirrors. Find each skill at [aruntito.com/skills](https://aruntito.com/skills/).

MIT licensed. Locked at 99: no skill 100.
