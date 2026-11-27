---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 10
api_specs:
- filename: servghost-agent-api-account-api-openapi.yml
  format: yaml
  label: ServGhost Agent API Account API
  slug: servghost-agent-api-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/servghost-agent-api/openapi/servghost-agent-api-account-api-openapi.yml
- filename: servghost-agent-api-catalog-api-openapi.yml
  format: yaml
  label: ServGhost Agent API Catalog API
  slug: servghost-agent-api-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/servghost-agent-api/openapi/servghost-agent-api-catalog-api-openapi.yml
- filename: servghost-agent-api-domains-api-openapi.yml
  format: yaml
  label: ServGhost Agent API Domains API
  slug: servghost-agent-api-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/servghost-agent-api/openapi/servghost-agent-api-domains-api-openapi.yml
- filename: servghost-agent-api-locations-api-openapi.yml
  format: yaml
  label: ServGhost Agent API Locations API
  slug: servghost-agent-api-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/servghost-agent-api/openapi/servghost-agent-api-locations-api-openapi.yml
- filename: servghost-agent-api-orders-api-openapi.yml
  format: yaml
  label: ServGhost Agent API Orders API
  slug: servghost-agent-api-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/servghost-agent-api/openapi/servghost-agent-api-orders-api-openapi.yml
- filename: servghost-agent-api-quote-api-openapi.yml
  format: yaml
  label: ServGhost Agent API Quote API
  slug: servghost-agent-api-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/servghost-agent-api/openapi/servghost-agent-api-quote-api-openapi.yml
- filename: servghost-agent-api-servers-api-openapi.yml
  format: yaml
  label: ServGhost Agent API Servers API
  slug: servghost-agent-api-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/servghost-agent-api/openapi/servghost-agent-api-servers-api-openapi.yml
- filename: servghost-agent-api-servghost-agent-api-api-openapi.yml
  format: yaml
  label: ServGhost Agent API ServGhost Agent API
  slug: servghost-agent-api-servghost-agent-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/servghost-agent-api/openapi/servghost-agent-api-servghost-agent-api-api-openapi.yml
- filename: servghost-agent-api-top-up-api-openapi.yml
  format: yaml
  label: ServGhost Agent API Top Up API
  slug: servghost-agent-api-top-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/servghost-agent-api/openapi/servghost-agent-api-top-up-api-openapi.yml
consequence_counts:
  physical: 1
  read: 10
  safety-critical: 1
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: ServGhost Agent API Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/servers/{id}/action
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/orders
operation_count: 14
overview: 'ServGhost Agent API exposes 14 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 2 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ServGhost Agent API
provider_slug: servghost-agent-api
slug: servghost-agent-api-agentic-access
source_filename: servghost-agent-api-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/servghost-agent-api-account-api-openapi.yml, openapi/servghost-agent-api-catalog-api-openapi.yml,\n  openapi/servghost-agent-api-domains-api-openapi.yml, openapi/servghost-agent-api-locations-api-openapi.yml,\n  openapi/servghost-agent-api-orders-api-openapi.yml, openapi/servghost-agent-api-quote-api-openapi.yml,\n  openapi/servghost-agent-api-servers-api-openapi.yml, openapi/servghost-agent-api-servghost-agent-api-api-openapi.yml,\n  openapi/servghost-agent-api-top-up-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    acting: 4\n    connected: 10\n  by_consequence:\n    write: 2\n    read: 10\n    physical: 1\n    safety-critical: 1\n  human_in_the_loop_required:\
  \ 1\noperations:\n- path: /api/v1/account\n  method: post\n  operationId: postApiV1Account\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/account\n  method: get\n  operationId: getApiV1Account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/catalog\n  method: get\n  operationId: getApiV1Catalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/domains/check\n  method: get\n  operationId: getApiV1DomainsCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /api/v1/locations\n  method: get\n  operationId: getApiV1Locations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orders\n  method: post\n  operationId: postApiV1Orders\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orders/{id}\n  method: get\n  operationId: getApiV1OrdersById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/quote\n  method: post\n  operationId: postApiV1Quote\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/servers/{id}\n  method: get\n  operationId: getApiV1ServersById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/servers/{id}/action\n  method: post\n  operationId: postApiV1ServersByIdAction\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/\n  method: get\n  operationId: getApiV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/topup/bonus\n  method: get\n  operationId: getApiV1TopupBonus\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/topup\n  method: post\n  operationId: postApiV1Topup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/topup/{id}\n  method: get\n  operationId: getApiV1TopupById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/servghost-agent-api/agentic-access/servghost-agent-api-agentic-access.yml
summary_line: 14 operations · 4 acting · 1 human-in-the-loop
tags:
- Cloud Infrastructure
- VPS hosting
- Dedicated Servers
- GPU Compute
- AI Compute
- Domain Registration
- Privacy
- anonymous hosting
- offshore hosting
- Crypto Payments
- Agent-Native
- MCP
- x402
---
