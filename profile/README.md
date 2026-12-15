# Sifkor

Turnkey on-premise AI infrastructure, local LLM/VLM document pipelines, PII sanitization, and egress controls for European networks.

We operate as a back-office engineering partner for EU system integrators, MSPs, ERP/CRM integrators (Odoo, Zoho, Bitrix24), and GDPR/NIS2 consultancies.

## Core Deliverables

- **Private Document AI (On-Premise LLM/VLM + RAG):** Internal staff web UI for PDFs, scans, and knowledge bases on client hardware or a dedicated EU server.
- **PII & File Sanitization Gateway:** Local stripping of personal identifiers, IBANs, tax IDs, and hidden file metadata before prompts or files reach a model.
- **Shadow AI & Egress Controls:** Network-level inspection and policy enforcement blocking unauthorized uploads to public AI tools, with local append-only audit logs.
- **Agent & MCP Guardrails:** Sandboxed execution, explicit tool allowlists, JSON schema validation, and action logging for internal agents and MCP servers.

## Deployment Constraints

- **Runtime:** Hardened Docker containers or standalone Linux binaries. Air-gap capable.
- **Telemetry:** None. No external AI APIs, cloud proxies, or license phone-home.
- **Compliance:** Engineered for GDPR data minimization (incl. Art. 9), NIS2 technical controls, and EU AI Act audit logging.
- **Documentation:** Reference architectures, hardware sizing matrices, and threat models are provided on request under NDA.

## Links

- Website & B2B Packages: https://sifkor.eu/
- Partner Inquiries: partners@sifkor.eu
- Security Policy: https://sifkor.eu/.well-known/security.txt
