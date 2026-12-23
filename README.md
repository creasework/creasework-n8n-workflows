# Creasework — Ready-to-Import n8n Workflow Templates

Plug-and-play n8n Cloud and self-hosted workflow JSONs powered by **Creasework's deterministic B2B APIs** (hosted on OVHcloud Canada — zero third-party LLM/AI API calls).

## Workflows Included

| File | Product | Flow | Free Tier | Recurring Plans (`FOUNDING20` × 3 mo · 2 mo free annual) |
| :--- | :--- | :--- | :--- | :--- |
| **Shotmint ProofVault** | [`shotmint-multi-url-compliance-vault-rfc3161.json`](shotmint-multi-url-compliance-vault-rfc3161.json) | 27-node multi-URL Google Sheets compliance vault: RFC 3161 captures, SHA-256 change detection, Slack + email escalation, weekly digest & Error Trigger | 15/mo | [Starter €12/mo (€15)](https://shotmint.creasework.com/pricing?ref=gh_n8n) · [Pro €31.20/mo (€39)](https://shotmint.creasework.com/pricing?ref=gh_n8n) · [Agency €103.20/mo (€129)](https://shotmint.creasework.com/pricing?ref=gh_n8n) |
| `docparse-invoice-to-sheets-fec.json` | **DocParse** | Webhook (`invoice_url`) → `POST /v1/parse/url?format=json` → Format Invoice + DGFiP 18-column French FEC → Google Sheets append → IF low confidence / warnings → Slack `#finance-review` or `#finance-log` | 15 docs/mo | [Solo €7.20/mo (€9)](https://docparse.creasework.com/pricing?ref=n8n) · [Starter €23.20/mo (€29)](https://docparse.creasework.com/pricing?ref=n8n) · [Pro €63.20/mo (€79)](https://docparse.creasework.com/pricing?ref=n8n) · [Agency €159.20/mo (€199)](https://docparse.creasework.com/pricing?ref=n8n) |
| `leadlens-new-signup-enrichment.json` | **LeadLens** | Webhook (`email` or `domain`) → skip free mail → `POST /v1/enrich` → Score 0–100 → IF high-intent B2B SaaS → Slack `#sales-alerts` or `#signups` | 25 domains/mo | [Solo €7.20/mo (€9)](https://leadlens.creasework.com/pricing?ref=n8n) · [Starter €31.20/mo (€39)](https://leadlens.creasework.com/pricing?ref=n8n) · [Pro €79.20/mo (€99)](https://leadlens.creasework.com/pricing?ref=n8n) · [Agency €199.20/mo (€249)](https://leadlens.creasework.com/pricing?ref=n8n) |
| `regwatch-competitor-pricing-slack.json` | **RegWatch** | Daily schedule → `GET /v1/watches/:id/diffs` → IF changed → `POST /v1/extract` → Slack Block Kit `$old → $new` + RFC 3161 proof alert | 1 weekly watch + 15 extracts/mo | [Solo €7.20/mo (€9)](https://regwatch.creasework.com/pricing?ref=n8n) · [Starter €23.20/mo (€29)](https://regwatch.creasework.com/pricing?ref=n8n) · [Pro €63.20/mo (€79)](https://regwatch.creasework.com/pricing?ref=n8n) · [Agency €159.20/mo (€199)](https://regwatch.creasework.com/pricing?ref=n8n) |
| `shipcheck-post-deploy-audit-alert.json` | **ShipCheck** | Deploy webhook → `POST /v1/audit` → IF `critical_count > 0` or `score < 80` → Slack/Discord incident alert + `/report/:id` | 15 audits/mo | [Solo €7.20/mo (€9)](https://shipcheck.creasework.com/pricing?ref=n8n) · [Starter €15.20/mo (€19)](https://shipcheck.creasework.com/pricing?ref=n8n) · [Pro €39.20/mo (€49)](https://shipcheck.creasework.com/pricing?ref=n8n) · [Agency €119.20/mo (€149)](https://shipcheck.creasework.com/pricing?ref=n8n) |
| `geopulse-weekly-ai-seo-slack.json` | **GeoPulse** | Weekly schedule → `POST /v1/audit` → IF AI bot blocked, `!llms_txt_exists` or `score < 80` → Slack Block Kit alert + `/report/:id` | 15 audits/mo | [Solo €7.20/mo (€9)](https://geopulse.creasework.com/pricing?ref=n8n) · [Starter €23.20/mo (€29)](https://geopulse.creasework.com/pricing?ref=n8n) · [Pro €63.20/mo (€79)](https://geopulse.creasework.com/pricing?ref=n8n) · [Agency €159.20/mo (€199)](https://geopulse.creasework.com/pricing?ref=n8n) |
| `vatproof-new-customer-kyb-slack.json` | **VatProof** | Webhook (`vat`, `siret`, `iban`) → `POST /v1/kyb` (`rfc3161: true`) → IF invalid or ceased → Slack `#compliance-alerts` vs `#compliance-log` | 25 checks/mo | [Solo €7.20/mo (€9)](https://vatproof.creasework.com/pricing?ref=n8n) · [Starter €31.20/mo (€39)](https://vatproof.creasework.com/pricing?ref=n8n) · [Pro €79.20/mo (€99)](https://vatproof.creasework.com/pricing?ref=n8n) · [Agency €199.20/mo (€249)](https://vatproof.creasework.com/pricing?ref=n8n) |

> **Founding Member rate:** **20% off your first 3 months auto-applied at checkout** (`FOUNDING20`) across all 7 individual products above. Also available on **[RapidAPI Marketplace (8 Public APIs)](https://rapidapi.com/team/creasework-creasework-default)** and the **[All-Access Agency Pass (€199/mo)](https://creasework.com/#agency-pass)**.

## 60-Second Import Guide

1. In n8n, open **Workflows → Add workflow → Import from file** and select the `.json` template.
2. Mint a free API key (no signup, no credit card):
   ```bash
   # DocParse (15 invoices/month free)
   curl -X POST https://docparse.creasework.com/v1/keys/free

   # LeadLens (25 domains/month free)
   curl -X POST https://leadlens.creasework.com/v1/keys/free
   ```
3. Set the matching environment variable in n8n (or paste the key into the `X-API-Key` header of the HTTP Request node):
   - `DOCPARSE_API_KEY` (`dp_...`)
   - `LEADLENS_API_KEY` (`ll_...`)
   - `REGWATCH_API_KEY` / `SHIPCHECK_API_KEY` / `GEOPULSE_API_KEY` / `VATPROOF_API_KEY`
   - `SLACK_WEBHOOK_URL` (and optional `DISCORD_WEBHOOK_URL` for ShipCheck)
4. Attach your **Google Sheets** / **Slack** credentials in n8n, replace `REPLACE_WITH_GOOGLE_SHEET_ID` (for DocParse), and activate the workflow.

## Test Payloads

### DocParse (`POST /webhook/docparse-invoice`)
```json
{
  "invoice_url": "https://example.com/invoice.pdf"
}
```
Failed parses automatically refund the credit. Extracted fields map straight into `data.*` plus DGFiP 18-column French FEC (`fec`).

### LeadLens (`POST /webhook/leadlens-signup`)
```json
{
  "email": "ops@stripe.com"
}
```
You can also pass `{"domain": "linear.app"}`. Personal email addresses are filtered out for GDPR hygiene — only generic company role emails (`hello@`, `sales@`, `support@`, etc.) are returned.

Need batch enrichment (up to 25 domains/request + formula-safe CSV)? Upgrade to [LeadLens Pro €79.20/mo (reg. €99)](https://leadlens.creasework.com/pricing?ref=n8n) and point the HTTP Request node to `POST https://leadlens.creasework.com/v1/enrich/batch?format=csv`.

## Links & Support
- DocParse Docs: https://docparse.creasework.com/docs · OpenAPI: https://docparse.creasework.com/openapi.json
- LeadLens Docs: https://leadlens.creasework.com/docs · OpenAPI: https://leadlens.creasework.com/openapi.json
- Support: hello@creasework.com · Creasework
