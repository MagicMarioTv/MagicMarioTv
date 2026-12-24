# Hi, I'm Mario

I automate the manual work behind streaming operations, and I build AI agents for the parts that need judgment.

At **Skydance** (formerly Warner Bros. Discovery) I run encoding and streaming delivery operations for HBO Max and Discovery+, across a catalog of more than 100,000 titles. I built an automation there that posts status notes to our asset management system through its API. By hand, that took about half a shift, an estimated four hours a day. It logs what it has posted and retries failures, so an interrupted run never posts twice.

Before that, I spent six years in master control at Cox Media Group, where live television taught me that systems fail and what matters is how fast you see it.

## Start here

**[Fallback triage agent](https://github.com/MagicMarioTv/fallback-triage-agent)** · [4 minute walkthrough](https://www.loom.com/share/b1785b21e0cb4baf925a319a48563529)

An AI agent for the delivery problems no routing rule can place. It proposes which team should act, with its evidence, and a person approves or corrects every proposal in Slack.

- Right team on **31 of 39** invented cases labeled before it saw them. Always giving the most common answer gets 19.
- Stress tested on 120 more. Planted text reached two drafted messages; after the fix, the sealed half scored **60 of 60**.
- About **$0.002** a case. Runs on n8n, Claude, MCP, Slack and AWS (S3, Lambda).

## More builds

- **[SOP search over MCP](https://github.com/MagicMarioTv/n8n-automations/tree/main/w10-sop-assistant-mcp)** · [walkthrough](https://www.loom.com/share/1404deec8dd842cebafd55f93ed1f014): answers from procedure documents with citations, and lets other AI clients use the same search as a tool. 18 of 20 on a hand-reviewed question set.
- **[Media request triage](https://github.com/MagicMarioTv/n8n-automations/tree/main/w7-media-request-triage)** · [walkthrough](https://www.loom.com/share/707c524b660a4813927403be195a0c13): an intake form, an AI classifier tested on 15 hand-labeled requests, and a Slack approval step.
- **[n8n-automations](https://github.com/MagicMarioTv/n8n-automations)**: all the smaller builds, one folder each, with the reasoning and what broke.

Four questions I ask of anything I build:

- **Idempotency**: what happens if this runs twice?
- **Error handling**: where do failures land when nobody is watching?
- **Cost**: which steps need an LLM, and which are just plumbing?
- **Verification**: how do I know it worked?

## Credentials

[Claude Certified Associate, Foundations](https://www.credly.com/badges/60789d91-265e-447e-a52f-1d64f2aa2a3f) (Anthropic, August 2026) · AI Agents Course (Hugging Face, September 2026) · Introduction to MCP and MCP: Advanced Topics (Anthropic Academy) · n8n Academy Foundations track

Atlanta, GA · [LinkedIn](https://www.linkedin.com/in/mario-moreno-a219399b)
