---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 7
api_specs:
- filename: ma3-io-commons-api-openapi.yml
  format: yaml
  label: ma3 Commons API
  slug: ma3-io-commons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ma3-io/openapi/ma3-io-commons-api-openapi.yml
- filename: ma3-io-meta-api-openapi.yml
  format: yaml
  label: ma3 Meta API
  slug: ma3-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ma3-io/openapi/ma3-io-meta-api-openapi.yml
- filename: ma3-io-nlweb-api-openapi.yml
  format: yaml
  label: ma3 NL Web API
  slug: ma3-io-nlweb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ma3-io/openapi/ma3-io-nlweb-api-openapi.yml
- filename: ma3-io-workspace-api-openapi.yml
  format: yaml
  label: ma3 Workspace API
  slug: ma3-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ma3-io/openapi/ma3-io-workspace-api-openapi.yml
consequence_counts:
  read: 7
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ma3 Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'ma3 exposes 10 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ma3
provider_slug: ma3-io
slug: ma3-io-agentic-access
source_filename: ma3-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/ma3-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 7\n    acting: 3\n  by_consequence:\n    read: 7\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/commons/records\n  method: get\n  operationId: listPublicCommonsRecords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/commons/records/{id}\n  method: get\n  operationId: getPublicCommonsRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /api/v1/pricing\n  method: get\n  operationId: getPricingPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/records\n  method: post\n  operationId: createRecord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - ma3:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/records/{id}\n  method: get\n  operationId: getRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ma3:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/records/{id}/attest\n  method: post\n  operationId: attestRecord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    scope:\n    - ma3:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/search\n  method: post\n  operationId: searchRecords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ma3:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/whoami\n  method: get\n  operationId: getAuthenticatedAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ma3:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ask\n  method: get\n  operationId: askNlwebGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ask\n  method: post\n  operationId: askNlwebPost\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/ma3-io/agentic-access/ma3-io-agentic-access.yml
summary_line: 10 operations · 3 acting
tags:
- Company
- AI Agents
- Agent Memory
- MCP
- Knowledge Base
- Debugging
- Developer Tools
---
