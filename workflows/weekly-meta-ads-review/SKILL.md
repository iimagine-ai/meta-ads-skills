---
name: weekly-meta-ads-review
description: "The weekly routine for a Meta Ads account: pull the numbers, check for problems, write the review and approve the changes. Use every week, after the Sunday-to-Saturday week ends. Chains four skills and stops for your approval before anything changes."
version: 0.1.0
license: MIT
author: IIMAGINE
metadata:
  iimagine:
    standard: "0.1"
    pack: meta-ads
    keyword: weekly meta ads review
    verified: 2026-12-11
    built_from:
      - name: facebook-ads-performance-report
        author: coupler-io
        licence: MIT
        source: [github.com source](https://github.com/coupler-io/skills/blob/main/marketing-and-ads/facebook-ads/facebook-ads-performance-report/SKILL.md)
      - name: account-health-check-meta-ads
        author: mardab96
        licence: MIT
        source: [github.com source](https://github.com/mardab96/meta-ads-skills/blob/main/account-health-check-meta-ads/SKILL.md)
    enhancements:
      - Skips the diagnosis and fatigue steps when nothing is off target, so a good week costs little
      - Records last week's approved changes so the next review can judge them
      - Marks every point where work stops for a person
---
# Weekly Meta Ads review (Workflow)
## Objective and result
Keep a Meta Ads account on target with a short, repeatable weekly routine. The result is the weekly review plus a list of approved changes.
## When to use
- Once a week, after the Sunday-to-Saturday week ends (for example Monday morning).
## When not to use
- To set up an account or build campaigns. Those are other Workflows.
## Inputs to ask for
The target, the budget, the attribution setting, the kind of account (store, lead generation or local service) and access to read the account. See each skill's inputs.

### Business limits
Ask before recommending to scale, cut or move spend: the stock level of the advertised products, the most the owner can spend on ads, and the balance between new and returning customers. Never recommend scaling a product that is nearly out of stock. Never cut all prospecting to reach a cost target without saying what it does to new customers.
Starting values (parameters): `big_move` 20%, `pace_gap` 10%.
## Steps
Each step names its Skill. `[A]` means stop for approval; `[H]` means a person does it.
1. **Get the data** `[H or connected account]`: export the week at campaign, ad set and ad level, or read it from the connected account.
2. **First look** using **meta-ads-weekly-review** (steps 1 to 4): scorecard, last week's decisions, what moved.
3. **If a result is off target by `big_move` (starting value 20%) or more** run **meta-ads-performance-diagnosis**. Otherwise skip.
4. **If frequency is rising, CTR is falling or Meta shows Creative limited or Creative fatigue** run **meta-ads-creative-fatigue**. Otherwise skip.
5. **If spend is more than `pace_gap` (starting value 10%) off plan, or an ad set is Learning limited** run **meta-ads-budget-pacing**. Otherwise skip.
6. **Write the review** using **meta-ads-weekly-review** (steps 5 to 7), including the findings from steps 3 to 5 and the leave-alone list.
7. **Decide** `[A]`: the owner approves, changes or rejects each decision.
8. **Apply approved changes** `[H]`: a person makes the changes in Ads Manager and writes down what was changed and when.
## Output format
The weekly review (see meta-ads-weekly-review) plus the list of approved changes with dates. Save both where the owner can open them.
## Completion criteria
- **Quality:** every step that ran produced its output; every decision has an owner's answer.
- **Time:** about 30 minutes of agent work plus the owner's reading time.
- **Cost:** the sum of the skills that ran; a week with nothing off target runs two steps.
## Guardrails
Read only until step 8. Nothing that spends money or edits an ad is done without approval.
## Tools and access
Read access to Ads Manager (free). Edit access only for step 8.
## Model need
A large model.
## Works with other skills
meta-ads-weekly-review, meta-ads-performance-diagnosis, meta-ads-creative-fatigue, meta-ads-budget-pacing.

### Pack rules (the same in every Meta Ads skill)
When two skills or two rules disagree, apply them in this order:
1. **Data quality first.** If tracking or attribution looks broken, flag or fix that before changing anything else.
2. **The owner's limits win.** A budget ceiling, stock level, cash limit or "ask first" setting overrides any recommendation.
3. **Protect learning.** Do not recommend a significant edit to an ad set whose last significant edit is under 7 days ago, unless it is wasting money or breaking a rule.
4. **One adjustment at a time per ad set.** Wait `wait_days` (starting value 3) before the next adjustment.
5. **Each job has one owner.** Fatigue thresholds come from meta-ads-creative-fatigue, budget steps from meta-ads-budget-pacing, and cause-finding from meta-ads-performance-diagnosis. Never apply two different thresholds for the same decision.
6. **Start with the job that costs the most today.** For most accounts that is the weekly review and a diagnosis of wasted spend (the cheapest money to recover), then tracking, then the budget, then creative.
## Edge cases
- **No Meta data for the week:** stop at step 1 and say why.
- **A new campaign still learning:** report it as learning and do not recommend changes.
## Case studies
The case studies for each step are in the Skills it uses: meta-ads-weekly-review (regular review that ends in decisions), meta-ads-performance-diagnosis (fix bottlenecks in order), meta-ads-creative-fatigue (planned refresh) and meta-ads-budget-pacing (move budget by evidence). Reported by the parties that ran them, not independently verified; retrieved 2026-12-08. Sources: [impmarketing.co source](https://impmarketing.co/meta-ads-optimization-how-we-increased-roas-by-187-and-cut-cpa-by-66/) and [sweatpantsagency.com source](https://sweatpantsagency.com/scaling-facebook-ads-case-study)
## Reference facts (verified 2026-12-11)
- Meta's weekly budget runs Sunday to Saturday. Source: [facebook.com source](https://www.facebook.com/business/help/190490051321426)
These facts can change. Before relying on one, open its source and use the current text if it differs.
In AI CEO this Workflow runs by itself every week, reads your account and waits for your approval at every decision.
## Built from
The four Skills listed above, which are built from facebook-ads-performance-report (coupler-io, MIT), account-health-check-meta-ads (mardab96, MIT) and others, plus IIMAGINE's own additions.
