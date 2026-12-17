# Sifkor

On-premise AI infrastructure and data security engineering for European networks.

We work behind the scenes for EU system integrators, MSPs, ERP/CRM integrators (Odoo, Zoho, Bitrix24), and GDPR/NIS2 consultancies whose clients need local AI without sending documents to OpenAI, Google, or cloud proxies.

## What we deploy

- Internal document AI (local LLM/VLM + RAG) with a staff web UI for PDFs, scans, and company knowledge bases on client hardware or a dedicated EU server.
- Local PII and file sanitization that strips personal identifiers, IBANs, tax IDs, and hidden metadata before files or prompts hit a model.
- Shadow AI egress controls to block unauthorized uploads to public AI services, backed by local append-only audit logs.
- Sandboxing, explicit tool allowlists, JSON schema checks, and action logs for internal agents and MCP servers.

## How it runs

Everything ships as hardened Docker containers or standalone Linux binaries. Deployments run on-premise or fully air-gapped — no telemetry, no outbound API calls, no license phone-home. Designed around GDPR (including Art. 9), NIS2 technical controls, and EU AI Act logging.

Reference architectures, hardware sizing tables, and threat models are shared on request under NDA.

## Technical notes

- [Securing MCP Servers & Internal Agents](https://sifkor.eu/notes/mcp-server-guardrails.html)
- [On-Premise Document AI & GDPR Art. 9](https://sifkor.eu/notes/on-premise-document-ai-gdpr.html)
- [Local PII & File Metadata Sanitization](https://sifkor.eu/notes/local-pii-sanitization-before-llm.html)
- [Shadow AI & Egress Controls for NIS2 / EU AI Act](https://sifkor.eu/notes/shadow-ai-egress-controls-nis2.html)

## Contact

- Site & B2B packages: https://sifkor.eu/
- Partners: partners@sifkor.eu
- Security: https://sifkor.eu/.well-known/security.txt
