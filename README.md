# Meta Ads skills for Claude and other AI agents

Free, open-source Meta Ads skills. Each skill is one `SKILL.md` file that does one job and says what it needs, what it will not do and how to know it worked. MIT licence.

Verified against the platform's own documentation on **2026-12-08**. Facts that can change are listed with their source and date inside each skill (section "Reference facts").

## Skills

| Skill | What it does |
|---|---|
| [meta-ads-budget-pacing](skills/meta-ads-budget-pacing/SKILL.md) | Checks whether Meta Ads spend is on track, finds ad sets that cannot spend or cannot learn, and recommends safe budget changes. |

More skills and the Workflows that run them in order are added to this repository as they are published.

## How to use a skill

- **Claude Code:** copy the skill's folder (for example `skills/meta-ads-budget-pacing`) into `~/.claude/skills/` (all projects) or `.claude/skills/` (one project).
- **Any other agent (ChatGPT, Gemini and so on):** open the skill's `SKILL.md`, paste it into the chat or the agent's instructions and say what you want done. The skill first asks which tools and limits you have.

A skill never changes an account by itself: anything that spends money or changes an account waits for your approval.

## Read it on the web

The same text is on the web at https://www.iimagine.ai/skills-for-meta-ads?utm_source=github&utm_medium=readme&utm_campaign=meta-ads-skills.

## Built from

Each skill lists the open-source skills it was built from and what was added. See [CREDITS.md](CREDITS.md).

## Adapt it to your business (optional)

[AI CEO](https://www.iimagine.ai/?utm_source=github&utm_medium=readme&utm_campaign=meta-ads-skills) by IIMAGINE can run these skills with your own data and adapt them to your tools and goals. Free plan available. The skills here are complete without it.

## Licence and contributing

MIT. See [LICENSE](LICENSE). Corrections are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md).
