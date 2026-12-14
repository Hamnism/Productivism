# Differences by product type

The core (SKILL.md) stays the same. Only where you add weight changes.

## App

Many components; money, permissions, or concurrency are involved.

- **Strengthen the Decide group.** Lock down the contracts between components (spec) and the mockups before the Builders start.
- **Never skip paper review.** Any design touching permissions, money, concurrency, or data users must not see gets reviewed, no exceptions.
- **The Checker brings its own scenarios, separate from the Builder's tests.** Rapid clicks, two tabs, swapped responses, the moment a page opens. Later in a project, more bugs survive passing tests.
- **Write the rule on day one: anywhere the UI says "done," decide from the response body.** A success code is not proof that something is done.
- M1 tends to run long. Show the owner the first screen early, even mid-M1.
- Put environment setup (tool installs) in the environment configuration so the Checker does not reinstall on every start.

## Media

Pages, articles, and social posts that attract outside people.

- **Strengthen M0 metrics.** Exclude bots, exclude the team's visits, and cross-check against an external source, all on Day 0–1. Deciding on inflated numbers wastes days.
- **Write voice rules before the first post.** Starting without a post format leads to policy reversals and the same corrections repeating.
- **Keep M1 short and get to M2 (reach) early.** While outside traffic is zero, prioritize backlinks, mentions, search-engine registration and update pings, and automated listing requests over new pages. Run them as experiments ([growth.md](growth.md)).
- **Already built and nobody comes?** Join through Day 0' ([start.md](start.md) §2); it usually places you at M2.
- **Don't drift from the target channel.** If the goal is a search engine, don't report success with an app-store ranking.
- Keep a table of channel owners (site, articles, social, store, data collection). Don't give articles, social, and data collection to one role.
