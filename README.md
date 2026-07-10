# n8n Lead Qualifier

An AI-powered lead qualification & CRM automation built as an n8n workflow: a form submission is enriched with company data, scored by an LLM, logged to a CRM sheet, and — if it's a hot lead — pushed straight to Slack.

```mermaid
flowchart LR
    A[Typeform submission] --> B[Enrich company] --> C[LLM scoring] --> D[Google Sheets CRM]
    C --> E{Hot lead?}
    E -->|yes| F[Slack alert]
```

See `docs/architecture.md` for the full node-by-node breakdown and diagram.

## Stack

- **Trigger:** Typeform Trigger (native n8n node)
- **Enrichment:** [Abstract API — Company Enrichment](https://www.abstractapi.com/api/company-enrichment)
- **Scoring:** LLM via [OpenRouter](https://openrouter.ai/) (OpenAI-compatible chat completions API)
- **CRM:** Google Sheets
- **Notifications:** Slack
- **Error handling:** dedicated error-handler sub-workflow, wired via n8n's workflow-level `errorWorkflow` setting

## Run it locally

```bash
cp .env.example .env   # edit N8N_BASIC_AUTH_USER / PASSWORD
docker compose up -d
```

n8n will be available at `http://localhost:5678`.

## Set it up

1. Build the demo Typeform per `docs/demo-form-schema.md`.
2. In the n8n UI, import `n8n/error-handler.workflow.json`, then `n8n/lead-qualifier.workflow.json` (**Workflows → Import from File**).
3. Create and bind each credential per `docs/credentials-setup.md` (Typeform, Abstract API, OpenRouter, Google Sheets, Slack).
4. Point the main workflow's **Settings → Error Workflow** at the imported error-handler workflow.
5. Activate the workflow and submit the demo form to see a lead flow end-to-end.

## Repo layout

```
n8n/
  lead-qualifier.workflow.json   # main workflow
  error-handler.workflow.json    # error-handling sub-workflow
docs/
  architecture.md                # node-by-node design + diagram
  credentials-setup.md           # how to obtain/configure every credential
  demo-form-schema.md            # exact Typeform question refs to replicate the intake form
docker-compose.yml                # local n8n instance for running/demoing the workflow
```

## Screenshots

_Add screenshots of a real execution here once the workflow has been run end-to-end._
