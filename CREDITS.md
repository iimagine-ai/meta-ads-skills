# Credits

Each skill here is original text written by IIMAGINE. It was built from the open-source skills below (all MIT unless stated), with the additions listed. The text of a source skill is not copied; overlap is checked before a skill is published.

### Meta Ads account setup

Built from:

- [facebook-ads-account-settings-audit by coupler-io](https://github.com/coupler-io/skills/blob/main/marketing-and-ads/facebook-ads/facebook-ads-account-settings-audit/SKILL.md) (MIT)
- [meta-ads by hyperfx-ai](https://github.com/hyperfx-ai/marketing-skills/blob/main/skills/meta-ads/SKILL.md) (MIT)

What IIMAGINE added:

- Gives each person the least access that does the job and names who must keep full control
- Requires two-factor sign-in for everyone before any spend, using Meta's rule that only a person with full control can turn it on
- Lists every asset with its owner, so an agency leaving never takes the ad account with it
- Keeps passwords and keys out of the plan and the chat

### Meta Ads copy

Built from:

- [05-ad-copy-global by minhnv0807](https://github.com/minhnv0807/ai-business-skills/blob/master/skills/en/05-ad-copy-global/SKILL.md) (MIT)
- [paid-ad-copy-writer by Affitor](https://github.com/Affitor/affiliate-skills/blob/main/skills/automation/paid-ad-copy-writer/SKILL.md) (MIT)

What IIMAGINE added:

- Writes every variant from one angle at a time, so a test of copy tests the copy
- Requires each claim to point to proof and drops any claim without it
- Checks every variant for implied personal attributes before it is shown
- Tells the agent to read the preview for cut-off text instead of relying on remembered length limits

### Meta Ads API usage

Built from:

- [meta-ads by YSY-99](https://github.com/YSY-99/meta-ads-api-field-guide/blob/main/.claude-template/skills/meta-ads/SKILL.md) (MIT)
- [meta-ads by boringmarketer](https://github.com/boringmarketer/boring-marketing-skills/blob/main/skills/meta-ads/SKILL.md) (MIT)

What IIMAGINE added:

- Starts every task in read-only mode and moves to writes only on the owner's approval, one object type at a time
- Requires new objects to start as PAUSED, so a script can never spend money by mistake
- Handles Meta's rate-limit and token errors by name, with a back-off rule in numbers
- Keeps tokens out of code, logs and chats

### Meta Ads attribution reading

Built from:

- [attribution-credit-check-meta-ads by mardab96](https://github.com/mardab96/meta-ads-skills/blob/main/attribution-credit-check-meta-ads/SKILL.md) (MIT)
- [attribution-reconciler by aaron-he-zhu](https://github.com/aaron-he-zhu/aaron-marketing-skills/blob/main/ad/scale/attribution-reconciler/SKILL.md) (Apache-2.0)

What IIMAGINE added:

- Reads each report in the attribution setting it was run with and says so on every number
- Compares the same results under 1-day click, 7-day click and 7-day click with 1-day view, using Meta's own comparison view
- Separates reporting differences (window, date of impression) from tracking faults, which the tracking audit owns
- Tells the owner which number to use for which decision

### Meta Ads audience overlap

Built from:

- [audience-overlap-review-meta-ads by mardab96](https://github.com/mardab96/meta-ads-skills/blob/main/audience-overlap-review-meta-ads/SKILL.md) (MIT)
- [facebook-ads-audience-targeting-analysis by coupler-io](https://github.com/coupler-io/skills/blob/main/marketing-and-ads/facebook-ads/facebook-ads-audience-targeting-analysis/SKILL.md) (MIT)

What IIMAGINE added:

- Reads Meta's auction overlap signal first and lists only ad sets that share audiences, not every pair
- Puts a cost on the overlap: the results each ad set would need to leave learning, and what combining them would give
- Says when overlap is intended (for example retargeting next to prospecting with an exclusion) and leaves it alone
- Recommends one change at a time and names the learning restart it causes

### Meta Ads audience research

Built from:

- [51-audience-research-global by minhnv0807](https://github.com/minhnv0807/ai-business-skills/blob/master/skills/en/51-audience-research-global/SKILL.md) (MIT)
- [facebook-ads-audience-targeting-analysis by coupler-io](https://github.com/coupler-io/skills/blob/main/marketing-and-ads/facebook-ads/facebook-ads-audience-targeting-analysis/SKILL.md) (MIT)

What IIMAGINE added:

- Starts from the owner's real customers and past results and labels every other audience idea as a guess to test
- Sorts audiences into cold, warm and hot groups and sizes each against the 100-person lookalike source minimum
- Turns each audience into one question the creative must answer, so research feeds the ads
- Checks that the business can serve each place and group before it is listed

### Meta Ads bidding and cost controls

Built from:

- [facebook-ads by OpenClaudia](https://github.com/OpenClaudia/openclaudia-skills/blob/main/skills/facebook-ads/SKILL.md) (MIT)
- [meta-ads-coach by marian-rey](https://github.com/marian-rey/meta-ads-coach/blob/main/meta-ads-coach/SKILL.md) (MIT)

What IIMAGINE added:

- Starts with highest volume and moves to a cost goal only when the owner has a hard limit and enough results
- Sets the goal from the owner's break-even and the real cost, never below what the ad set has achieved
- Warns before each change whether it may restart learning
- Separates the cost goal, which keeps the average near a number, from the bid cap, which limits the bid in each auction

### Meta Ads budget pacing

Built from:

- [facebook-ads-budget-pacing by coupler-io](https://github.com/coupler-io/skills/blob/main/marketing-and-ads/facebook-ads/facebook-ads-budget-pacing/SKILL.md) (MIT)
- [budget-reallocation-planner-meta-ads by mardab96](https://github.com/mardab96/meta-ads-skills/blob/main/budget-reallocation-planner-meta-ads/SKILL.md) (MIT)

What IIMAGINE added:

- Calculates the minimum daily budget an ad set needs to reach about 50 results a week, from Meta's learning-phase rule
- Uses Meta's real pacing limits (daily maximum 175% of the daily budget, weekly maximum 7 times the daily budget) to judge whether spend is normal
- Separates ad sets that are capped by budget from ones that cannot find delivery, because they need opposite actions
- Gives a step-by-step change rule with a stop condition instead of a single number

### Meta Ads budget plan

Built from:

- [facebook-ads by OpenClaudia](https://github.com/OpenClaudia/openclaudia-skills/blob/main/skills/facebook-ads/SKILL.md) (MIT)
- [paid-ads by mia-ppp](https://github.com/mia-ppp/PMM-Skills/blob/main/skills/paid-ads/SKILL.md) (MIT)

What IIMAGINE added:

- Works the budget backwards from the 50-results-a-week learning rule and the owner's target cost, so every ad set can leave learning
- Uses Meta's real pacing limits (175% a day, 7 times the daily budget a week) so the plan does not read normal spend as a fault
- Limits the number of ad sets to what the budget can feed, and says which to drop first
- Tests the plan against the owner's cash limit and stock before it is shown

### Meta Ads campaign structure

Built from:

- [campaign-structure-audit-meta-ads by mardab96](https://github.com/mardab96/meta-ads-skills/blob/main/campaign-structure-audit-meta-ads/SKILL.md) (MIT)
- [ads-meta by BenAIOS](https://github.com/BenAIOS/benai-skills/blob/develop/plugins/ads/skills/ads-meta/SKILL.md) (MIT)

What IIMAGINE added:

- Counts ad sets from the budget and the 50-results rule instead of from habit, and drops the surplus ones
- Chooses between Advantage+ and manual set-up with a written rule and a reason the owner can read
- Keeps prospecting and retargeting apart only when the budget and audience size support it
- Names one learning-safe rule for later changes, so structure is not reshuffled every week

### Meta Ads catalog setup

Built from:

- [advantage-plus-diagnosis-meta-ads by mardab96](https://github.com/mardab96/meta-ads-skills/blob/main/advantage-plus-diagnosis-meta-ads/SKILL.md) (MIT)
- [black-friday-ad-spend-on-low-stock-products by coupler-io](https://github.com/coupler-io/skills/blob/main/marketing-and-ads/black-friday/black-friday-ad-spend-on-low-stock-products/SKILL.md) (MIT)

What IIMAGINE added:

- Checks that each product ID matches the ID the Pixel sends, the most common reason catalog ads show nothing
- Sets a clean-product share the feed must reach before any budget is committed
- Refuses to advertise products that are out of stock or low on stock
- Lists required fields from Meta's current field page and flags anything it could not verify

### Meta Ads competitor research

Built from:

- [competitor-ad-research by sandbaseai](https://github.com/sandbaseai/sandbase-skills/blob/main/research/competitor-ad-research/SKILL.md) (Apache-2.0)
- [ad-library-teardown by ScrapeAtlas](https://github.com/ScrapeAtlas/social-media-agent-skills/blob/main/skills/ad-library-teardown/SKILL.md) (MIT)

What IIMAGINE added:

- Reads only what the Ad Library really shows (creative, Page, start date) and names what it does not show, such as spend and results
- Uses an ad's running time as a weak hint, never as proof that it works
- Ends each finding with a gap or test idea the owner's own offer can use, and never a copy of a competitor's wording
- Checks the owner's own proof before suggesting a claim like a competitor's

### Meta Ads creative briefs

Built from:

- [creative-brief by coleschaffer](https://github.com/coleschaffer/copywritingskills-rmbc/blob/main/skills/creative-brief/SKILL.md) (MIT)
- [ad-creative-generation by hyperfx-ai](https://github.com/hyperfx-ai/marketing-skills/blob/main/skills/ad-creative-generation/SKILL.md) (MIT)

What IIMAGINE added:

- Gives every brief the placement sizes and safe zones from Meta's pages, so the maker does not guess
- States the one thing the viewer must remember, the proof that backs it and the claim limits, so the maker cannot add an unproven claim
- Ends each brief with a checklist the maker ticks before sending it back
- Keeps the brief to one page

### Meta Ads creative fatigue

Built from:

- [creative-fatigue-review-meta-ads by mardab96](https://github.com/mardab96/meta-ads-skills/blob/main/creative-fatigue-review-meta-ads/SKILL.md) (MIT)
- [facebook-ads-creative-fatigue by coupler-io](https://github.com/coupler-io/skills/blob/main/marketing-and-ads/facebook-ads/facebook-ads-creative-fatigue/SKILL.md) (MIT)

What IIMAGINE added:

- Uses Meta's own thresholds (Creative limited below 2 times the cost of past ads, Creative fatigue at 2 times or more) as the fatigue test, so the verdict matches what Ads Manager shows
- Warns that adding a new ad restarts learning for the ad set, and plans replacements in one batch
- Checks exposure across campaigns on the same Page, which Meta counts but most reviews ignore
- Turns the measured creative lifespan into a monthly production target

### Meta Ads creative strategy

Built from:

- [meta-ads-strategy by adkit](https://github.com/adkit/ads-skills/blob/main/skills/meta-ads-strategy/SKILL.md) (MIT)
- [ads-creative-development by rampstackco](https://github.com/rampstackco/claude-skills/blob/main/dist/pi/.agents/skills/ads-creative-development/SKILL.md) (MIT)

What IIMAGINE added:

- Builds each angle from an audience question and a piece of proof the owner really holds, so no angle rests on a claim that cannot be backed
- Forces the test to vary one thing at a time by pairing each angle with one format, then crossing only the winners
- Plans the format by placement with Meta's recommended ratios, so vertical placements are not forgotten
- Sets how many ads to test per ad set from the budget, so a small budget is not spread across too many

### Meta Ads creative testing

Built from:

- [ads-creative-development by rampstackco](https://github.com/rampstackco/claude-skills/blob/main/dist/pi/.agents/skills/ads-creative-development/SKILL.md) (MIT)
- [facebook-ads by OpenClaudia](https://github.com/OpenClaudia/openclaudia-skills/blob/main/skills/facebook-ads/SKILL.md) (MIT)

What IIMAGINE added:

- Tests one change at a time and says in advance what a win looks like, with numbers
- Uses Meta's own test length rule (at least 7 days, at most 30) and says "no winner yet" instead of guessing
- Reads the result in two parts, the cost per result and the number of results, so a cheap result from a few events is not trusted
- Ends with the next test, so the learning builds on itself

### Meta Ads disapprovals and restrictions

Built from:

- [metaads by mfwarren](https://github.com/mfwarren/entrepreneur-claude-skills/blob/main/skills/marketing-growth/MetaAds/SKILL.md) (MIT)
- [ad-creative by alirezarezvani](https://github.com/alirezarezvani/claude-skills/blob/main/marketing-skill/skills/ad-creative/SKILL.md) (MIT)

What IIMAGINE added:

- Reads the rejection reason and the rule page first, so the fix answers the real reason and not a guess
- Separates a rejected ad (fix or request review) from a restricted account (a different path with higher stakes)
- Drafts a short factual review request with the evidence, and no argument or threat
- Forbids workarounds such as new accounts or copied ads to get around a restriction

### Meta Ads goal and offer fit

Built from:

- [ads-north-star-strategy by gooseworks-ai](https://github.com/gooseworks-ai/goose-skills/blob/main/skills/shared/ads-north-star-strategy/SKILL.md) (MIT)
- [paid-ads-strategy by kostja94](https://github.com/kostja94/marketing-skills/blob/main/skills/strategies/commercial/paid-ads/SKILL.md) (MIT)

What IIMAGINE added:

- Works out the most a result can cost from price and margin before any objective is chosen
- Picks the optimization event from how many results the budget can buy per week, using Meta's 50-result rule, so the ad set can leave learning
- Scores the offer on a fixed readiness list and stops with a named blocker instead of advising ads for an offer that cannot convert
- Hands the result to the next planning skill with the numbers already filled in

### Meta Ads lead forms

Built from:

- [facebook-ads by OpenClaudia](https://github.com/OpenClaudia/openclaudia-skills/blob/main/skills/facebook-ads/SKILL.md) (MIT)
- [meta-ads by kostja94](https://github.com/kostja94/marketing-skills/blob/main/skills/paid-ads/platforms/meta-ads/SKILL.md) (MIT)

What IIMAGINE added:

- Chooses the form type from the follow-up capacity of the business, so a form that brings more leads than the team can call back is not chosen
- Counts the questions against Meta's limit of 15 and keeps only the ones that sort good leads from bad
- Works out the cost per qualified lead from the form's expected qualification rate, so the owner sees the real price
- Sets a maximum reply time and a plan for the lead data, so leads do not go cold

### Meta Ads learning phase plan

Built from:

- [facebook-ads-account-structure-and-learning-phase-review by coupler-io](https://github.com/coupler-io/skills/blob/main/marketing-and-ads/facebook-ads/facebook-ads-account-structure-and-learning-phase-review/SKILL.md) (MIT)
- [learning-phase-check-meta-ads by mardab96](https://github.com/mardab96/meta-ads-skills/blob/main/learning-phase-check-meta-ads/SKILL.md) (MIT)

What IIMAGINE added:

- Lists the exact edits that restart learning from Meta's page, so nobody restarts it by accident
- Projects results to day 7 with a table and says in advance whether the ad set can reach about 50
- Gives a day-by-day check list so the agent does not invent work and does not stay silent either
- Offers the fixes Meta names for Learning limited in a fixed order of cost to the owner

### Meta Ads measurement plan

Built from:

- [paid-ads by mia-ppp](https://github.com/mia-ppp/PMM-Skills/blob/main/skills/paid-ads/SKILL.md) (MIT)
- [conversion-signal-qa by aaron-he-zhu](https://github.com/aaron-he-zhu/aaron-marketing-skills/blob/main/ad/activate/conversion-signal-qa/SKILL.md) (Apache-2.0)

What IIMAGINE added:

- Fixes one source of truth for each number, so the owner's sales report and Meta's report are never mixed up
- Sets the attribution setting and the date to judge before spending, so a campaign is never judged inside its learning period
- Defines a result per account type, and for leads uses qualified leads from the owner's follow-up, which Meta cannot see
- Writes the success and stop rules as numbers with a named starting value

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

### Meta Ads policy compliance

Built from:

- [ad-creative by alirezarezvani](https://github.com/alirezarezvani/claude-skills/blob/main/marketing-skill/skills/ad-creative/SKILL.md) (MIT)
- [paid-ads by boringmarketer](https://github.com/boringmarketer/boring-marketing-skills/blob/main/skills/paid-ads/SKILL.md) (MIT)

What IIMAGINE added:

- Tells the agent to open the current rule page for each topic before judging, so a stale rule is never applied
- Checks personal-attribute wording, which is the most common reason copy is rejected
- Checks the Special Ad Category declaration and the targeting limits that follow from it
- Marks each item pass, fix or read the source, and never says an ad is approved

### Meta Ads pre-launch checklist

Built from:

- [launch-meta-ad-campaign by gooseworks-ai](https://github.com/gooseworks-ai/goose-skills/blob/main/skills/shared/launch-meta-ad-campaign/SKILL.md) (MIT)
- [conversion-signal-qa by aaron-he-zhu](https://github.com/aaron-he-zhu/aaron-marketing-skills/blob/main/ad/activate/conversion-signal-qa/SKILL.md) (Apache-2.0)

What IIMAGINE added:

- Gives a go or no-go from named blockers instead of a long list with no verdict
- Checks the tracking audit result and refuses a go while the verdict is fix first
- Fixes the review date and the quiet period before the campaign starts
- Records exactly what was approved, so the first review can judge it

### Meta Ads retargeting and lookalikes

Built from:

- [facebook-ads by OpenClaudia](https://github.com/OpenClaudia/openclaudia-skills/blob/main/skills/facebook-ads/SKILL.md) (MIT)
- [meta-ads by kostja94](https://github.com/kostja94/marketing-skills/blob/main/skills/paid-ads/platforms/meta-ads/SKILL.md) (MIT)

What IIMAGINE added:

- Checks every source against Meta's 100-person lookalike minimum and the 1,000 to 5,000 range Meta suggests before it is used
- Sets the days people stay in a retargeting audience from the sales cycle, not from habit
- Excludes buyers from retargeting and states what the exclusion costs in reach
- Limits retargeting spend to a share of the budget so prospecting is not starved

### Meta Ads rules and automation

Built from:

- [meta-ads by hyperfx-ai](https://github.com/hyperfx-ai/marketing-skills/blob/main/skills/meta-ads/SKILL.md) (MIT)
- [meta-ads by YSY-99](https://github.com/YSY-99/meta-ads-api-field-guide/blob/main/.claude-template/skills/meta-ads/SKILL.md) (MIT)

What IIMAGINE added:

- Starts every rule as a notification only and moves to an action only after the rule has been right for a set number of checks
- Writes each condition with its time range and a minimum number of results, so a rule never reacts to noise
- Checks every rule against the learning phase, so a rule never restarts learning by itself
- Lists rules that must never be automated: scaling up, turning on new ads and anything tied to a personal attribute

### Meta Ads scaling plan

Built from:

- [meta-ads-coach by marian-rey](https://github.com/marian-rey/meta-ads-coach/blob/main/meta-ads-coach/SKILL.md) (MIT)
- [facebook-ads by OpenClaudia](https://github.com/OpenClaudia/openclaudia-skills/blob/main/skills/facebook-ads/SKILL.md) (MIT)

What IIMAGINE added:

- Requires proof of a stable winner (enough results, enough days, cost inside target) before any raise
- Raises in fixed steps with a wait between, and writes the exact go-back rule in numbers
- Checks stock, cash and tracking first, the three things that make scaling lose money
- Plans a second route, new creative and new audiences, for when one ad set cannot take more spend

### Meta Ads targeting

Built from:

- [facebook-ads-audience-targeting-analysis by coupler-io](https://github.com/coupler-io/skills/blob/main/marketing-and-ads/facebook-ads/facebook-ads-audience-targeting-analysis/SKILL.md) (MIT)
- [meta-ads by hyperfx-ai](https://github.com/hyperfx-ai/marketing-skills/blob/main/skills/meta-ads/SKILL.md) (MIT)

What IIMAGINE added:

- Separates audience controls (hard limits) from audience suggestions (hints), the difference most owners get wrong
- Excludes current customers and checks the exclusion list is not so large that delivery dries up
- States when a limit costs delivery and asks the owner whether the limit is worth it
- Applies the extra targeting limits of a Special Ad Category

### Meta Ads tracking audit

Built from:

- [pixel-capi-signal-quality-audit-meta-ads by mardab96](https://github.com/mardab96/meta-ads-skills/blob/main/pixel-capi-signal-quality-audit-meta-ads/SKILL.md) (MIT)
- [conversion-signal-qa by aaron-he-zhu](https://github.com/aaron-he-zhu/aaron-marketing-skills/blob/main/ad/activate/conversion-signal-qa/SKILL.md) (Apache-2.0)

What IIMAGINE added:

- Compares Meta's count with the owner's own report and states the gap in percent, with a rule for what the gap means
- Separates missing events from double counting, because they need opposite fixes
- Checks event match quality per event and names the first detail to add
- Stops all other optimization advice while the data is broken

### Meta Ads tracking setup

Built from:

- [53-tracking-setup-global by minhnv0807](https://github.com/minhnv0807/ai-business-skills/blob/master/skills/en/53-tracking-setup-global/SKILL.md) (MIT)
- [pixel-capi-signal-quality-audit-meta-ads by mardab96](https://github.com/mardab96/meta-ads-skills/blob/main/pixel-capi-signal-quality-audit-meta-ads/SKILL.md) (MIT)

What IIMAGINE added:

- Gives each account type its own event list with the value fields that Meta needs
- Makes one event ID rule for browser and server events from the start, so purchases are never counted twice
- Lists the customer details that raise match quality by Meta's own priority table and asks for consent first
- Ends with a test list the owner can run and a pass or fail for each line

### Meta Ads weekly review

Built from:

- [facebook-ads-performance-report by coupler-io](https://github.com/coupler-io/skills/blob/main/marketing-and-ads/facebook-ads/facebook-ads-performance-report/SKILL.md) (MIT)
- [account-health-check-meta-ads by mardab96](https://github.com/mardab96/meta-ads-skills/blob/main/account-health-check-meta-ads/SKILL.md) (MIT)

What IIMAGINE added:

- Reviews last week's decisions first (what we changed, what happened), so the review learns from its own advice
- Uses Meta's Sunday-to-Saturday budget week as the default window, so spend pacing and results line up
- Treats the newest days as incomplete when the attribution setting has a delay, instead of reporting them as drops
- Lists ad sets to leave alone (still learning) next to the ones to change

### Build and start a Meta Ads campaign

Built from:

- [launch-meta-ad-campaign by gooseworks-ai](https://github.com/gooseworks-ai/goose-skills/blob/main/skills/shared/launch-meta-ad-campaign/SKILL.md) (MIT)
- [campaign-structure-audit-meta-ads by mardab96](https://github.com/mardab96/meta-ads-skills/blob/main/campaign-structure-audit-meta-ads/SKILL.md) (MIT)

What IIMAGINE added:

- Stops at the pre-launch go or no-go, and a no-go goes back to the Skill that owns the blocker
- Runs the lead form step only for instant form lead ads, so a store does not carry it
- Fixes the quiet period and the first judgement date before spend begins
- Hands the creative to a person with a brief and checks it against the rules before approval

### Fix a disapproved Meta ad

Built from:

- [metaads by mfwarren](https://github.com/mfwarren/entrepreneur-claude-skills/blob/main/skills/marketing-growth/MetaAds/SKILL.md) (MIT)
- [ad-creative by alirezarezvani](https://github.com/alirezarezvani/claude-skills/blob/main/marketing-skill/skills/ad-creative/SKILL.md) (MIT)

What IIMAGINE added:

- Reads the reason before writing anything, so the fix matches the real rule
- Rewrites and re-checks the ad before any review request, so the ad is fixed even if the review fails
- Drafts one short factual request, not a long argument
- Forbids new accounts and copied ads as ways around a decision

### Plan Meta Ads

Built from:

- [ads-north-star-strategy by gooseworks-ai](https://github.com/gooseworks-ai/goose-skills/blob/main/skills/shared/ads-north-star-strategy/SKILL.md) (MIT)
- [paid-ads by mia-ppp](https://github.com/mia-ppp/PMM-Skills/blob/main/skills/paid-ads/SKILL.md) (MIT)

What IIMAGINE added:

- Stops with a named blocker when the offer is not ready, so no budget is planned for ads that cannot convert
- Carries the same target cost per result through every step, so the plan never contradicts itself
- Skips competitor research when no competitor runs ads, and says so
- Ends with one approval for the whole plan, with the dates for the first judgement

### Run a Meta Ads creative test

Built from:

- [ads-creative-development by rampstackco](https://github.com/rampstackco/claude-skills/blob/main/dist/pi/.agents/skills/ads-creative-development/SKILL.md) (MIT)
- [facebook-ads by OpenClaudia](https://github.com/OpenClaudia/openclaudia-skills/blob/main/skills/facebook-ads/SKILL.md) (MIT)

What IIMAGINE added:

- Writes the decision rule before any result is seen
- Reads the test only after the minimum days and results, so a lucky start is never called a winner
- Ends with the next test or the adoption, so every test feeds the next
- Hands the creative step to a person with a brief

### Scale a winning Meta Ads campaign

Built from:

- [meta-ads-coach by marian-rey](https://github.com/marian-rey/meta-ads-coach/blob/main/meta-ads-coach/SKILL.md) (MIT)
- [facebook-ads by OpenClaudia](https://github.com/OpenClaudia/openclaudia-skills/blob/main/skills/facebook-ads/SKILL.md) (MIT)

What IIMAGINE added:

- Refuses to scale until the Skill's winner check passes, so scaling never starts on a lucky week
- Adds retargeting and lookalike routes before the budget is raised, so volume has somewhere to go
- Checks pacing after each step and goes back one step on a bad result
- Asks the owner before every step

### Set up Meta Ads tracking

Built from:

- [53-tracking-setup-global by minhnv0807](https://github.com/minhnv0807/ai-business-skills/blob/master/skills/en/53-tracking-setup-global/SKILL.md) (MIT)
- [pixel-capi-signal-quality-audit-meta-ads by mardab96](https://github.com/mardab96/meta-ads-skills/blob/main/pixel-capi-signal-quality-audit-meta-ads/SKILL.md) (MIT)

What IIMAGINE added:

- Gives the owner one list of who must do what and in what order, so access and installation do not stall
- Runs the audit only after installation and refuses to pass the Workflow on a fix-first verdict
- Runs the catalog step only for a store with products to advertise
- Ends with a policy check, so the first ads are not rejected for wording or category

### Weekly Meta Ads review

Built from:

- [facebook-ads-performance-report by coupler-io](https://github.com/coupler-io/skills/blob/main/marketing-and-ads/facebook-ads/facebook-ads-performance-report/SKILL.md) (MIT)
- [account-health-check-meta-ads by mardab96](https://github.com/mardab96/meta-ads-skills/blob/main/account-health-check-meta-ads/SKILL.md) (MIT)

What IIMAGINE added:

- Skips the diagnosis and fatigue steps when nothing is off target, so a good week costs little
- Records last week's approved changes so the next review can judge them
- Marks every point where work stops for a person
