---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 15
api_specs:
- filename: hedgr-app-health-api-openapi.yml
  format: yaml
  label: HEDGR Health API
  slug: hedgr-app-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hedgr-app/openapi/hedgr-app-health-api-openapi.yml
- filename: hedgr-app-mcp-api-openapi.yml
  format: yaml
  label: HEDGR MCP API
  slug: hedgr-app-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hedgr-app/openapi/hedgr-app-mcp-api-openapi.yml
- filename: hedgr-app-oauth-discovery-api-openapi.yml
  format: yaml
  label: HEDGR OAuth discovery API
  slug: hedgr-app-oauth-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hedgr-app/openapi/hedgr-app-oauth-discovery-api-openapi.yml
- filename: hedgr-app-partner-api-api-openapi.yml
  format: yaml
  label: HEDGR Partner API
  slug: hedgr-app-partner-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hedgr-app/openapi/hedgr-app-partner-api-api-openapi.yml
- filename: hedgr-app-rates-api-openapi.yml
  format: yaml
  label: HEDGR Rates API
  slug: hedgr-app-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hedgr-app/openapi/hedgr-app-rates-api-openapi.yml
consequence_counts:
  physical: 1
  read: 15
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: HEDGR Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/partner/v1/webhook/test
operation_count: 21
overview: 'HEDGR exposes 21 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read, 5 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: HEDGR
provider_slug: hedgr-app
slug: hedgr-app-agentic-access
source_filename: hedgr-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/hedgr-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 15\n    acting: 6\n  by_consequence:\n    read: 15\n    write: 5\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/health\n  method: get\n  operationId: getApiHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - fx:read\n- path: /api/rates/public\n  method: get\n  operationId: getPublicRates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  \    scope:\n    - fx:read\n- path: /.well-known/oauth-protected-resource\n  method: get\n  operationId: getOAuthProtectedResourceMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - fx:read\n- path: /.well-known/oauth-authorization-server\n  method: get\n  operationId: getOAuthAuthorizationServerMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - fx:read\n- path: /.well-known/mcp\n  method: get\n  operationId: getWellKnownMcp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - fx:read\n- path: /.well-known/mcp/server-card.json\n  method: get\n  operationId: getMcpServerCard\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - fx:read\n- path: /.well-known/api-catalog\n  method: get\n  operationId: getApiCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - fx:read\n- path: /mcp\n  method: get\n  operationId: getMcpDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - fx:read\n- path: /mcp\n  method: post\n  operationId: callMcpTool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - fx:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/partner/v1/me\n  method: get\n\
  \  operationId: partnerMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/partner/v1/clients\n  method: get\n  operationId: partnerListClients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/partner/v1/clients/{clientId}\n  method: get\n  operationId: partnerGetClient\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/partner/v1/clients/{clientId}/limits\n  method: get\n  operationId: partnerGetLimits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/partner/v1/clients/{clientId}/deals\n  method: get\n  operationId: partnerListDeals\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/partner/v1/clients/{clientId}/deals\n  method: post\n  operationId: partnerCreateDeal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/partner/v1/clients/{clientId}/deals/{dealId}/cancel\n  method: post\n  operationId: partnerCancelDeal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/partner/v1/webhook\n  method: get\n  operationId: partnerGetWebhook\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/partner/v1/webhook\n  method: put\n  operationId: partnerSetWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/partner/v1/webhook\n  method: delete\n  operationId: partnerDeleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/partner/v1/webhook/test\n  method: post\n  operationId: partnerTestWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/partner/v1/webhook/events\n  method: get\n  operationId: partnerListEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/hedgr-app/agentic-access/hedgr-app-agentic-access.yml
summary_line: 21 operations · 6 acting
tags:
- Finance
- Artificial Intelligence
- Foreign Exchange
- Small Business
- Accounting
- Platform
---
