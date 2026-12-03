# Client request triage agent

An AI agent that does the first pass on incoming client requests at a sports digital agency: it reads each request, classifies it, estimates urgency, drafts a ticket and a reply, and hands it to a person to approve.

Based on a process I know from the inside (Client Operations for sports clients). All data here is invented; no real client names or internal information.

## Why this project

Many roles ask for experience deploying agents in companies. This project shows how I would do it end to end: understand the process, decide whether AI fits, design it, build it, measure it and plan the rollout.

## The 7 steps

| # | Step | File | Status |
| --- | --- | --- | --- |
| 1 | Understand the process | [`01-process.md`](01-process.md) | To do |
| 2 | Decide if AI fits | [`02-decision.md`](02-decision.md) | To do |
| 3 | Design | [`03-design.md`](03-design.md) | To do |
| 4 | Build | [`04-build/`](04-build/) | To do |
| 5 | Evals | [`05-evals.md`](05-evals.md) | To do |
| 6 | Rollout plan | [`06-rollout.md`](06-rollout.md) | To do |
| 7 | Business case | [`07-business-case.md`](07-business-case.md) | To do |

## What each step answers

1. **Process:** Who sends requests and through which channels? Who handles them today, how long does it take, where does it hurt? Draw the current flow.
2. **Decision:** A fixed rule, a workflow with AI, or an agent? Buy, build or do nothing? Why?
3. **Design:** What the agent does, which tools it uses (email, ticketing, knowledge base), and where a person decides.
4. **Build:** Working version in n8n or Python, tested with 20–30 sample requests.
5. **Evals:** How many it classifies correctly, where it fails, which risks appear.
6. **Rollout:** Pilot, shadow mode (the agent proposes, a person decides), metrics to go to production, team training.
7. **Business case:** Hours saved, cost per request, risks and how they are mitigated.

## Demo

(Screenshot or 2–3 minute video, once built.)

## What I learned

(Fill in at the end.)
