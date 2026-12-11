# Skills for Meta Ads: free AI agent skills for Claude, ChatGPT, Gemini and AI CEO

Free Meta Ads skills for Claude, ChatGPT, Gemini and AI CEO. Each skill does one job, uses Meta's current rules with dates and sources, and never changes your account without your approval.

> **AI CEO can run your entire business. You just provide guidance. Start free.** [Start free with AI CEO](https://www.iimagine.ai/signup?utm_source=github&utm_medium=readme&utm_campaign=meta-ads-skills).

Skills for Meta Ads are instruction files (a SKILL.md) that teach an AI agent to do one Meta Ads job properly: check that spend is on track, find out why results fell, plan a safe scale-up. Give one to Claude, ChatGPT or Gemini and the agent follows the same careful steps every time, instead of improvising from memory.

This pack is free and open source (MIT). Use the skills on their own in any AI agent, or let AI CEO run them for you as a Workflow, with your goals, limits and history already loaded.

**Jump to:** [Why use them](#why-use-these-meta-ads-skills) · [How they differ](#how-these-skills-for-meta-ads-differ-from-random-skills) · [Better with AI CEO](#good-results-in-any-agent-better-results-with-ai-ceo) · [What you need](#what-you-need) · [The skills](#the-skills) · [Example](#example) · [Install](#how-to-install-and-use-a-skill) · [FAQ](#faq-skills-for-meta-ads)

## Why use these Meta Ads skills

- **Numbers you can check.** The agent shows its arithmetic, names the cause behind every action and stops at the limits you set. You review the work instead of trusting it.
- **Meta's real rules, with dates.** Learning phase, pacing limits and policy facts are written into the skill with the source page and the date they were checked, so the agent does not rely on out-of-date memory.
- **One job, done completely.** Each skill covers one Meta Ads job from the first question to a finished output and a success check, so you can use it alone or combine it with others.
- **Safe by default.** A skill reads data and drafts a recommendation. Anything that spends money or changes your ad account waits for your approval.
- **Free to keep and change.** MIT licence. Copy a skill, adapt it to your business and keep it. No sign-up is needed to read, copy or download any skill.

## How these skills for Meta Ads differ from random skills

Search GitHub for Meta Ads skills and you will find many. Most are a prompt in a file. These are built differently:

- **Dated facts with sources, not model memory.** Every platform rule inside a skill carries its source page and the date it was verified. Random skills leave the agent to guess what Meta's rules are today.
- **It asks before it works.** Each skill first asks which tools you use, what you want to achieve, which model you run and what limits you set, then fits the work to your answers.
- **Built from the best, credited, and not copied.** Each skill is built from the best open-source Meta Ads skills, credited by name, then extended. The text is written fresh and checked against its sources for copied passages.
- **Security scanned.** Every skill passes a security scan for hidden instructions and for actions that would change an account without approval.
- **A finish line.** Each skill states what a good result looks like and how to check it against your own last 90 days, so you know whether it worked.
- **Part of a system.** Each skill names the skill that comes before and after it, and Workflows run them in order and stop for your approval where they should.
- **Test scenarios included.** Every skill ships with three test scenarios you can run on any model to see whether it behaves.

## Good results in any agent, better results with AI CEO

The skills work in any agent. AI CEO is built to add the part that is hard to do by hand: it remembers your business and runs the whole routine for you.

**In Claude, ChatGPT or Gemini**

- Paste the skill, then your ad set report from Ads Manager.
- Answer four short questions: your tools, your goal, your model and your limits.
- Get a finished report with the arithmetic shown and a recommendation for your approval.
- You make the change yourself and remember to check the result next week.

**In AI CEO**

- Your goals, budget ceilings and "ask me first" rules are saved once and applied every time.
- It runs the whole Workflow in order (diagnose, pace, scale), not one step at a time.
- It compares this week with last week and with your last 90 days without being asked.
- Recommendations land in one approval feed, with the reasoning and where each number came from.
- It records what you approved, sets the check date and tells you whether to go back a step.
- It is designed to flag problems even when you have not asked.

**AI CEO can run these Meta Ads skills for you, and your entire business. You just provide guidance. Start free.** That includes the Meta Ads pack: budget pacing, performance diagnosis, scaling plan, weekly meta ads review. [Start free with AI CEO](https://www.iimagine.ai/signup?utm_source=github&utm_medium=readme&utm_campaign=meta-ads-skills), or skip it: every skill here is complete on its own.

## What you need

**Required**

- An AI agent that can read text you paste or upload: Claude (including Claude Code), ChatGPT, Gemini, or AI CEO.
- Your Meta Ads data: an ad set report exported from Ads Manager, or the table pasted in.

**Common tools these skills work with**

- Meta Ads Manager (the source of the report)
- Meta Business Suite
- A spreadsheet such as Google Sheets or Excel, for the arithmetic
- Your store or CRM report (for example Shopify, WooCommerce or HubSpot) to check Meta's numbers against real sales

No paid tool is required. A skill that needs more says so and tells you what you lose without it.

## The skills

| Skill | What it does |
|---|---|
| [Meta Ads budget pacing skill](skills/meta-ads-budget-pacing/SKILL.md) | Checks whether Meta Ads spend is on track, finds ad sets that cannot spend or cannot learn, and recommends safe budget changes. |
| [Meta Ads performance diagnosis skill](skills/meta-ads-performance-diagnosis/SKILL.md) | Finds why Meta Ads results got worse (cost per result up, results down, or spend off) and ranks the likely causes with evidence from your numbers. |
| [Meta Ads scaling plan skill](skills/meta-ads-scaling-plan/SKILL.md) | Plans how to raise spend on a winning Meta campaign in safe steps, with the checks to pass first and the signs to go back a step. |

### Workflows

A Workflow runs several skills in the right order and stops for your approval where it should.

| Workflow | What it does |
|---|---|
| [Weekly Meta Ads review workflow](workflows/weekly-meta-ads-review/SKILL.md) | The weekly routine for a Meta Ads account: pull the numbers, check for problems, write the review and approve the changes. |

### How the skills connect

- **Weekly Meta Ads review** runs, in order: meta-ads-weekly-review, [Meta Ads performance diagnosis skill](skills/meta-ads-performance-diagnosis/SKILL.md), meta-ads-creative-fatigue, [Meta Ads budget pacing skill](skills/meta-ads-budget-pacing/SKILL.md).
- **Meta Ads budget pacing**: use [Meta Ads performance diagnosis skill](skills/meta-ads-performance-diagnosis/SKILL.md) before it; use [Meta Ads scaling plan skill](skills/meta-ads-scaling-plan/SKILL.md) after it.
- **Meta Ads scaling plan**: use meta-ads-bidding-and-cost-controls, meta-ads-creative-testing before it; use [Meta Ads budget pacing skill](skills/meta-ads-budget-pacing/SKILL.md), meta-ads-creative-fatigue after it.

More Meta Ads skills and Workflows are being added to this repository: meta-ads-bidding-and-cost-controls, meta-ads-creative-testing, meta-ads-creative-fatigue, meta-ads-weekly-review.

## Example

**Example: a weekly Meta Ads spend check with AI CEO** (illustrative. the numbers are made up to show the flow.)

1. **You set the target once.** You tell AI CEO: "Keep cost per purchase under 25 and never spend more than 6,000 a month on Meta Ads." It saves this as an Objective and a limit.
2. **Every Monday it starts the weekly review.** AI CEO runs the Meta Ads weekly review Workflow and reads the ad set report you give it (or a connected account, where you have connected one).
3. **It runs the budget pacing skill.** Spend is 18% above plan. Two ad sets are held back by budget, and one cannot leave the learning phase because its daily budget is below the minimum needed for about 50 results a week.
4. **It checks your limits before it recommends anything.** It raises one budget by one step, leaves another alone, shows the arithmetic, and warns which change restarts learning. It stays under your 6,000 ceiling.
5. **You approve in one place.** The recommendation waits in your feed. Nothing has changed in your ad account. You approve, then you (or a connection you have approved) make the change.
6. **It follows up.** Next Monday AI CEO compares cost per result with the previous 90 days and tells you whether to keep the change or go back one step.

The skill is the same one you can paste into Claude. AI CEO removes the retyping and the forgetting: your target, your limits, your history and the follow-up are already there, and every answer shows what it is based on.

Prefer another agent? Paste the skill into Claude, ChatGPT or Gemini, answer its four questions and you get the same report. AI CEO is optional.

## How to install and use a skill

- **Claude Code:** copy the skill's folder (for example `skills/meta-ads-budget-pacing`) into `~/.claude/skills/` for every project, or `.claude/skills/` for one project.
- **Claude, ChatGPT, Gemini and other agents:** open the skill's `SKILL.md`, paste it into the chat or the agent's instructions, and say what you want done. The skill first asks about your tools, goal, model and limits.
- **AI CEO:** [start free](https://www.iimagine.ai/signup?utm_source=github&utm_medium=readme&utm_campaign=meta-ads-skills) and ask it to run the Meta Ads Workflow. AI CEO can run your entire business. You just provide guidance. Start free.

You can also read every skill in full on the web: [skills for Meta Ads on iimagine.ai](https://www.iimagine.ai/skills-for-meta-ads?utm_source=github&utm_medium=readme&utm_campaign=meta-ads-skills).

## FAQ: skills for Meta Ads

**What are skills for Meta Ads?**
A skill for Meta Ads is a SKILL.md file that teaches an AI agent one Meta Ads job, such as checking budget pacing or diagnosing a fall in results. It lists what it needs from you, the steps, the output and how to check that it worked.

**Do these Meta Ads skills work with ChatGPT, Gemini and Claude?**
Yes. They are plain text. In Claude Code, copy the skill folder into your skills folder. In ChatGPT, Gemini or any other agent, paste the SKILL.md into the chat and describe what you want done.

**Are these Claude skills for Meta Ads, or for Facebook and Instagram ads?**
They cover Meta Ads, which means ads on Facebook, Instagram and Meta's other placements, managed in Ads Manager. They work in Claude and in other agents.

**Do I need AI CEO to use them?**
No. Each skill is complete on its own and works in any agent. AI CEO is the optional way to run them as Workflows with your goals, limits and history loaded, and to get approvals and follow-ups in one place.

**Will a skill change my Meta ad account?**
No. A skill reads data and drafts recommendations. Anything that spends money or changes the account waits for your approval.

**How are these different from other Meta Ads skills on GitHub?**
They carry dated, sourced facts, ask about your tools and limits first, are security scanned, are checked for copied text, state a success check, and link to the skills that come before and after.

**How current are the facts in the skills?**
Each fact has a source and the date it was verified. Meta changes its rules, so open the source before relying on a fact for a large decision.

## Built from, licence and contributing

Each skill lists the open-source skills it was built from and what was added: see the [credits](CREDITS.md). MIT licence: see the [licence](LICENSE). Found an out-of-date fact or a wrong step? See [how to contribute](CONTRIBUTING.md).

*Skills for Meta Ads by [IIMAGINE](https://www.iimagine.ai/?utm_source=github&utm_medium=readme&utm_campaign=meta-ads-skills), the makers of AI CEO.*
