# 🎫 AI Ticket Routing + SLA Escalation

An n8n support automation that reads incoming support emails, has an AI agent classify and route each ticket, logs it to a ticket register, and watches SLA deadlines with multi-level escalation.

## Problem

Support emails land in one shared inbox. Someone has to read each one, decide who owns it and how urgent it is, and then remember to chase it. Urgent tickets get lost and SLA breaches are noticed only when the client complains.

## Solution

Two flows in one workflow:

```mermaid
flowchart TB
    subgraph Routing [1 · Routing — every minute]
        G[Gmail Trigger] --> AI[AI Classifier<br/>chain of thought]
        AI --> F[Category · priority · owner · SLA]
        F --> S1[Google Sheets<br/>ticket register]
        S1 --> N[Slack: notify owner]
    end
    subgraph SLA [2 · SLA Watcher — every 5 minutes]
        R[Read open tickets] --> B{SLA breached?}
        B -- yes --> L[Compute escalation level]
        L --> X{Level}
        X -- 0 --> O[Slack: remind owner]
        X -- 1 --> TL[Slack: notify team lead]
        X -- 2 --> D[Email: director]
        O & TL & D --> U[Update row:<br/>escalation level]
    end
```

## Technical highlights

- **AI classification with reasoning**: the agent explains its decision before giving a structured result (category, priority, owner, SLA), which makes routing more accurate and auditable
- **Structured Output Parser**: always valid JSON, flattened into sheet columns
- **Google Sheets as a lightweight ticket database** with upsert, so the same ticket is never logged twice
- **Escalation levels** (owner → team lead → director) are calculated from how long the SLA has been breached
- **"New escalation?" filter**: each level is sent only once, so nobody gets spammed every 5 minutes

## Tech stack

n8n · Gmail · OpenAI chat model (AI Agent) · Google Sheets · Slack · Schedule Trigger

## How to use

1. Import `workflow.json` into n8n
2. Create credentials: Gmail OAuth2, OpenAI, Google Sheets, Slack
3. Create a Google Sheet with columns for ticket ID, category, priority, owner, SLA deadline, status and escalation level, and set its ID in the sheet nodes
4. Set the Slack channels / users and the director's email
5. Adjust categories, owners and SLA times in the AI classifier prompt

> All API keys, IDs and personal data in this export have been replaced with placeholders (`YOUR_VALUE`, `YOUR_ID`).

---

Built by [Hryhorii Hutkovskyi](https://github.com/hutkovskyi-ai) · AI Automation Specialist
