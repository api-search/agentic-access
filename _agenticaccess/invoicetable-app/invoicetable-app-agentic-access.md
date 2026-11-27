---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 3
api_specs:
- filename: invoicetable-app-checkout-api-openapi.yml
  format: yaml
  label: Invoice Table Checkout API
  slug: invoicetable-app-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicetable-app/openapi/invoicetable-app-checkout-api-openapi.yml
- filename: invoicetable-app-checkout-links-api-openapi.yml
  format: yaml
  label: Invoice Table Checkout Links API
  slug: invoicetable-app-checkout-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicetable-app/openapi/invoicetable-app-checkout-links-api-openapi.yml
- filename: invoicetable-app-entitlement-api-openapi.yml
  format: yaml
  label: Invoice Table Entitlement API
  slug: invoicetable-app-entitlement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicetable-app/openapi/invoicetable-app-entitlement-api-openapi.yml
- filename: invoicetable-app-mcp-api-openapi.yml
  format: yaml
  label: Invoice Table MCP API
  slug: invoicetable-app-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicetable-app/openapi/invoicetable-app-mcp-api-openapi.yml
- filename: invoicetable-app-support-api-openapi.yml
  format: yaml
  label: Invoice Table Support API
  slug: invoicetable-app-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicetable-app/openapi/invoicetable-app-support-api-openapi.yml
- filename: invoicetable-app-usage-api-openapi.yml
  format: yaml
  label: Invoice Table Usage API
  slug: invoicetable-app-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicetable-app/openapi/invoicetable-app-usage-api-openapi.yml
consequence_counts:
  physical: 2
  read: 3
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Invoice Table Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/mcp
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/support
operation_count: 6
overview: 'Invoice Table exposes 6 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read, 1 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Invoice Table
provider_slug: invoicetable-app
slug: invoicetable-app-agentic-access
source_filename: invoicetable-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/invoicetable-app-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 3\n    acting: 3\n  by_consequence:\n    read: 3\n    write: 1\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/checkout-links\n  method: get\n  operationId: getCheckoutLinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/entitlement\n  method: get\n  operationId: getEntitlement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/checkout/activate\n  method: get\n  operationId: activateCheckout\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/usage\n  method: post\n  operationId: recordDocumentUsage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/support\n  method: post\n  operationId: submitSupportRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp\n  method:\
  \ post\n  operationId: callInvoiceTableMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/invoicetable-app/agentic-access/invoicetable-app-agentic-access.yml
summary_line: 6 operations · 3 acting
tags:
- Finance
- Bookkeeping
- Invoices
- Data Extraction
- Software-as-a-Service
- Company
---
