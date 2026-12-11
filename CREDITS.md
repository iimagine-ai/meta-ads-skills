# Credits

Each skill here is original text written by IIMAGINE. It was built from the open-source skills below (all MIT unless stated), with the additions listed. The text of a source skill is not copied; overlap is checked before a skill is published.

### Meta Ads budget pacing

Built from:

- [facebook-ads-budget-pacing by coupler-io](https://github.com/coupler-io/skills/blob/main/marketing-and-ads/facebook-ads/facebook-ads-budget-pacing/SKILL.md) (MIT)
- [budget-reallocation-planner-meta-ads by mardab96](https://github.com/mardab96/meta-ads-skills/blob/main/budget-reallocation-planner-meta-ads/SKILL.md) (MIT)

What IIMAGINE added:

- Calculates the minimum daily budget an ad set needs to reach about 50 results a week, from Meta's learning-phase rule
- Uses Meta's real pacing limits (daily maximum 175% of the daily budget, weekly maximum 7 times the daily budget) to judge whether spend is normal
- Separates ad sets that are capped by budget from ones that cannot find delivery, because they need opposite actions
- Gives a step-by-step change rule with a stop condition instead of a single number

### Meta Ads performance diagnosis

Built from:

- [account-health-check-meta-ads by mardab96](https://github.com/mardab96/meta-ads-skills/blob/main/account-health-check-meta-ads/SKILL.md) (MIT)
- [facebook-ads-performance-report by coupler-io](https://github.com/coupler-io/skills/blob/main/marketing-and-ads/facebook-ads/facebook-ads-performance-report/SKILL.md) (MIT)
- [meta-ads-analyzer by gooseworks-ai](https://github.com/gooseworks-ai/goose-skills/blob/main/skills/shared/meta-ads-analyzer/SKILL.md) (MIT)

What IIMAGINE added:

- A data-maturity gate taken from Meta's learning-phase rules, so the skill refuses to blame an ad set that has not had time to settle
- One decision table that maps each metric movement to a cause and the next check, with one rule per row
- A like-for-like check (same dates, same attribution setting) before any diagnosis, which the source skills only mention
- Every recommendation states whether it restarts the learning phase

### Meta Ads scaling plan

Built from:

- [meta-ads-coach by marian-rey](https://github.com/marian-rey/meta-ads-coach/blob/main/meta-ads-coach/SKILL.md) (MIT)
- [facebook-ads by OpenClaudia](https://github.com/OpenClaudia/openclaudia-skills/blob/main/skills/facebook-ads/SKILL.md) (MIT)

What IIMAGINE added:

- Requires proof of a stable winner (enough results, enough days, cost inside target) before any raise
- Raises in fixed steps with a wait between, and writes the exact go-back rule in numbers
- Checks stock, cash and tracking first, the three things that make scaling lose money
- Plans a second route, new creative and new audiences, for when one ad set cannot take more spend

### Weekly Meta Ads review

Built from:

- [facebook-ads-performance-report by coupler-io](https://github.com/coupler-io/skills/blob/main/marketing-and-ads/facebook-ads/facebook-ads-performance-report/SKILL.md) (MIT)
- [account-health-check-meta-ads by mardab96](https://github.com/mardab96/meta-ads-skills/blob/main/account-health-check-meta-ads/SKILL.md) (MIT)

What IIMAGINE added:

- Skips the diagnosis and fatigue steps when nothing is off target, so a good week costs little
- Records last week's approved changes so the next review can judge them
- Marks every point where work stops for a person
