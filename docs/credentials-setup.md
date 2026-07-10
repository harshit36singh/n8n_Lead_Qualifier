# Credentials setup

None of these keys are stored in this repo — the workflow JSON only references credentials by name. After importing the workflows into n8n, create each credential below in n8n's **Credentials** panel and rebind it on the matching node (n8n will prompt you for any unresolved credential when you open the workflow).

## 1. Typeform (Typeform Trigger node)

1. Build the demo form per `docs/demo-form-schema.md`.
2. In n8n, create a **Typeform API** credential using a [personal access token](https://developer.typeform.com/get-started/personal-access-token/) from your Typeform account (Settings → Personal tokens).
3. On the **Typeform Trigger** node, set the credential and pick your form's ID.
4. Activate the workflow once — n8n registers the Typeform webhook automatically on activation.

## 2. Abstract API — Company Enrichment (HTTP Request node)

1. Sign up free at [abstractapi.com](https://www.abstractapi.com/api/company-enrichment) and subscribe to the **Company Enrichment API** (free tier).
2. Copy your API key.
3. In n8n, create a **Query Auth** credential (`httpQueryAuth`) named `Abstract API` with:
   - Name: `api_key`
   - Value: `<your key>`
4. Bind it to the **Enrich Company (Abstract API)** node.

## 3. OpenRouter (Score Lead node)

1. Create an account at [openrouter.ai](https://openrouter.ai/) and generate an API key.
2. In n8n, create a **Header Auth** credential (`httpHeaderAuth`) named `OpenRouter API` with:
   - Name: `Authorization`
   - Value: `Bearer <your key>`
3. Bind it to the **Score Lead (OpenRouter)** node.
4. The node defaults to `openai/gpt-4o-mini` — swap the `model` field in the node's JSON body for any other OpenRouter-hosted model.

## 4. Google Sheets (Log Lead to CRM Sheet node)

1. Create a Google Sheet named e.g. "Leads CRM" with a tab called `Leads` and this header row:
   `Name | Email | Company | Industry | Employees | Domain | Role | Budget | Message | Score | Tier | Reasoning | SubmittedAt`
2. In n8n, create a **Google Sheets OAuth2** credential and complete the OAuth consent flow.
3. On the **Log Lead to CRM Sheet** node, select your spreadsheet and confirm the `Leads` sheet/tab.

## 5. Slack (Notify Sales + Notify Automation Alerts nodes)

1. Create a free Slack workspace (or use an existing one) with two channels: `#sales-leads` and `#automation-alerts`.
2. Create a Slack app at [api.slack.com/apps](https://api.slack.com/apps), install it to your workspace, and grant it `chat:write` scope.
3. In n8n, create a **Slack API** credential using the app's Bot User OAuth token.
4. Bind it on both **Notify Sales (Hot Lead)** (in `lead-qualifier.workflow.json`) and **Notify Automation Alerts** (in `error-handler.workflow.json`).

## 6. Wiring the error-handling sub-workflow

1. Import and save `error-handler.workflow.json` first — note the workflow ID n8n assigns it (visible in the URL when the workflow is open).
2. Import `lead-qualifier.workflow.json`, open its **Settings**, and set **Error Workflow** to the sub-workflow you just imported.
