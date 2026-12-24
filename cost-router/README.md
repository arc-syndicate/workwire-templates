# Cost Router — free n8n template

**Estimate every AI call before it runs, route it to the cheapest model that can do the job, and hard-stop at a daily cap you set. A receipt for every call.**

By WorkWire / ARC Syndicate. Free template.

## What it does

A free n8n template that sits between your automations and your AI provider:

1. **Estimate first.** Every task is priced before any call is made (token estimate × your model's real rates).
2. **Route by job, not habit.** Classify/summarize work goes to your cheap model, writing to standard, hard reasoning to premium. You set the three model IDs and prices in one Settings node.
3. **Hard daily cap.** If a call would push today's spend past your cap, the template refuses it — no call, no spend, a clear 429 receipt explaining why. At 80% of cap it warns on every receipt.
4. **Receipt for every call.** Model, tier, estimated vs actual cost, tokens, spend-so-far today. No silent spend.

Works with any OpenAI-compatible endpoint (the HTTP node is pre-pointed at OpenAI; change the URL + header credential for Anthropic, OpenRouter, a local model, etc.).

## Why it exists (the honest proof)

This template is the stripped-down version of the cost gate running our own production agent system. In production, that gate:

- refused under-budgeted jobs at preflight instead of letting them die mid-run,
- stopped three runaway jobs in a single night when the daily cap bit — before they could burn past it,
- warns at 80% of cap and stops at 100%, with a receipt for every decision.

Evidence labels we use: **Live-proven** = survived a real production incident; **Fault-tested** = passed deliberate failure drills.

Import-tested on n8n 3.5.8 (inactive import, 13 nodes, no credentials embedded).

## Install (5 minutes)

1. In n8n: Workflows → Import from file → `cost-router-workflow.json`.
2. Open **Settings — edit these**: set your daily cap, your three model IDs, and your provider's per-1M input prices (output is estimated at 4× input; edit the multiplier in the two Code nodes if your provider differs).
3. Open **Call the routed model**: add a Header Auth credential with your API key (`Authorization: Bearer YOUR_KEY`). If your provider isn't OpenAI, change the URL and body shape to match its API.
4. Activate, then POST to the webhook:
   `{"task_type": "summarize", "prompt": "...", "est_output_tokens": 300}`
   Task types: `classify`, `summarize` (cheap) · `write` (standard) · `reason` (premium).
5. You get back the answer plus its receipt. Send enough calls to cross your cap and watch it refuse — that's the point.

## Honest limits

- Spend tracking uses workflow static data (resets if the workflow is re-imported; resets daily by date). For multi-instance or audited accounting, swap the two Code nodes' static-data lines for your database/Sheet.
- Token estimates use ~4 chars/token before the call; receipts reconcile to the provider's reported usage after.
- The cap is per-workflow-instance, not per-API-key. One router per key is the intended shape.
