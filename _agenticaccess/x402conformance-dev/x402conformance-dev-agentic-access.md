---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 19
api_specs:
- filename: x402conformance-dev-agent-api-openapi.yml
  format: yaml
  label: x402 Conformance Agent API
  slug: x402conformance-dev-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-agent-api-openapi.yml
- filename: x402conformance-dev-authorize-api-openapi.yml
  format: yaml
  label: x402 Conformance Authorize API
  slug: x402conformance-dev-authorize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-authorize-api-openapi.yml
- filename: x402conformance-dev-check-api-openapi.yml
  format: yaml
  label: x402 Conformance Check API
  slug: x402conformance-dev-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-check-api-openapi.yml
- filename: x402conformance-dev-full-run-api-openapi.yml
  format: yaml
  label: x402 Conformance Full Run API
  slug: x402conformance-dev-full-run-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-full-run-api-openapi.yml
- filename: x402conformance-dev-healthz-api-openapi.yml
  format: yaml
  label: x402 Conformance Healthz API
  slug: x402conformance-dev-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-healthz-api-openapi.yml
- filename: x402conformance-dev-llms-txt-api-openapi.yml
  format: yaml
  label: x402 Conformance Llms.txt API
  slug: x402conformance-dev-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-llms-txt-api-openapi.yml
- filename: x402conformance-dev-mcp-api-openapi.yml
  format: yaml
  label: x402 Conformance MCP API
  slug: x402conformance-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-mcp-api-openapi.yml
- filename: x402conformance-dev-monitor-api-openapi.yml
  format: yaml
  label: x402 Conformance Monitor API
  slug: x402conformance-dev-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-monitor-api-openapi.yml
- filename: x402conformance-dev-oauth-api-openapi.yml
  format: yaml
  label: x402 Conformance OAuth API
  slug: x402conformance-dev-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-oauth-api-openapi.yml
- filename: x402conformance-dev-openapi-json-api-openapi.yml
  format: yaml
  label: x402 Conformance Openapi.json API
  slug: x402conformance-dev-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-openapi-json-api-openapi.yml
- filename: x402conformance-dev-register-api-openapi.yml
  format: yaml
  label: x402 Conformance Register API
  slug: x402conformance-dev-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-register-api-openapi.yml
- filename: x402conformance-dev-stats-api-openapi.yml
  format: yaml
  label: x402 Conformance Stats API
  slug: x402conformance-dev-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-stats-api-openapi.yml
- filename: x402conformance-dev-token-api-openapi.yml
  format: yaml
  label: x402 Conformance Token API
  slug: x402conformance-dev-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-token-api-openapi.yml
- filename: x402conformance-dev-well-known-api-openapi.yml
  format: yaml
  label: x402 Conformance .well Known API
  slug: x402conformance-dev-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402conformance-dev/openapi/x402conformance-dev-well-known-api-openapi.yml
consequence_counts:
  physical: 1
  read: 19
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: x402 Conformance Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /monitor
operation_count: 24
overview: 'x402 Conformance exposes 24 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read, 4 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: x402 Conformance
provider_slug: x402conformance-dev
slug: x402conformance-dev-agentic-access
source_filename: x402conformance-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/x402conformance-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 24\n  by_action_class:\n    connected: 19\n    acting: 5\n  by_consequence:\n    read: 19\n    write: 4\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /check\n  method: get\n  operationId: check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /full-run\n  method: get\n  operationId: fullRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId:\
  \ mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /healthz\n  method: get\n  operationId: healthz\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats\n  method: get\n  operationId: stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/badge/{metric}.json\n  method: get\n  operationId: statsBadge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitor\n  method: post\n  operationId: monitorReport\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitor\n  method: get\n  operationId: monitorCounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitor\n  method: delete\n  operationId: monitorDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi.json\n  method: get\n  operationId: openapi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: llms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/catalog.json\n  method: get\n  operationId: catalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent.json\n  method: get\n  operationId: agentCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent-card.json\n  method: get\n  operationId: agentCardAlias\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/x402\n  method: get\n  operationId: x402Manifest\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/ai-catalog.json\n  method: get\n  operationId: aiCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp/server-card\n  method: get\n  operationId: serverCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-authorization-server\n  method: get\n  operationId: oauthServer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource\n  method: get\n  operationId: oauthResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource/mcp\n  method: get\n  operationId: oauthResourceMcp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /register\n  method: post\n  operationId: oauthRegister\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /authorize\n  method: get\n  operationId: oauthAuthorize\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/callback\n  method: get\n  operationId: oauthCallback\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /token\n  method: post\n  operationId: oauthToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/x402conformance-dev/agentic-access/x402conformance-dev-agentic-access.yml
summary_line: 24 operations · 5 acting
tags:
- Agentic Commerce
- Conformance
- HTTP 402
- MCP
- Open Source
- Payments
- Testing
- x402
---
