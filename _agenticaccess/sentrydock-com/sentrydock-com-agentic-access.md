---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 10
api_specs:
- filename: sentrydock-com-account-api-openapi.yml
  format: yaml
  label: SentryDock Account API
  slug: sentrydock-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentrydock-com/openapi/sentrydock-com-account-api-openapi.yml
- filename: sentrydock-com-alerts-api-openapi.yml
  format: yaml
  label: SentryDock Alerts API
  slug: sentrydock-com-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentrydock-com/openapi/sentrydock-com-alerts-api-openapi.yml
- filename: sentrydock-com-api-docs-md-api-openapi.yml
  format: yaml
  label: SentryDock Api Docs.md API
  slug: sentrydock-com-api-docs-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentrydock-com/openapi/sentrydock-com-api-docs-md-api-openapi.yml
- filename: sentrydock-com-delivery-api-openapi.yml
  format: yaml
  label: SentryDock Delivery API
  slug: sentrydock-com-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentrydock-com/openapi/sentrydock-com-delivery-api-openapi.yml
- filename: sentrydock-com-mcp-api-openapi.yml
  format: yaml
  label: SentryDock MCP API
  slug: sentrydock-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentrydock-com/openapi/sentrydock-com-mcp-api-openapi.yml
- filename: sentrydock-com-monitors-api-openapi.yml
  format: yaml
  label: SentryDock Monitors API
  slug: sentrydock-com-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentrydock-com/openapi/sentrydock-com-monitors-api-openapi.yml
- filename: sentrydock-com-news-api-openapi.yml
  format: yaml
  label: SentryDock News API
  slug: sentrydock-com-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentrydock-com/openapi/sentrydock-com-news-api-openapi.yml
- filename: sentrydock-com-usage-api-openapi.yml
  format: yaml
  label: SentryDock Usage API
  slug: sentrydock-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentrydock-com/openapi/sentrydock-com-usage-api-openapi.yml
- filename: sentrydock-com-well-known-api-openapi.yml
  format: yaml
  label: SentryDock .well Known API
  slug: sentrydock-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentrydock-com/openapi/sentrydock-com-well-known-api-openapi.yml
consequence_counts:
  read: 10
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SentryDock Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'SentryDock exposes 13 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SentryDock
provider_slug: sentrydock-com
slug: sentrydock-com-agentic-access
source_filename: sentrydock-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/sentrydock-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 10\n    acting: 3\n  by_consequence:\n    read: 10\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/account/overview\n  method: get\n  operationId: accountOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - openid\n- path: /api/v1/news/search\n  method: post\n  operationId: newsSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n    scope:\n    - openid\n- path: /api/v1/news/latest\n  method: get\n  operationId: newsLatest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - openid\n- path: /api/v1/news/mine\n  method: get\n  operationId: newsMine\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - openid\n- path: /api/v1/monitors\n  method: get\n  operationId: monitorsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - openid\n- path: /api/v1/monitors\n  method: post\n  operationId: monitorsCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - openid\n- path: /api/v1/alerts\n  method: get\n  operationId: alertsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - openid\n- path: /api/v1/usage\n  method: get\n  operationId: usageGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - openid\n- path: /mcp\n  method: post\n  operationId: mcpJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - openid\n- path: /.well-known/mcp/server-card.json\n\
  \  method: get\n  operationId: getMcpServerCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - openid\n- path: /.well-known/agent-skills/index.json\n  method: get\n  operationId: getAgentSkillsIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - openid\n- path: /api-docs.md\n  method: get\n  operationId: getApiDocs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - openid\n- path: /api/v1/delivery/connect\n  method: post\n  operationId: deliveryConnect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - openid\n"
source_yaml_url: https://artifacts.apis.io/sentrydock-com/agentic-access/sentrydock-com-agentic-access.yml
summary_line: 13 operations · 3 acting
tags:
- Monitoring
- Alerts
- News
- Multilingual
---
