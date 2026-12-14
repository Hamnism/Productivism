# Growth: experiments and organic reach

Used from M0 (the reach test), then from M2 (and at Day 0' when the product exists but nobody comes). Growth runs as a fresh session each day. It decides, starts, and stops experiments on its own within the budget in PLAN, and reports in the weekly comment. The owner is asked only for things on the owner's list (new external accounts or paid services, money, a new name in public).

## 0. The reach test (M0)

Before any real building, find out whether outside people respond at all. *(from failure: two launches built first and got almost no outside users; the test itself is a hypothesis)*

1. **The smallest public thing**, live within 3 days of plan approval: one page that says what the product does for whom, with one call to action (sign up, reply, try a hand-run version). One Builder card and one Design card at most.
2. **Put it where the audience already is**, on the channels named in PLAN. Approving the plan approved these posts. Where a post needs the owner's own account, prepare a posting kit (the text, where, and the steps) and the owner posts everything in one sitting.
3. **Count outside responses** with the team and bots excluded, cross-checked against an external source. This also proves the metrics work.
4. **On the gate date**: ≥k responses → M1. Below k → the PM recommends changing the audience or channel and running it once more, or stopping. Never start M1 on hope.

Record the test as an experiment file like any other.

## 1. The experiment loop

Every growth action is an experiment with a judge date. Nothing runs open-ended.

1. **Hypothesis**: on which channel, which metric, by how much, by when. ("Search clicks from Google on 〈query group〉 rise from 5 to 30 a week by 〈date〉.")
2. **Action**: what you will do, how much effort, and how much money (if any, it must be within the budget).
3. **Judge date**: fixed in advance, usually 2–4 weeks for search, 1 week for social and communities.
4. **Decide on the judge date**, using only numbers that match an external source:
   - Adopt: it hit the number. Make it a routine (automate it if possible) and stop tracking it as an experiment.
   - Stop: it missed. Write one line on why, and append it to `docs/rejected.md` so nobody repeats it without new evidence.
   - Extend once: the data is too thin to judge. One extension only; then adopt or stop.

Rules:

- **At most 3 experiments at once.** More than that and nothing can be attributed. *(hypothesis: the number; judge dates come from failure)*
- **One owner per experiment** (usually Growth; a Builder when it needs code).
- **Write the experiment before starting** in `docs/experiments/E-YYYYMMDD-<topic>.md` (hypothesis, action, judge date, stop rule). Results are appended on the judge date. These files are records: commit them straight to main.
- **Judge on the target channel.** If the goal is search, an app-store ranking is not a result.
- **Measuring is automated.** Growth spends its time on actions, not on daily reports.

Experiment file:

```markdown
# E-YYYYMMDD-<topic>
Hypothesis: 〈channel〉 〈metric〉 goes from 〈now〉 to 〈target〉 by 〈date〉
Action: 〈what, effort, cost〉
Judge date: 〈date〉   Stop rule: 〈number below which we stop〉
Owner: 〈role〉
## Result (on the judge date)
〈number, source〉 → adopt / stop / extend once (reason, 1 line)
```

## 2. Order of work while outside traffic is near zero

1. **Can people and crawlers find it at all?** Indexing, sitemaps, store listing basics.
2. **Is there a reason for others to point at it?** Something worth citing or linking.
3. **Is it where the audience already is?** Communities, listings, social.
4. Only then: more pages or features.

## 3. Organic reach tactics (candidates, not a checklist)

Pick at most 3 at a time as experiments. Mark each one tried in the experiment log.

### Search (media and web)

- **Indexing**: sitemap submitted to search consoles; index coverage errors fixed; canonical URLs; update pings (e.g. IndexNow) on publish; pages render without client-side-only content.
- **Query discovery**: use search-console query data to find queries where you already show up at positions 8–30, and improve those pages first.
- **Pages that answer one query each**: long-tail pages with a clear title, the answer in the first lines, and structured data where it fits.
- **Internal linking**: hub pages that link related pages; no orphan pages.
- **Quotable facts and original data**: rankings, statistics, or a one-line definition that others (and AI answers) can cite with a link.
- **Speed and mobile**: fix what the search console reports as failing.

### Links and mentions

- **Something worth linking to**: original data, free tools, embeddable widgets or badges with a link back.
- **Lists and directories** relevant to the niche.
- **Outreach** to writers and site owners who cover the topic, with one specific thing they can use. Respect each site's rules; no bulk messaging.

### Communities and social

- Post where the audience already gathers, following each community's rules and the voice rules.
- Automate routine posts once the format is proven; keep a person-reviewed format for anything new.
- A new kind of external post (a new channel or a new account) is on the owner's list. Posting in an approved channel with approved voice rules is not.

### Apps

- **Store listing**: keywords in title and subtitle, screenshots that show the core value in the first two, and a short description that answers "what is it for."
- **A web page per core use case**, so the app can be found from search, not only from the store.
- **Ask for reviews** at a moment of success, not at launch.

## 4. Don'ts

- Running more than 3 experiments at once.
- Experiments without a judge date, or extending more than once.
- Judging on numbers that have not been cross-checked against an external source.
- Re-running a stopped experiment without new evidence.
- Paid ads or sponsorships (out of scope; the owner decides).
