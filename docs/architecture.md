# Architecture

## Flow diagram

```mermaid
flowchart TD
    A[Typeform Trigger] --> B[Normalize Lead]
    B --> C[Enrich Company - Abstract API]
    C --> D[Combine Lead + Enrichment]
    D --> E[Score Lead - OpenRouter LLM]
    E --> F[Parse LLM Score]
    F --> G[Log Lead to CRM Sheet]
    G --> H{Is Hot Lead?}
    H -->|yes| I[Notify Sales - Slack]
    H -->|no| J[End]

    K[Error Trigger] --> L[Format Error]
    L --> M[Notify Automation Alerts - Slack]
```

`Error Trigger` lives in the separate `error-handler.workflow.json` sub-workflow. The main workflow's `settings.errorWorkflow` points at it, so any node failure in the main run is caught and reported instead of failing silently.

## Node-by-node

| # | Node | Type | Purpose |
|---|------|------|---------|
| 1 | Typeform Trigger | `n8n-nodes-base.typeformTrigger` | Fires when someone submits the demo lead intake form. |
| 2 | Normalize Lead | `n8n-nodes-base.code` | Flattens Typeform's `answers` array (keyed by field `ref`) into simple fields: `name`, `email`, `role`, `message`, `budget`, `companyWebsite`, `domain`. |
| 3 | Enrich Company (Abstract API) | `n8n-nodes-base.httpRequest` | Looks up the lead's company domain against [Abstract's Company Enrichment API](https://docs.abstractapi.com/api/company-enrichment) for industry/size/location. Configured to continue on failure so a bad or missing domain doesn't kill the run. |
| 4 | Combine Lead + Enrichment | `n8n-nodes-base.code` | Merges the normalized lead with enrichment data, falling back to `"Unknown"` for any field enrichment couldn't fill in. |
| 5 | Score Lead (OpenRouter) | `n8n-nodes-base.httpRequest` | Sends the combined lead JSON to an LLM via [OpenRouter's chat completions API](https://openrouter.ai/docs) with a system prompt asking for a strict JSON verdict: `{score, tier, reasoning}`. |
| 6 | Parse LLM Score | `n8n-nodes-base.code` | Parses the model's JSON response and attaches `score` / `tier` / `reasoning` to the lead record (falls back to a `cold` verdict if the model returns malformed JSON). |
| 7 | Log Lead to CRM Sheet | `n8n-nodes-base.googleSheets` | Appends every lead — regardless of tier — as a row in a Google Sheet acting as the CRM. |
| 8 | Is Hot Lead? | `n8n-nodes-base.if` | Branches on `tier === "hot"`. |
| 9 | Notify Sales (Hot Lead) | `n8n-nodes-base.slack` | Posts a formatted alert to a Slack channel only for hot leads. Warm/cold leads are already logged in step 7 and need no further action. |

## Why this shape

This workflow was deliberately built to exercise the node categories that show up most in automation-engineer job descriptions: a webhook-style trigger, an external HTTP integration, an LLM-driven branching decision, a database/sheet write, a chat notification, and a dedicated error-handling sub-workflow — all wired together as one demoable, importable artifact rather than five disconnected snippets.
