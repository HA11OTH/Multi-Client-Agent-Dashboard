# Multi-Client-Agent-Dashboard

A dashboard for people who run AI agents for several clients. It gives the operator one place to see what every agent is doing for every client, what is waiting for approval, what went wrong and what it costs. Think of a manager overseeing a team: each agent has a record, and you can see which ones are doing well.

**Status:** early setup. Nothing is built yet.

## Who it is for

Anyone who runs agents for more than one business and needs to keep track of them, whether the agents are written in Python or built in a no-code tool. Review-reply agents come first, and I am the first user.

Clients get a separate, private dashboard that shows them only their own business. That one is not part of this repo.

## What it will show

For every client and agent:

- status and recent runs
- replies and actions waiting for approval
- errors
- cost
- time to reply
- who approved what

Beyond uptime, the aim is to judge agent quality:

- a record for each agent: approval rate, edit rate and an eval score
- cost against the fee charged for each client
- a pause switch for any agent
- an audit log of what was done for whom

## How agents report in

Agents send reports to the dashboard through a simple HTTP webhook. Python agents get a one-line helper, and no-code flows such as n8n can call the same webhook. Everything lands in one shared run log.

Each run records: the run, the agent, the client, the inputs, the tool calls, the output, the status, the cost and the approver.

## Related

The first agents it will track are the review-reply agents compared in [Review-Reply-Agent-Comparison](https://github.com/HA11OTH/Review-Reply-Agent-Comparison). A results page for that comparison is planned to live here.

## Repo layout

| Folder | What goes there |
| --- | --- |
| `docs/` | Design notes, the run log schema and decisions |
| `server/` | The API that receives agent reports and stores the run log |
| `web/` | The operator dashboard in the browser |
| `helpers/` | The one-line Python helper, and notes for no-code tools |
| `seed-data/` | Synthetic clients, agents and runs for demos and tests |
| `deploy/` | Cloud deployment: container setup and config templates |

## Data and privacy

Everything in this repo is synthetic or generic. Real client data never goes in this repo. It lives only in a private deployment, with each client kept separate.

## Roadmap

- [ ] Run log schema and the reporting webhook
- [ ] Python helper
- [ ] Operator view: clients, agents, runs and approvals
- [ ] Agent records, cost per client and the pause switch
- [ ] Audit log
- [ ] Cloud deployment
- [ ] Results page for the review-reply comparison

## Using this repo

The code is MIT licensed, so you can copy it, run it and build on it. Keep the licence notice with any copy. Use synthetic data only and keep API keys out of commits.

## Licence

MIT. See `LICENSE`.
