Welcome to the amazon-ads-skills wiki!
# Amazon Ads Skills

> A portable Amazon Ads decision library for AI agents.

**Current release:** `v1.9.0`  
**Default operating mode:** `Suggest`  
**Live Amazon Ads writes:** External Connector / Executor only

Amazon Ads Skills is a structured decision and reasoning layer for Amazon advertising workflows.

It packages **15 focused Skills** covering account audits, monitoring, diagnosis, search terms, targeting, bids, budgets, placements, profitability, growth, experiments, and post-change learning.

The project is designed for AI-agent runtimes such as **Codex, Claude Code, WorkBuddy, and other file-capable Agent Skills hosts**.

It is intentionally **not** an autonomous Amazon Ads write bot.

---

## What this project does

Amazon Ads Skills helps an agent turn advertising evidence into controlled decisions:

```text
evidence
↓
identity / lineage / coverage / connector checks
↓
campaign objective + retail/economic context
↓
observation
↓
hypothesis
↓
supported cause or unresolved uncertainty
↓
guarded action / experiment / hold
↓
external execution when separately authorized
↓
readback
↓
outcome review + optimization memory