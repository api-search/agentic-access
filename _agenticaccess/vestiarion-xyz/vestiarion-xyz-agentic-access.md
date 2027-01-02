---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 14
api_specs:
- filename: vestiarion-xyz-counterparties-api-openapi.yml
  format: yaml
  label: Vestiarion Counterparties API
  slug: vestiarion-xyz-counterparties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vestiarion-xyz/openapi/vestiarion-xyz-counterparties-api-openapi.yml
- filename: vestiarion-xyz-evidence-api-openapi.yml
  format: yaml
  label: Vestiarion Evidence API
  slug: vestiarion-xyz-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vestiarion-xyz/openapi/vestiarion-xyz-evidence-api-openapi.yml
- filename: vestiarion-xyz-insights-api-openapi.yml
  format: yaml
  label: Vestiarion Insights API
  slug: vestiarion-xyz-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vestiarion-xyz/openapi/vestiarion-xyz-insights-api-openapi.yml
- filename: vestiarion-xyz-ledger-api-openapi.yml
  format: yaml
  label: Vestiarion Ledger API
  slug: vestiarion-xyz-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vestiarion-xyz/openapi/vestiarion-xyz-ledger-api-openapi.yml
- filename: vestiarion-xyz-milestones-api-openapi.yml
  format: yaml
  label: Vestiarion Milestones API
  slug: vestiarion-xyz-milestones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vestiarion-xyz/openapi/vestiarion-xyz-milestones-api-openapi.yml
- filename: vestiarion-xyz-payables-and-receivables-api-openapi.yml
  format: yaml
  label: Vestiarion Payables and receivables API
  slug: vestiarion-xyz-payables-and-receivables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vestiarion-xyz/openapi/vestiarion-xyz-payables-and-receivables-api-openapi.yml
- filename: vestiarion-xyz-treasury-api-openapi.yml
  format: yaml
  label: Vestiarion Treasury API
  slug: vestiarion-xyz-treasury-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vestiarion-xyz/openapi/vestiarion-xyz-treasury-api-openapi.yml
- filename: vestiarion-xyz-workspace-api-openapi.yml
  format: yaml
  label: Vestiarion Workspace API
  slug: vestiarion-xyz-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vestiarion-xyz/openapi/vestiarion-xyz-workspace-api-openapi.yml
consequence_counts:
  physical: 1
  read: 14
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Vestiarion Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/invoices
operation_count: 18
overview: 'Vestiarion exposes 18 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read, 3 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Vestiarion
provider_slug: vestiarion-xyz
slug: vestiarion-xyz-agentic-access
source_filename: vestiarion-xyz-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/vestiarion-xyz-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    connected: 14\n    acting: 4\n  by_consequence:\n    read: 14\n    physical: 1\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/status\n  method: get\n  operationId: get-status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ledger\n  method: get\n  operationId: list-ledger-entries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ledger/verify\n\
  \  method: get\n  operationId: verify-ledger\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/invoices\n  method: get\n  operationId: list-invoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/invoices\n  method: post\n  operationId: create-invoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/counterparties\n  method: get\n  operationId: list-counterparties\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/counterparties\n  method: post\n  operationId: create-counterparty\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/counterparties/{id}\n  method: get\n  operationId: get-counterparty\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/payee-links\n  method: post\n  operationId: create-payee-link\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/milestones\n\
  \  method: get\n  operationId: list-milestones\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/milestones\n  method: post\n  operationId: create-milestone\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/treasury\n  method: get\n  operationId: get-treasury\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/insights\n  method: get\n  operationId: get-insights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/invoices/{id}/evidence\n\
  \  method: get\n  operationId: get-invoice-evidence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/milestones/{id}/evidence\n  method: get\n  operationId: get-milestone-evidence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/invoices/{id}/receipt\n  method: get\n  operationId: get-invoice-receipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/payee-lock/evidence\n  method: get\n  operationId: get-payee-lock-evidence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/close-packs/{month}\n  method: get\n  operationId: get-close-pack\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/vestiarion-xyz/agentic-access/vestiarion-xyz-agentic-access.yml
summary_line: 18 operations · 4 acting
tags:
- Payments
- AI Agents
- USDC
- Small Business
- Crypto Payments
---
