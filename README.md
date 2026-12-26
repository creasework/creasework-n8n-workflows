# Creasework — Ready-to-Import n8n Workflow Templates

Plug-and-play n8n Cloud and self-hosted workflow JSONs powered by **Creasework's deterministic B2B APIs** (zero third-party LLM/AI API calls). All **7/7** `13868`-compliant **v2/v4** templates (`Shotmint ProofVault v4` + `6` companion `v2` workflows) follow the official n8n sticky-note and node-naming layout (`Sticky Note` overview + `color: 7` stage cards + `Error Trigger` + HTTP Header Auth credentials).

## Workflows Included

| File | Product | Nodes (Func / Stickies) | Flow | Free Tier | Recurring Plans (`FOUNDING20` × 3 mo · 2 mo free annual) |
| :--- | :--- | :---: | :--- | :--- | :--- |
| [`shotmint-multi-url-compliance-vault-rfc3161.json`](shotmint-multi-url-compliance-vault-rfc3161.json) | **Shotmint** | 37 (27 / 10) | Weekly + webhook multi-URL Google Sheets compliance vault: RFC 3161 captures (`freetsa.org`), SHA-256 diffing, Slack + email escalation, weekly digest & Error Trigger | 15/mo | [Starter €12/mo (€15)](https://shotmint.creasework.com/pricing?ref=gh_n8n) · [Pro €31.20/mo (€39)](https://shotmint.creasework.com/pricing?ref=gh_n8n) · [Agency €103.20/mo (€129)](https://shotmint.creasework.com/pricing?ref=gh_n8n) |
| [`regwatch-competitor-pricing-slack.json`](regwatch-competitor-pricing-slack.json) | **RegWatch** | 32 (23 / 9) | Daily + manual watchlist Google Sheets sync → live price extraction & diff history → SHA-256 diff evaluation → Slack alerts, daily digest & Error Trigger | 1 weekly watch + 15 extracts/mo | [Solo €7.20/mo (€9)](https://regwatch.creasework.com/pricing?ref=n8n) · [Starter €23.20/mo (€29)](https://regwatch.creasework.com/pricing?ref=n8n) · [Pro €63.20/mo (€79)](https://regwatch.creasework.com/pricing?ref=n8n) · [Agency €159.20/mo (€199)](https://regwatch.creasework.com/pricing?ref=n8n) |
| [`docparse-invoice-to-sheets-fec.json`](docparse-invoice-to-sheets-fec.json) | **DocParse** | 23 (16 / 7) | Webhook (file upload or `invoice_url`) → `POST /v1/parse` or `/v1/parse/url` → `HT + TVA = TTC` check + French FEC → Google Sheets → Slack `#finance-review` / `#finance-log` & Error Trigger | 15 docs/mo | [Solo €7.20/mo (€9)](https://docparse.creasework.com/pricing?ref=n8n) · [Starter €23.20/mo (€29)](https://docparse.creasework.com/pricing?ref=n8n) · [Pro €63.20/mo (€79)](https://docparse.creasework.com/pricing?ref=n8n) · [Agency €159.20/mo (€199)](https://docparse.creasework.com/pricing?ref=n8n) |
| [`geopulse-weekly-ai-seo-slack.json`](geopulse-weekly-ai-seo-slack.json) | **GeoPulse** | 22 (15 / 7) | Weekly + webhook → `POST /v1/audit` (8 AI bots, `/llms.txt`, JS shell, JSON-LD, WAF) → Google Sheets (`AI_Search_Audits`) → Slack `#seo-alerts` / `#seo-log` & Error Trigger | 15 audits/mo | [Solo €7.20/mo (€9)](https://geopulse.creasework.com/pricing?ref=n8n) · [Starter €23.20/mo (€29)](https://geopulse.creasework.com/pricing?ref=n8n) · [Pro €63.20/mo (€79)](https://geopulse.creasework.com/pricing?ref=n8n) · [Agency €159.20/mo (€199)](https://geopulse.creasework.com/pricing?ref=n8n) |
| [`shipcheck-post-deploy-audit-alert.json`](shipcheck-post-deploy-audit-alert.json) | **ShipCheck** | 21 (14 / 7) | Deploy webhook + daily check → `POST /v1/audit` (6 pillars + SSL expiry) → Google Sheets (`Audit_History`) → Slack + optional Discord alerts & Error Trigger | 15 audits/mo | [Solo €7.20/mo (€9)](https://shipcheck.creasework.com/pricing?ref=n8n) · [Starter €15.20/mo (€19)](https://shipcheck.creasework.com/pricing?ref=n8n) · [Pro €39.20/mo (€49)](https://shipcheck.creasework.com/pricing?ref=n8n) · [Agency €119.20/mo (€149)](https://shipcheck.creasework.com/pricing?ref=n8n) |
| [`leadlens-new-signup-enrichment.json`](leadlens-new-signup-enrichment.json) | **LeadLens** | 21 (14 / 7) | Webhook (`email` or `domain`) → skip free mail → `POST /v1/enrich` (56 tech signatures, MX/SPF/DMARC, role emails) → Score 0–100 → Google Sheets (`Enriched_Leads`) → Slack `#sales-alerts` / `#signups` & Error Trigger | 25 domains/mo | [Solo €7.20/mo (€9)](https://leadlens.creasework.com/pricing?ref=n8n) · [Starter €31.20/mo (€39)](https://leadlens.creasework.com/pricing?ref=n8n) · [Pro €79.20/mo (€99)](https://leadlens.creasework.com/pricing?ref=n8n) · [Agency €199.20/mo (€249)](https://leadlens.creasework.com/pricing?ref=n8n) |
| [`vatproof-new-customer-kyb-slack.json`](vatproof-new-customer-kyb-slack.json) | **VatProof** | 21 (14 / 7) | Webhook (`vat`, `siret`, `iban`) → `POST /v1/kyb` (EU VIES with `valid: null` handling, INSEE, IBAN/BIC, optional RFC 3161) → Google Sheets (`KYB_Checks`) → Slack `#compliance-alerts` / `#compliance-log` & Error Trigger | 25 checks/mo | [Solo €7.20/mo (€9)](https://vatproof.creasework.com/pricing?ref=n8n) · [Starter €31.20/mo (€39)](https://vatproof.creasework.com/pricing?ref=n8n) · [Pro €79.20/mo (€99)](https://vatproof.creasework.com/pricing?ref=n8n) · [Agency €199.20/mo (€249)](https://vatproof.creasework.com/pricing?ref=n8n) |

> **Founding Member rate:** **20% off your first 3 months auto-applied at checkout** (`FOUNDING20`) across all 7 individual products above. Also available as **[Builder Pass €23.20/mo](https://creasework.com/pricing/)** *(reg. €29/mo — **all 7/7 API keys provisioned instantly on redirect**: 6 Solo + Shotmint Starter 3,000 cr/mo, 83 MCP tools)* and **[All-Access Agency Pass €159.20/mo](https://creasework.com/pricing/)** *(reg. €199/mo)*. **Glama:** `8/8` indexed (`7/7` Healthy `100%` uptime — `Shotmint 1.6.1` `streamable-http`-only Grade `B`, `6` companions Grade `A`).
>
> *Timestamp note:* RFC 3161 timestamps in Shotmint, RegWatch, and VatProof are issued via `freetsa.org` as independent technical proof only — not a notary, bailiff, or eIDAS-qualified legal timestamp. EU VIES can return `valid: null` when a national register is temporarily unavailable; the VatProof workflow routes those checks for manual review instead of marking them invalid.

## Live RegWatch Pricing Tracker (RSS 2.0 & JSON API)

Subscribe directly to live, deterministic SaaS pricing-page snapshots from n8n (**RSS Read** or **HTTP Request** node, no API key required):

- **Tracker index:** `https://regwatch.creasework.com/tracker`
- **RSS 2.0 feed:** `https://regwatch.creasework.com/tracker/feed.xml`
- **Per-vendor JSON API:** `https://regwatch.creasework.com/track/<slug>.json` (example: `https://regwatch.creasework.com/track/digitalocean-pricing.json`)

Each JSON endpoint returns the latest deterministic snapshot (`ok`, `slug`, `name`, `category`, `pricing_url`, `last_status`, `http_status`, `price_count`, `word_count`, `sha256`, `checked_at`) — ideal for diffing competitor pricing in n8n without calling an LLM. To monitor your own custom URLs daily across all 7 Creasework APIs, see [**Builder Pass €23.20/mo**](https://creasework.com/pricing/) *(reg. €29/mo, `FOUNDING20` × 3 mo, **7/7 instant API keys**)* or [RegWatch Solo €7.20/mo](https://regwatch.creasework.com/pricing?ref=n8n).

## 60-Second Import Guide

1. In n8n, open **Workflows → Add workflow → Import from file** and select the `.json` template.
2. Mint a free API key (no signup, no credit card):
   ```bash
   curl -X POST https://docparse.creasework.com/v1/keys/free
   curl -X POST https://geopulse.creasework.com/v1/keys/free
   curl -X POST https://leadlens.creasework.com/v1/keys/free
   curl -X POST https://vatproof.creasework.com/v1/keys/free
   curl -X POST https://regwatch.creasework.com/v1/keys/free
   curl -X POST https://shipcheck.creasework.com/v1/keys/free
   ```
3. Create an **HTTP Header Auth** credential in n8n with header name `X-API-Key` and your minted key, and assign it to the workflow's Creasework HTTP Request node(s) (no environment-variable access required).
4. Connect your **Google Sheets** and **Slack** credentials (plus **SMTP** for Shotmint if desired), create the tab named in the overview sticky, replace `REPLACE_WITH_GOOGLE_SHEET_ID`, run a test execution, and activate.

## Sample Webhook Test Payloads

### DocParse (`POST /webhook/docparse-invoice`)
```json
{
  "invoice_url": "https://example.com/invoice.pdf"
}
```
Also accepts multipart `file` binary uploads. Failed parses automatically refund the credit.

### GeoPulse (`POST /webhook/geopulse-ai-audit`)
```json
{
  "url": "https://example.com",
  "score_threshold": 80
}
```

### LeadLens (`POST /webhook/leadlens-signup`)
```json
{
  "email": "ops@stripe.com"
}
```
You can also pass `{"domain": "linear.app"}`. Personal free-mail domains are skipped before calling the API, and LeadLens returns generic role addresses only.

### VatProof (`POST /webhook/vatproof-kyb`)
```json
{
  "vat": "FR23334175221",
  "siret": "33417522101010",
  "iban": "FR7630006000011234567890189",
  "bic": "AGRIFRPP"
}
```

## Docs & OpenAPI Links
- Shotmint: https://shotmint.creasework.com/docs · ProofVault: https://shotmint.creasework.com/proofvault
- DocParse: https://docparse.creasework.com/docs · OpenAPI: https://docparse.creasework.com/openapi.json
- GeoPulse: https://geopulse.creasework.com/docs · OpenAPI: https://geopulse.creasework.com/openapi.json
- LeadLens: https://leadlens.creasework.com/docs · OpenAPI: https://leadlens.creasework.com/openapi.json
- RegWatch: https://regwatch.creasework.com/docs · OpenAPI: https://regwatch.creasework.com/openapi.json · Tracker: https://regwatch.creasework.com/tracker · RSS: https://regwatch.creasework.com/tracker/feed.xml
- ShipCheck: https://shipcheck.creasework.com/docs · OpenAPI: https://shipcheck.creasework.com/openapi.json
- VatProof: https://vatproof.creasework.com/docs · OpenAPI: https://vatproof.creasework.com/openapi.json · France 2026 Readiness: https://vatproof.creasework.com/france-2026-readiness *(NOT a certified PDP)*
- Suite Pricing & Passes: https://creasework.com/pricing/ · Free README SVG Badges: https://creasework.com/badges/
- Support: hello@creasework.com · Creasework
