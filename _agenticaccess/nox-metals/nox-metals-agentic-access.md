---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 10
api_specs:
- filename: nox-metals-health-api-openapi.yml
  format: yaml
  label: Nox Metals Health API
  slug: nox-metals-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nox-metals/openapi/nox-metals-health-api-openapi.yml
- filename: nox-metals-materials-api-openapi.yml
  format: yaml
  label: Nox Metals Materials API
  slug: nox-metals-materials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nox-metals/openapi/nox-metals-materials-api-openapi.yml
- filename: nox-metals-noxdrops-api-openapi.yml
  format: yaml
  label: Nox Metals Nox Drops API
  slug: nox-metals-noxdrops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nox-metals/openapi/nox-metals-noxdrops-api-openapi.yml
- filename: nox-metals-orders-api-openapi.yml
  format: yaml
  label: Nox Metals Orders API
  slug: nox-metals-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nox-metals/openapi/nox-metals-orders-api-openapi.yml
- filename: nox-metals-prices-api-openapi.yml
  format: yaml
  label: Nox Metals Prices API
  slug: nox-metals-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nox-metals/openapi/nox-metals-prices-api-openapi.yml
- filename: nox-metals-rfqs-api-openapi.yml
  format: yaml
  label: Nox Metals RFQs API
  slug: nox-metals-rfqs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nox-metals/openapi/nox-metals-rfqs-api-openapi.yml
- filename: nox-metals-webhooks-api-openapi.yml
  format: yaml
  label: Nox Metals Webhooks API
  slug: nox-metals-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nox-metals/openapi/nox-metals-webhooks-api-openapi.yml
consequence_counts:
  physical: 3
  read: 10
  safety-critical: 1
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Nox Metals Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/webhooks/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/drops/quotes
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/rfqs/{id}/purchase
operation_count: 17
overview: 'Nox Metals exposes 17 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 3 write, 3 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Nox Metals
provider_slug: nox-metals
slug: nox-metals-agentic-access
source_filename: nox-metals-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/nox-metals-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 10\n    acting: 7\n  by_consequence:\n    read: 10\n    physical: 3\n    write: 3\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v1/orders\n  method: get\n  operationId: OrdersController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orders\n  method: post\n  operationId: OrderPlacementController_place\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orders/{id}\n  method: get\n  operationId: OrdersController_getOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/materials\n  method: get\n  operationId: MaterialsController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rfqs\n  method: get\n  operationId: RfqController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rfqs\n  method: post\n  operationId: RfqController_create\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/rfqs/item\n  method: post\n  operationId: RfqController_createItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/rfqs/{id}\n  method: get\n  operationId: RfqController_getOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rfqs/{id}/purchase\n  method: post\n  operationId: RfqController_purchaseRfq\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/drops/quotes\n  method: post\n  operationId: DropQuotesController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/drops\n  method: get\n  operationId: DropsController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/drops/{id}\n  method: get\n  operationId: DropsController_getOne\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/prices\n  method: post\n  operationId: PricesController_lookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks\n  method: post\n  operationId: WebhooksController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks\n  method: get\n  operationId: WebhooksController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/{id}\n  method: delete\n  operationId: WebhooksController_revoke\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/health\n  method: get\n  operationId: HealthController_check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/nox-metals/agentic-access/nox-metals-agentic-access.yml
summary_line: 17 operations · 7 acting · 1 human-in-the-loop
tags:
- Company
- Aluminum
- Metals Supplier
- Cut-to-Size Metal
- Industrial Materials
- Manufacturing
- Fabrication
- Supply Chain
---
