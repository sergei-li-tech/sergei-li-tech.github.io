---
title: "The On-Call Pager Becomes a Decision Queue: Read-Only SRE Triage Agents in Production"
description: "How production SRE teams are turning overnight pages into evidence-backed decision queues with read-only triage agents, and the four boundaries that make that safe."
pubDate: 2026-12-20
lang: en
channel: sergei-li-tech
youtube_url: ""
tags: ["sre", "devops", "agentops", "ai-agents"]
draft: false
---

On-call used to start with a wake-up and a scramble: open the ticket, grep logs, chase the first plausible hypothesis, and hope the next query lands closer to the cause. The useful work was always the same. Confirm the blast radius. Rule out competing explanations. Leave a diagnosis a tired human can act on.

That work is read-heavy, repetitive, and expensive at 2:30 AM. It is also a good fit for an agent with scoped tools, provided the agent stays inside a narrow job: investigate, attach evidence, and stop before anything irreversible.

This post is the written deep dive for Video #1 on [`@sergei-li-tech`](https://youtube.com/@sergei-li-tech). The subject is production architecture for **read-only SRE triage agents**: what three teams have actually published in the last six months, and the four boundaries I would put in place before I trusted one with a pager.

## The shift: from starting the investigation to reviewing it

Kiro's data-plane team described the change in one sentence I keep coming back to: ["you no longer start investigations at 2:33 AM; instead you review finished ones at 2:46."](https://kiro.dev/blog/trust-agent-triage/)

That is the whole operational shift. The pager still fires. The on-call engineer still owns the decision. What changes is the first artifact they see. Instead of a raw alarm and an empty investigation, they open a finished brief: what broke, who is affected, which hypotheses were ruled out, and what evidence sits behind each claim.

I think of that queue as a **decision queue**. Each item is a completed investigation waiting for a human judgment: escalate, file a bug, merge a draft fix, or send the agent back with a correction. The engineer spends the night on judgment. The agent spends the night on the grep-and-join work that used to consume the first twenty minutes of every incident.

This only works if the brief is defensible. A confident paragraph with no query links is worse than a blank ticket, because it invites a tired reviewer to rubber-stamp a story. Production triage agents earn trust the same way a junior SRE does: by showing the work.

## What's actually running in production

The last three to six months produced three public write-ups that are useful because they describe operating systems, including failure modes. The numbers below are **as reported by each team**. I am treating them as published operational results, and as a map of the architecture those teams chose.

### Kiro data-plane team (August 21, 2026)

