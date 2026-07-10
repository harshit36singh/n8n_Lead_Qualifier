# Demo intake form schema (Typeform)

The workflow expects a Typeform form with these questions. Set each question's **Ref** (under the question's "Deeper settings" in the Typeform builder) to the exact value in the `ref` column below — `Normalize Lead` matches on `ref`, not on the question label.

| Question | Type | `ref` |
|---|---|---|
| What's your full name? | Short text | `full_name` |
| What's your work email? | Email | `email` |
| What's your company website? | Website / short text | `company_website` |
| What's your role? | Short text or Multiple choice | `role` |
| What are you looking to solve? | Long text | `message` |
| What's your budget range? | Multiple choice (e.g. `<$1k`, `$1k-5k`, `$5k-20k`, `$20k+`) | `budget` |

## Why refs, not labels

Typeform's webhook payload (`form_response.answers[]`) identifies each answer by the question's `field.ref` and `field.id`, not by its display text — so relabeling a question later (e.g. changing wording for clarity) won't break the workflow as long as the `ref` stays the same.

## Creating the form

1. Create a free Typeform account and a new form with the six questions above.
2. For each question, open **Logic / Settings → Ref** and set it to the value in the table.
3. Publish the form and note its form ID (the part of the share URL after `to/`) — you'll need it for the Typeform Trigger node and for connecting the trigger's webhook in `docs/credentials-setup.md`.
