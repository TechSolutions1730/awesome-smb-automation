# Awesome SMB automation

A short, curated list of open-source tools and docs for automating a small or mid-sized business. Picked for being practical, self-hostable where possible, and well maintained.

Maintained by [Tech Solutions](https://tech-solutions.co). Suggestions welcome: open an issue or pull request.

## Workflow automation

- [n8n](https://github.com/n8n-io/n8n): visual workflow automation you can self-host. [Docs](https://docs.n8n.io)
- [Activepieces](https://github.com/activepieces/activepieces): open-source no-code automation.
- [Huginn](https://github.com/huginn/huginn): agents that watch the web and act on your behalf.
- [Robot Framework](https://github.com/robotframework/robotframework): generic automation and RPA-style testing framework.
- [NeoMundi n8n connector](https://github.com/neomundi-io/n8n-nodes-neomundi): compare recorded steps across two runs to see where an automation’s reported token usage changed. [Importable workflow](https://github.com/neomundi-io/n8n-nodes-neomundi/blob/f6fb7e6b9d3621b271d114a2583435dce0dba342/examples/02_mission_passes.json)

## ERP, accounting and inventory

- [ERPNext](https://github.com/frappe/erpnext): full open-source ERP.
- [Odoo](https://github.com/odoo/odoo): modular business apps.

## Messaging and customer support

- [WhatsApp Cloud API docs](https://developers.facebook.com/docs/whatsapp/cloud-api): the official API for WhatsApp business messaging.
- [Chatwoot](https://github.com/chatwoot/chatwoot): shared inbox for customer conversations.

## Data, dashboards and databases

- [Metabase](https://github.com/metabase/metabase): dashboards and questions on your own database.
- [Apache Superset](https://github.com/apache/superset): data exploration and dashboards.
- [NocoDB](https://github.com/nocodb/nocodb): turn a database into a spreadsheet-style interface.

## E-commerce

- [Medusa](https://github.com/medusajs/medusa): open-source commerce engine.

## Fleet and GPS

- [Traccar](https://github.com/traccar/traccar): open-source GPS tracking server.
- [Teltonika Wiki](https://wiki.teltonika-gps.com): protocol and device documentation for Teltonika trackers.

## Rules of thumb

1. Automate a process you already understand and do by hand. Do not automate a mess.
2. Start with one workflow that saves a few hours a week.
3. Keep a person approving anything that touches money, customers or compliance.
4. Log what the automation did, so mistakes can be traced and fixed.

## Related

- [n8n workflow templates](https://github.com/TechSolutions1730/n8n-workflow-templates)
- [POS and ERP architecture notes](https://github.com/TechSolutions1730/pos-erp-architecture)
- [Fleet tracking integration notes](https://github.com/TechSolutions1730/fleet-tracking-integration-notes)
- [WhatsApp AI ordering blueprint](https://github.com/TechSolutions1730/whatsapp-ai-ordering-blueprint)