Source: [How We Learned to Trust an AI Agent to Triage Production Incidents](https://kiro.dev/blog/trust-agent-triage/)

Kiro's data-plane team runs the serving path for agentic chat traffic. When an availability alarm fires, someone has to decide whether the ticket is real, what broke, and who is affected. They put an investigator on that queue: an agent running on **Kiro CLI**, connected through **MCP servers with read-only access**, steered by **markdown operational rules**, and backed by **107 skills loaded on demand**.

The reported production numbers for a representative month:

- About **250 unattended investigations**
- Median duration of **13.6 minutes**
- A Sunday **2:33 AM PDT** incident diagnosed in **13 minutes 35 seconds**
- A monthly bill equal to **nine of their top-tier subscriptions**
- **96.9% of tool calls are reads**

The guardrails are the part I would copy first. Credentials are **read-only by default**. **Only humans resolve tickets or change severity.** The agent investigates and posts a diagnosis. A person decides what happens next.

They also published a real failure in the learning loop. Interrupted sessions wrote raw ticket comments into their corrections store. Future sessions then treated those fragments as operational wisdom. The fix was **schema validation plus a nightly prune**. Validated corrections become lessons. Skills drafted from new incidents go through **human review** before they join the library.

That last detail matters more than the latency number. A triage agent that learns from its own interrupted runs will get worse in a way that looks like progress, because the store keeps growing.

### Snowflake internal data team (October 19, 2026)

Source: [How Snowflake Built an Agent to Fix Broken Data Pipelines](https://www.snowflake.com/en/blog/ai-agent-fixes-data-pipeline-failures/)

Snowflake's internal data team took the same pattern one step further down the repair path. Their agent investigates **every monitored pipeline failure** and goes from detection to a **ready-to-review PR in under 16 minutes on average**.

Over five months, they reported **hundreds of merged PRs** and **500+ pipelines improved**.

The authority split is the same as Kiro's, applied to code instead of tickets. The agent investigates and proposes a repair. **Humans keep merge authority and decide what ships.** A draft PR is a decision artifact. It is a prepared change with context, waiting for a reviewer who still owns production.

For a data platform, that is the right place to draw the line. Pipeline failures repeat. The investigation script is stable enough to automate. The merge is still a production change, and production changes stay with a person.

### PagerDuty SRE agent (June 24, 2026)

Source: [Inside PagerDuty's SRE Agent: How We Built Deep Incident Investigation](https://www.pagerduty.com/eng/inside-pagerdutys-sre-agent-how-we-built-deep-incident-investigation/)

PagerDuty's engineering write-up is useful for a different reason. It is a postmortem of agent architecture under incident load.

Their first SRE Agent was a single agent with a large context window and a set of investigation tools. That design returned useful output for initial triage. When they pushed it toward the deeper investigation a senior SRE would actually run, the monolith broke down. Context grew until the model had more incident material than it could weigh. Instructions piled up until new capabilities competed with existing ones. Sequential hypothesis testing stretched diagnosis time. The on-call engineer could watch the run only after it finished.

The response was structured, specialized investigation workflows: a coordinator that holds the incident, and focused sub-agents that each take one hypothesis or one slice of context, then report evidence back. Deep incident investigation needs that split. A single prompt stuffed with alerts, topology, runbooks, and history is a poor substitute for a senior SRE's habit of asking one question at a time.

If you are building this for a lean team, start with the Kiro shape: one investigator, read-only tools, a short brief. When investigations get long and multi-service, PagerDuty's lesson applies. Specialize the workflow before you enlarge the prompt.

## Four production boundaries every DevOps/SRE team needs

The three write-ups converge on the same operating model. The agent may look widely. The agent may not act irreversibly. Everything it claims has to be checkable. Anything it learns has to survive validation.

These are the four boundaries I would require before an agent touches a production ticket queue.

### 1. Read-only credentials by default

Enforce this in **IAM and in the MCP server allowlist**. Prompt instructions are a reminder, and a reminder is a weak control at 2:33 AM when a session is under pressure to "just fix it."

Kiro's reported mix is the design target: **96.9% of tool calls are reads**. Reads are safe to parallelize, safe to retry, and safe to leave running unattended. Writes are a different class of action and need a different class of control.

A practical default:

- The triage role can query logs, metrics, traces, deploy history, and ticket state.
- The triage role cannot mutate production, rotate secrets, change alarm thresholds, or close tickets.
- A write-capable credential is a separate, human-gated path, used only after a person has accepted the brief.

If the agent can change production because a steering file asked it nicely, the system is one prompt injection or one confused session away from an outage you caused yourself.

### 2. Receipts for every claim

Every diagnosis should link the **exact query, log line, trace, or dashboard** that produced it. "Database latency looks elevated" is a vibe. "This query, this time window, these three hosts" is a receipt.

Receipts do three jobs at once:

- They let the on-call engineer verify the brief in minutes.
- They make a wrong conclusion cheap to catch, because the evidence is attached.
- They give the next investigation a starting point, so the agent does not rediscover the same query path every night.

Kiro's Sunday incident is a useful picture of the finished artifact: a diagnosis posted with competing hypotheses ruled out and a recommended next action, written with supporting evidence. The engineer's contribution was reading that brief and making the call.

If a claim has no receipt, it does not belong in the decision queue.

### 3. Human-owned irreversible actions

Keep a short, explicit list of actions only a human may take:

- Resolve or close a ticket
- Change severity
- Merge to a production branch
- Roll forward or roll back a deploy
- Page another team, or file an upstream escalation, unless a person has approved that step

Kiro stated the ticket rule directly: only humans resolve tickets or change severity. Snowflake kept merge authority with humans even after the agent started opening ready-to-review PRs. Those are the same rule in two costumes. Investigation can be unattended. Irreversible action stays owned.

This is also how you keep the decision queue honest. The agent's job is to reduce the time from alarm to a reviewable recommendation. The human's job is to accept, reject, or redirect that recommendation.

### 4. Schema-validated learning loops

A triage agent that writes its own memory will eventually write garbage into that memory. Kiro published the failure mode: interrupted sessions dumped raw ticket comments into the corrections store, and later sessions studied those comments as lessons.

The fix they described is the one I would implement on day one:

- Validate every correction against a schema before it is stored.
- Reject incomplete or interrupted runs.
- Prune the store on a schedule.
- Turn only validated corrections into lessons.
- Keep skill drafts behind human review before they enter the playbook library.

Learning loops compound whatever you let through. Schema validation is how you decide what is allowed to compound.

## How lean teams and solo founders run this pattern

You do not need Kiro's ticket volume or Snowflake's pipeline count to use the same architecture. A startup or a solo founder usually has the opposite problem: one person is the on-call rotation, the reviewer, and the person who has to ship the next feature in the morning.

The lean version of this system is a **scheduled read-only triage agent** that runs when something fails, or on a morning sweep of overnight alerts, and leaves one of two artifacts:

1. A **morning decision brief**: what failed, what the evidence shows, which hypotheses were ruled out, and the recommended next action.
2. A **draft fix PR**, when the cause is a code or config change the agent can propose without merging.

The runtime can stay small:

- A dispatcher that watches alerts, failed jobs, or a ticket inbox.
- An agent session with read-only credentials to logs, metrics, traces, and the repo.
- A short steering file: investigate, attach receipts, never merge, never close, never change severity.
- A handful of markdown skills for the failures you actually see: deploy regression, dependency timeout, pipeline schema break, certificate expiry.
- An observability trace for every run, in a tool such as Langfuse, so you can see which tools were called, which queries ran, and where the session stopped.

Trace the run the same way you would trace a production service. If you cannot reconstruct why the agent recommended a restart, you cannot trust the brief, and you cannot correct the skill that produced it.

For a solo founder, the morning review is the whole on-call process. You open the brief, check the receipts, and decide. If the agent drafted a PR, you review the diff with the investigation attached. The night shift becomes a queue of finished work. Your job is still the judgment.

Start with one service or one pipeline family. Keep the credential read-only. Require receipts. Keep merge and ticket resolution in your own hands. Add skills only after a real incident, and only after you have reviewed the draft. That is the same production pattern the larger teams published, scaled to a team of one.

## What's next on `@sergei-li-tech`

The next video on [`@sergei-li-tech`](https://youtube.com/@sergei-li-tech) is the live walkthrough of this pattern: a read-only triage agent catching a failing service or pipeline, posting an evidence-linked diagnosis and a draft PR, and logging the full trace.

The written architecture comes first. The demo is where we watch the decision queue fill in.
