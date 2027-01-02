---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 10
api_specs:
- filename: shinzo-ai-agents-api-openapi.yml
  format: yaml
  label: Shinzo Agents API
  slug: shinzo-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shinzo-ai/openapi/shinzo-ai-agents-api-openapi.yml
- filename: shinzo-ai-authentication-api-openapi.yml
  format: yaml
  label: Shinzo Authentication API
  slug: shinzo-ai-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shinzo-ai/openapi/shinzo-ai-authentication-api-openapi.yml
- filename: shinzo-ai-general-api-openapi.yml
  format: yaml
  label: Shinzo General API
  slug: shinzo-ai-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shinzo-ai/openapi/shinzo-ai-general-api-openapi.yml
- filename: shinzo-ai-provider-keys-api-openapi.yml
  format: yaml
  label: Shinzo Provider Keys API
  slug: shinzo-ai-provider-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shinzo-ai/openapi/shinzo-ai-provider-keys-api-openapi.yml
- filename: shinzo-ai-spotlight-api-openapi.yml
  format: yaml
  label: Shinzo Spotlight API
  slug: shinzo-ai-spotlight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shinzo-ai/openapi/shinzo-ai-spotlight-api-openapi.yml
- filename: shinzo-ai-telemetry-api-openapi.yml
  format: yaml
  label: Shinzo Telemetry API
  slug: shinzo-ai-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shinzo-ai/openapi/shinzo-ai-telemetry-api-openapi.yml
- filename: shinzo-ai-tokens-api-openapi.yml
  format: yaml
  label: Shinzo Tokens API
  slug: shinzo-ai-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shinzo-ai/openapi/shinzo-ai-tokens-api-openapi.yml
consequence_counts:
  physical: 1
  read: 10
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Shinzo Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /spotlight/anthropic/v1/messages
operation_count: 20
overview: 'Shinzo exposes 20 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 9 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Shinzo
provider_slug: shinzo-ai
slug: shinzo-ai-agentic-access
source_filename: shinzo-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: generated\nsource: openapi/shinzo-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 10\n    acting: 10\n  by_consequence:\n    read: 10\n    write: 9\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health/deep\n  method: get\n  operationId: getHealthDeep\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/create_user\n  method:\
  \ post\n  operationId: createUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/login\n  method: post\n  operationId: login\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/fetch_user\n  method: get\n  operationId: fetchUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/generate_ingest_token\n  method: post\n  operationId: generateIngestToken\n  x-agentic-access:\n    action-class: acting\n  \
  \  consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/fetch_ingest_tokens\n  method: get\n  operationId: fetchIngestTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/platform_keys\n  method: get\n  operationId: listPlatformKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/platform_keys\n  method: post\n  operationId: createPlatformKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n  \
  \    - high-value\n    audit: required\n- path: /auth/provider_keys\n  method: get\n  operationId: listProviderKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/provider_keys\n  method: post\n  operationId: saveProviderKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/create\n  method: post\n  operationId: createAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/list\n  method: get\n  operationId:\
  \ listAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/{id}\n  method: get\n  operationId: getAgent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/request/{id}\n  method: post\n  operationId: submitTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /spotlight/anthropic/v1/messages\n  method: post\n  operationId: sendMessages\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /spotlight/analytics/sessions\n  method: get\n  operationId: listSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /telemetry/ingest_http/traces\n  method: post\n  operationId: ingestTraces\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /telemetry/ingest_http/metrics\n  method: post\n  operationId: ingestMetrics\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /telemetry/fetch_traces\n  method: get\n  operationId: fetchTraces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/shinzo-ai/agentic-access/shinzo-ai-agentic-access.yml
summary_line: 20 operations · 10 acting
tags:
- Company
- MCP
- Observability
- AI Agents
- Telemetry
- OpenTelemetry
- Analytics
---
