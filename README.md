# Skills for Meta Ads: free AI agent skills for Claude, ChatGPT, Gemini and AI CEO

Step-by-step skills that make Claude, ChatGPT, Gemini or AI CEO check your Meta Ads spend, diagnose falling results and scale winners safely.

A skill for Meta Ads is a SKILL.md file that tells an AI agent how to do one Meta Ads job, with the same checked steps every time.

> **AI CEO can run your entire business. You just provide guidance. Start free.** [Try AI CEO with these skills](https://www.iimagine.ai/skills-for-meta-ads?utm_source=github&utm_medium=readme&utm_campaign=meta-ads-skills#get-best).

**Jump to:** [Why use them](#why-use-skills-for-meta-ads) · [Compared with random skills](#meta-ads-skills-compared-with-random-skills) · [Claude, ChatGPT or AI CEO](#use-meta-ads-skills-in-claude-chatgpt-or-ai-ceo) · [What you need](#what-you-need-to-run-meta-ads-skills) · [The skills](#the-skills) · [Example](#example) · [Install](#how-to-install-a-skill) · [FAQ](#skills-for-meta-ads-questions)

## Why use skills for Meta Ads

- **Catch wasted spend sooner.** Find overspend and stuck ad sets in minutes, before a bad week becomes a bad month.
- **Fix the cause, not the symptom.** When results fall, get the likely causes ranked from your own numbers instead of guessing.
- **Scale without breaking a winner.** Raise spend in small, reversible steps and know the signs that mean go back.
- **One routine every week.** Run the same review in the same order, so nothing is skipped when you are busy.
- **Keep the agent you have.** Works in Claude, ChatGPT and Gemini. Nothing new to install or pay for.

## Meta Ads skills compared with random skills

Search GitHub for Meta Ads skills and most results are a prompt in a file. Here is what is different.

| | Many Meta Ads skills | These skills |
|---|---|---|
| **Meta's rules** | Taken from the model's memory, often out of date | Each rule links to Meta's page and shows the date it was checked |
| **Before it starts** | Works on whatever you paste | Asks your tools, goal, model and limits first |
| **Where the text comes from** | Copied or lightly reworded prompts | Written fresh from credited open-source skills and checked for copied text |
| **Safety** | Unchecked; may carry hidden instructions | Security scanned; asks before any change to your account |
| **Finish line** | Ends when the answer looks good | States what good looks like and checks it against your last 90 days |
| **How it fits together** | Stands alone | Names the skill before and after it; workflows run them in order |
| **Proof it behaves** | None | Three test scenarios you can run on any model |

## Use Meta Ads skills in Claude, ChatGPT or AI CEO

Every skill is complete on its own. AI CEO is built to take over the parts that are tedious by hand: remembering your business and running the routine.

**In Claude, ChatGPT or Gemini**

- Paste the skill, then your ad set report from Ads Manager.
- Answer four short questions: tools, goal, model and limits.
- Get a report with the arithmetic shown and a recommendation to approve.
- Make the change yourself, and remember to check it next week.

**In AI CEO**

- Your goals, budget ceilings and "ask me first" rules are saved once and applied every time.
- It runs the whole workflow in order (diagnose, pace, scale), not one step at a time.
- It compares this week with last week and your last 90 days without being asked.
- Recommendations arrive in one feed with the reasoning and the source of each number.
- It records what you approved, sets the check date and tells you whether to go back a step.

Let AI CEO run your Meta Ads routine, and the rest of your business. You just provide guidance. Start free. [Try AI CEO with these skills](https://www.iimagine.ai/skills-for-meta-ads?utm_source=github&utm_medium=readme&utm_campaign=meta-ads-skills#get-best).

## What you need to run Meta Ads skills

**Required**

- An AI agent that reads pasted or uploaded text: Claude (including Claude Code), ChatGPT, Gemini or AI CEO.
- Your Meta Ads data: an ad set report exported from Ads Manager, or the table pasted in.

**Common tools they work with**

- Meta Ads Manager, where the report comes from
- Meta Business Suite
- A spreadsheet such as Google Sheets or Excel
- Your store or CRM report (for example Shopify, WooCommerce or HubSpot) to check Meta's numbers against real sales

No paid tool is required. If a skill needs more, it says so and tells you what you lose without it.

## The skills

| Skill | What it does |
|---|---|
| [Meta Ads budget pacing skill](skills/meta-ads-budget-pacing/SKILL.md) | Checks whether Meta Ads spend is on track, finds ad sets that cannot spend or cannot learn, and recommends safe budget changes. |
| [Meta Ads performance diagnosis skill](skills/meta-ads-performance-diagnosis/SKILL.md) | Finds why Meta Ads results got worse (cost per result up, results down, or spend off) and ranks the likely causes with evidence from your numbers. |
| [Meta Ads scaling plan skill](skills/meta-ads-scaling-plan/SKILL.md) | Plans how to raise spend on a winning Meta campaign in safe steps, with the checks to pass first and the signs to go back a step. |

### Workflows

A workflow runs several skills in the right order and stops for your approval where it should.

| Workflow | What it does |
|---|---|
| [Weekly Meta Ads review workflow](workflows/weekly-meta-ads-review/SKILL.md) | The weekly routine for a Meta Ads account: pull the numbers, check for problems, write the review and approve the changes. |

### How the skills connect

- **Weekly Meta Ads review** runs, in order: meta-ads-weekly-review, [Meta Ads performance diagnosis skill](skills/meta-ads-performance-diagnosis/SKILL.md), meta-ads-creative-fatigue, [Meta Ads budget pacing skill](skills/meta-ads-budget-pacing/SKILL.md).
- **Meta Ads budget pacing**: use [Meta Ads performance diagnosis skill](skills/meta-ads-performance-diagnosis/SKILL.md) before it; use [Meta Ads scaling plan skill](skills/meta-ads-scaling-plan/SKILL.md) after it.
- **Meta Ads scaling plan**: use meta-ads-bidding-and-cost-controls, meta-ads-creative-testing before it; use [Meta Ads budget pacing skill](skills/meta-ads-budget-pacing/SKILL.md), meta-ads-creative-fatigue after it.

More Meta Ads skills and workflows are being added to this repository: meta-ads-bidding-and-cost-controls, meta-ads-creative-testing, meta-ads-creative-fatigue, meta-ads-weekly-review.

## Example

**Example: a weekly Meta Ads spend check with AI CEO** (illustrative. the numbers are made up to show the flow.)

1. **You set the target once.** Tell AI CEO: "Keep cost per purchase under 25 and never spend more than 6,000 a month on Meta Ads." It saves this as an Objective and a limit.
2. **Every Monday it starts the weekly review.** AI CEO runs the Meta Ads weekly review workflow on the ad set report you give it, or on a connected account where you have connected one.
3. **It runs the budget pacing skill.** Spend is 18% above plan. Two ad sets are held back by budget. One cannot leave the learning phase because its daily budget is below the minimum for about 50 results a week.
4. **It checks your limits first.** It raises one budget by one step, leaves another alone, shows the arithmetic and warns which change restarts learning, all under your 6,000 ceiling.
5. **You approve in one place.** The recommendation waits in your feed and your ad account is untouched. You approve, then you or a connection you approved makes the change.
6. **It follows up.** Next Monday it compares cost per result with the previous 90 days and tells you whether to keep the change or go back one step.

This is the same skill you can paste into Claude. AI CEO removes the retyping and the forgetting: your target, limits, history and follow-up are already there, and every answer shows what it is based on. Prefer another agent? Paste the skill into Claude, ChatGPT or Gemini and answer its four questions. You get the same report.

## How to start with AI CEO

1. **Create your account.** It takes about 2 minutes and needs no card.
2. **Tell AI CEO your Meta Ads goal and limits.** Once. It remembers them.
3. **Ask it to run the weekly Meta Ads review.** Approve what it recommends.

**AI CEO can run these Meta Ads skills, and the rest of your business. You just provide guidance. Start free.** [Try AI CEO with these skills](https://www.iimagine.ai/skills-for-meta-ads?utm_source=github&utm_medium=readme&utm_campaign=meta-ads-skills#get-best). The Meta Ads pack it runs: budget pacing, performance diagnosis, scaling plan, weekly meta ads review.

## How to install a skill

- **Claude Code:** copy the skill's folder (for example `skills/meta-ads-budget-pacing`) into `~/.claude/skills/` for every project, or `.claude/skills/` for one project.
- **Claude, ChatGPT, Gemini and other agents:** paste the skill's `SKILL.md` into the chat and say what you want done.
- **Read them on the web:** [Meta Ads skills on iimagine.ai](https://www.iimagine.ai/skills-for-meta-ads?utm_source=github&utm_medium=readme&utm_campaign=meta-ads-skills).

## Skills for Meta Ads: questions

**What are skills for Meta Ads?**
A skill for Meta Ads is a SKILL.md file that teaches an AI agent one Meta Ads job, such as checking budget pacing or diagnosing a fall in results. It lists what it needs from you, the steps, the output and how to check that it worked.

**Do Meta Ads skills work with ChatGPT, Gemini and Claude?**
Yes. They are plain text. In Claude Code, copy the skill folder into your skills folder. In ChatGPT, Gemini or any other agent, paste the SKILL.md into the chat and say what you want done.

**Can I use them as ChatGPT prompts for Meta Ads?**
Yes, but a skill is more than a prompt. It asks about your tools and limits first, shows its arithmetic, and ends with a check against your own results.

**Do I need AI CEO?**
No. AI CEO is the optional way to run the skills as workflows with your goals, limits and history loaded, with approvals and follow-ups in one place.

**Will a skill change my Meta ad account?**
No. A skill reads data and drafts recommendations. Anything that spends money or changes the account waits for your approval.

**How current are the facts?**
Each fact shows its source and the date it was checked. Meta changes its rules, so open the source before relying on a fact for a large decision.

## Built from, licence and contributing

Each skill lists the open-source skills it was built from: see the [credits](CREDITS.md). Licence: MIT, see the [licence file](LICENSE). Found an out-of-date fact or a wrong step? See [how to contribute](CONTRIBUTING.md).

*Skills for Meta Ads by [IIMAGINE](https://www.iimagine.ai/?utm_source=github&utm_medium=readme&utm_campaign=meta-ads-skills), the makers of AI CEO.*
