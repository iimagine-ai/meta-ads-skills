# Credits

Each skill here is original text written by IIMAGINE. It was built from the open-source skills below (all MIT unless stated), with the additions listed. The text of a source skill is not copied; overlap is checked before a skill is published.

### meta-ads-budget-pacing

Built from:

- [facebook-ads-budget-pacing](https://github.com/coupler-io/skills/blob/main/marketing-and-ads/facebook-ads/facebook-ads-budget-pacing/SKILL.md) by coupler-io (MIT)
- [budget-reallocation-planner-meta-ads](https://github.com/mardab96/meta-ads-skills/blob/main/budget-reallocation-planner-meta-ads/SKILL.md) by mardab96 (MIT)

What IIMAGINE added:

- Calculates the minimum daily budget an ad set needs to reach about 50 results a week, from Meta's learning-phase rule
- Uses Meta's real pacing limits (daily maximum 175% of the daily budget, weekly maximum 7 times the daily budget) to judge whether spend is normal
- Separates ad sets that are capped by budget from ones that cannot find delivery, because they need opposite actions
- Gives a step-by-step change rule with a stop condition instead of a single number
