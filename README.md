# Creasework — Ready-to-Import n8n Workflow Templates

Plug-and-play n8n Cloud and self-hosted workflow JSONs powered by **Creasework's deterministic B2B APIs** (hosted on OVHcloud Canada — zero third-party LLM/AI API calls).

## Workflows Included

| File | Product | Flow | Free Tier | Recurring Plans (2 mo free annual) |
| :--- | :--- | :--- | :--- | :--- |
| `docparse-invoice-to-sheets-fec.json` | **DocParse** | Webhook (`invoice_url`) → `POST /v1/parse/url?format=json` → Format Invoice + DGFiP 18-column French FEC → Google Sheets append → IF low confidence / warnings → Slack `#finance-review` or `#finance-log` | 15 docs/mo | [Starter €29/mo](https://docparse.creasework.com/buy/instant?pack=starter_monthly&ref=n8n) · [Pro €79/mo](https://docparse.creasework.com/buy/instant?pack=pro_monthly&ref=n8n) · [Agency €199/mo](https://docparse.creasework.com/buy/instant?pack=agency_monthly&ref=n8n) |
| `leadlens-new-signup-enrichment.json` | **LeadLens** | Webhook (`email` or `domain`) → skip free mail → `POST /v1/enrich` → Score 0–100 → IF high-intent B2B SaaS → Slack `#sales-alerts` or `#signups` | 25 domains/mo | [Starter €39/mo](https://leadlens.creasework.com/buy/instant?pack=starter_monthly&ref=n8n) · [Pro €99/mo](https://leadlens.creasework.com/buy/instant?pack=pro_monthly&ref=n8n) · [Agency €249/mo](https://leadlens.creasework.com/buy/instant?pack=agency_monthly&ref=n8n) |

*(Sibling workflows for **RegWatch** and **ShipCheck** live in this same directory: `regwatch-competitor-pricing-slack.json` and `shipcheck-post-deploy-audit-alert.json`.)*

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

Need batch enrichment (up to 25 domains/request + formula-safe CSV)? Upgrade to [LeadLens Pro €99/mo](https://leadlens.creasework.com/buy/instant?pack=pro_monthly&ref=n8n) and point the HTTP Request node to `POST https://leadlens.creasework.com/v1/enrich/batch?format=csv`.

## Links & Support
- DocParse Docs: https://docparse.creasework.com/docs · OpenAPI: https://docparse.creasework.com/openapi.json
- LeadLens Docs: https://leadlens.creasework.com/docs · OpenAPI: https://leadlens.creasework.com/openapi.json
- Support: hello@creasework.com · Creasework
