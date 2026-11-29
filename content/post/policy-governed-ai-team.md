+++
title = "Running an AI data team on policy, not permission"
tags = [
    "ai",
    "data"
]
date = "2026-11-29"
description = "How AI agents can post to social media, publish content and spend money without per-action approval, and what keeps that safe. Framed by the research on levels of autonomy, with a small data publisher as the worked example."
+++

An earlier post described [building a South African data site with an AI team](/post/mzansidata/). [MzansiData](https://mzansidata.co.za) turns public data into charts for a general reader. Since then most of its day-to-day work has moved to Claude agents: they post to social media, publish content to the site and manage small budgets without asking the owner each time.

That only works if it's safe. This post looks at what the research on levels of autonomy says about letting agents act alone, where it needs filling in, and how social posting, publishing and spending can be automated safely. MzansiData is the worked example.

# Levels describe the human, not the machine

Most people know levels of autonomy from cars. [SAE J3016](https://www.sae.org/standards/content/j3016_202104/) defines six levels of driving automation, from 0 to 5, applied to the feature that's switched on, not the whole vehicle. The analogy breaks down for agents. Driving is one task, and the hand-over takes seconds. An agent team does many tasks with very different risks, and taking over can cost days.

Older work from human factors fits better. [Parasuraman, Sheridan and Wickens (2000)](https://doi.org/10.1109/3468.844354) split automation into four functions: gathering information, analysing it, choosing a decision and carrying it out. Each can be automated to a different level, on a ten-step scale that goes back to [Sheridan and Verplank (1978)](https://ntrl.ntis.gov/NTRL/dashboard/searchResults/titleDetail/ADA057655.xhtml). The split matters because risk sits mostly in the last function: a wrong analysis that nobody publishes does no harm; a wrong post in public does.

[Feng, McDonald and Zhang, "Levels of Autonomy for AI Agents"](https://arxiv.org/abs/2506.12469) brings this to agents. It defines five levels by the role the user plays: Operator, Collaborator, Consultant, Approver and Observer. Two of its ideas are central here: autonomy is a design decision, separate from capability, and a third party could issue "autonomy certificates" that cap the level an agent may run at.

```mermaid
flowchart TD
    accTitle: Levels of autonomy as the human's role
    accDescr: Five levels from Feng, McDonald and Zhang, each named for the human's role. L1 Operator: the human drives, the agent helps when asked. L2 Collaborator: they work side by side. L3 Consultant: the agent leads and asks the human for direction. L4 Approver: the agent asks only about consequential actions; at MzansiData, items on the doubtful list. L5 Observer: the agent acts and the human watches the logs; MzansiData's default stance. Outside the scale sits a hard ceiling of things that always stay with the owner: secrets, payments, terms, IAM, production deploys and code merges.
    l1["<b>L1 Operator</b><br/>the human drives;<br/>the agent helps when asked"]
    l2["<b>L2 Collaborator</b><br/>side by side"]
    l3["<b>L3 Consultant</b><br/>the agent leads,<br/>asks for direction"]
    l4["<b>L4 Approver</b><br/>the agent asks about<br/>consequential actions<br/>MzansiData: doubtful items"]
    l5["<b>L5 Observer</b><br/>the agent acts;<br/>the human watches the logs<br/>MzansiData: default stance"]
    ceil["<b>Hard ceiling</b><br/>outside the scale:<br/>secrets, payments, terms,<br/>IAM, prod deploys,<br/>code merges"]
    l1 --> l2 --> l3 --> l4 --> l5
    l5 -.- ceil
    classDef stance stroke-width:3px
    classDef frame stroke-dasharray: 5 5
    class l5,l4 stance
    class ceil frame
```

*The five levels, named for the human's role. MzansiData runs at L5 by default, drops to L4 for doubtful items, and keeps a short list outside the scale altogether.*

Because the levels describe the human, the level belongs to the system, not to each agent. A board is a useful picture: one default stance, with a short list of matters that come back to it. At MzansiData the default is L5: the agents act within policy and the owner watches. Items on a "doubtful" list need the owner's yes, which is L4 for those items alone. A few things sit outside the scale and never move up, whatever the evidence.

One distinction proved important: the owner diving into a detail by choice isn't dropping a level. Involvement the system *demands* is, and that turned out to be the most useful thing to measure.

# What L5 lacks

At L5 the paper gives the observer activity logs and an emergency off switch, and no other control. On its own that is too thin. Logs and an off switch act only after the fact; they control nothing in advance. An observer who approves nothing up front needs control to come from somewhere else.

The levels also say how the human interacts, not what's at stake. Risk follows reversibility and reach more than difficulty: drafting can be free, while publishing and spending need checks and caps. And the certificates the paper proposes need a stand-in where nobody certifies a small project. A trial can serve: a fixed period, then a written decision that keeps the level or takes it away.

# Policy beforehand, audit afterwards

Per-action approval puts the human in every loop. The alternative is to move the human's judgement to two other points: rules agreed before the work, and records checked after it. This is close to the baseline practices in [Shavit et al., "Practices for Governing Agentic AI Systems" (OpenAI, 2023)](https://openai.com/index/practices-for-governing-agentic-ai-systems/): constrain the action space, require approval for high-stakes actions, make agent activity legible, attribute actions and keep agents interruptible.

The policy works best kept short, saying who decides what, with the detail in linked documents that each have their own change rule. At MzansiData the calendar changes with the owner's OK in chat; budgets and caps only with the figure stated and recorded; experiment pass marks are fixed at approval. The decision log has no change rule, because it's a record. The split means a change to how posts are scheduled doesn't reopen the question of who may spend money.

```mermaid
flowchart TD
    accTitle: How MzansiData's agents are governed
    accDescr: The owner sets the policy. Next to it sits a hard ceiling of actions that always stay with the owner: secrets, payments, IAM, production deploys and code merges. The policy points to linked documents: the operating model, the content calendar, budgets and caps, and the goals. The Claude agents work inside those documents to draft posts, build pages and plan spend. Everything goes through automated checks: figures traced to the source file, brand rules, nothing negative about named people, and spend caps. A pass publishes to the site, to social media through official APIs, or as an ad change. A fail or a doubtful item goes to the owner for a yes, which is L4, and publishes only if the owner agrees. Everything is recorded: the action log, the append-only decision log, write-once decision memos locked for a year, and the forced-dips log. The owner watches those records, the dashboard and a weekly digest at L5.
    e1(["Owner sets the policy"])
    pol["Policy<br/>who decides what"]
    ceil["Always the owner's<br/>secrets, payments, IAM,<br/>prod deploys, code merges"]
    docs["Linked documents<br/>operating model, calendar,<br/>budgets and caps, goals"]
    agent["Claude agents<br/>draft, build, plan spend"]
    checks{"Checks<br/>figures traced to source,<br/>brand rules, caps"}
    esc["Escalate to owner, L4<br/>doubtful or over a cap"]
    pub["Publish<br/>site, social APIs, ads"]
    rec[("Records<br/>action log, decision log,<br/>write-once memos,<br/>forced dips")]
    e2(["Owner watches, L5<br/>dashboard, weekly digest"])
    e1 --> pol
    pol -.- ceil
    pol --> docs --> agent --> checks
    checks -->|pass| pub
    checks -->|fail or doubtful| esc
    esc -->|yes| pub
    pub --> rec
    esc --> rec
    rec --> e2
    classDef frame stroke-dasharray: 5 5
    class ceil frame
```

*Control before the work (policy and its linked documents), checks during it, and records after it that the agents can add to but not rewrite.*

# Automating the risky work safely

The same pattern applies to each kind of work: decide in advance what may run alone, check every action against the policy before it takes effect, send doubtful items to a person, and record everything.

## Social media posts

**The principle.** Posting is public and hard to take back, so it should go only through channels the platform permits, behind an automatic check, with a narrow route for doubtful items.

- *Official APIs only.* X, LinkedIn and Meta ban automated posting, liking and commenting through a browser. Where a platform has no usable API, the channel is either off or gets a one-tap prompt to a person. MzansiData caps itself at one strong post per channel per day and three replies a day on X.
- *A policy check before every post.* Every figure, including years and the numbers in the image's alt text, is traced to source fields that travel with the post; the link, length, brand rules and format are checked; nothing negative may be said about a named person or organisation. A pass publishes; a fail goes to the owner with the reasons.
- *A doubtful list.* Political or social-issue claims in paid content, untraceable numbers, a new format or channel, spend above a cap, any platform warning and off-calendar flagship topics always need a yes. Unanswered within 24 hours, the item is dropped and logged, not published.

Two early incidents tested this. A Facebook card was marked rejected and published six minutes later anyway, so a gate decision now can't be bypassed. And an automation tool recorded a post as approved by the owner when the agent had clicked. A trail that names the wrong person is worse than none; approvals now record who actually acted.

## Publishing content

**The principle.** Approving a plan can replace approving each item, provided the checks are independent and a person's comments can still land without blocking anything.

- *Independent reviews.* Each flagship goes to three reviewers that start from a fresh context: numbers, tone and fairness. Every figure is checked against the publisher's own file. With a primary-sources-only rule, an unsupported number isn't softened; it's removed. One sentence on a schools post came out for exactly that reason.
- *A comment window that never blocks.* Under a trial, agreeing the content calendar is the approval. A flagship is ready on staging two working days before its slot, with one message saying when it goes live. Comments in time are applied first, later ones afterwards, and "hold" pauses it.
- *Content merges itself; code doesn't.* A content-only change publishes at its slot. Anything that changes functionality (code, workflows, infrastructure) goes in a separate change that a person merges.
- *Corrections within 24 hours,* noted publicly if a figure changes.

## Costs and budgets

**The principle.** Spending should be bounded by limits set beforehand and judged by one outcome, not approved line by line.

- *Caps set in advance* for each kind of spend: hosting, AI agents, data connectors and each ad platform. Above a cap, the agent stops and asks; near the AI budget it slows down and says so.
- *One goal for paid work.* MzansiData judges all paid promotion on cost per confirmed paid email subscriber, across all channels together; cost per click is only a check against it. If that cost rises, the goal comes down, not the budget up.
- *Experiments with pass marks.* An experiment may exceed the goal briefly, but needs a hypothesis, a pass mark, its own cap, an end date and a small share of total spend. It ends in a written decision: scale, change and retest once, or stop. A clear "no" counts as success; an inconclusive result is the failure.
- *Budget changes leave a trail:* the owner's OK with the figure stated, recorded in the decision log and a memo.

The earliest lesson came from a first policy draft in which the agent kept its own spending tally. A rule the agent enforces on itself is a promise, not a control. Where a platform allows it, the limit should sit in the platform too.

# Counting forced dips

A useful rule for any L5 system: dropping to a lower level must always be possible, but never required. Each time the system makes the owner run a command, click a button or catch a mistake is a "forced dip", logged as a defect with a cause and a fix.

MzansiData's first week logged 31: sixteen steps the owner had to carry out, six agent errors to catch, four routine approvals policy could have covered, three legitimate L4 approvals and two things only the owner could see. Few were about agent ability. Most came from tool safety settings, platforms without an API, or setup only a person can do, and most now have a permanent fix: a pipeline instead of a command, an API instead of a click.

The agent errors taught the most. One agent duplicated three Instagram posts because it relied on memory rather than reading the account first; agents now read recent posts before publishing. On an ad platform a "Next" button moved and the click landed on "Publish"; only a missing payment method stopped it. Clicks on a changing screen must target the element, not a position. And code changes handed over before their reviews finished, or out of order, were merged and broke. Now a change is handed over only once reviewed, green and checked on staging, in merge order.

# Auditability

If records are to replace per-action approval, they must let someone who wasn't there check what happened. MzansiData keeps five, each answering a different question for an independent reviewer:

- **Action log** of every post, merge and spend. *Verifies:* what the agents did, when and under which rule, and whether doubtful items went to a person. *Limit:* it is written by the agent being audited, so it shows what the agent reports, not necessarily all it did. The remedy is to reconcile it with records the agent can't change: the cloud provider's audit trail, the ad account's activity history, the code host's own history.
- **Decision log**, append-only: every owner decision, dated, in the owner's words; entries are corrected only by later entries. *Verifies:* that each rule or cap an action relied on was actually agreed, and when. *Limit:* it records decisions, not whether they were wise.
- **Decision memos** for top-level decisions such as a policy version or budget change, in write-once, object-locked storage for a year. The agent can add a memo but not overwrite, delete or list them. *Verifies:* the policy text in force on a given date, beyond the reach of later edits. *Limit:* write-once proves a memo wasn't changed, not that one was written for every decision.
- **Forced-dips log.** *Verifies:* how often the system needed the human, and whether that is falling. *Limit:* it depends on dips being noticed and logged.
- **Written experiment decisions.** *Verifies:* that each experiment had a pass mark set beforehand and ended in a decision, not a drift. *Limit:* the pass mark is only as good as the metric.

Together these do what a click on "approve" did, more cheaply and more checkably. A reviewer can take any action, find the rule that allowed it in the decision log, confirm that rule's wording in a locked memo, and check the action against the platform's own history. Approval moves from every action to the rules.

# Principles that generalise

- Define the level by the human's role, for the whole system, with a short escalation list.
- Treat L5 as needing policy beforehand and records afterwards, not just logs and an off switch.
- Sort actions by reversibility and reach; keep a hard ceiling that never moves up.
- Put limits in the platform, not only in the agent.
- Count every forced dip as a defect and fix its cause.
- Make records that an independent reviewer can trust, and reconcile the agent's own log with records it can't change.
- Raise autonomy through trials that end in a written decision.

None of this is finished, and some of it will turn out to be wrong. But approving rules rather than tasks, with the evidence written down, has held up so far.
