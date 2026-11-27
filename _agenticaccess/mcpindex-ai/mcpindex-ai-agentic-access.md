---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 11
api_specs:
- filename: mcpindex-ai-badge-api-openapi.yml
  format: yaml
  label: mcpindex Badge API
  slug: mcpindex-ai-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpindex-ai/openapi/mcpindex-ai-badge-api-openapi.yml
- filename: mcpindex-ai-diff-api-openapi.yml
  format: yaml
  label: mcpindex Diff API
  slug: mcpindex-ai-diff-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpindex-ai/openapi/mcpindex-ai-diff-api-openapi.yml
- filename: mcpindex-ai-drift-api-openapi.yml
  format: yaml
  label: mcpindex Drift API
  slug: mcpindex-ai-drift-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpindex-ai/openapi/mcpindex-ai-drift-api-openapi.yml
- filename: mcpindex-ai-ledger-api-openapi.yml
  format: yaml
  label: mcpindex Ledger API
  slug: mcpindex-ai-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpindex-ai/openapi/mcpindex-ai-ledger-api-openapi.yml
- filename: mcpindex-ai-preflight-api-openapi.yml
  format: yaml
  label: mcpindex Preflight API
  slug: mcpindex-ai-preflight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpindex-ai/openapi/mcpindex-ai-preflight-api-openapi.yml
- filename: mcpindex-ai-recommend-api-openapi.yml
  format: yaml
  label: mcpindex Recommend API
  slug: mcpindex-ai-recommend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpindex-ai/openapi/mcpindex-ai-recommend-api-openapi.yml
- filename: mcpindex-ai-screen-api-openapi.yml
  format: yaml
  label: mcpindex Screen API
  slug: mcpindex-ai-screen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpindex-ai/openapi/mcpindex-ai-screen-api-openapi.yml
- filename: mcpindex-ai-search-api-openapi.yml
  format: yaml
  label: mcpindex Search API
  slug: mcpindex-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpindex-ai/openapi/mcpindex-ai-search-api-openapi.yml
- filename: mcpindex-ai-server-api-openapi.yml
  format: yaml
  label: mcpindex Server API
  slug: mcpindex-ai-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpindex-ai/openapi/mcpindex-ai-server-api-openapi.yml
- filename: mcpindex-ai-servers-api-openapi.yml
  format: yaml
  label: mcpindex Servers API
  slug: mcpindex-ai-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpindex-ai/openapi/mcpindex-ai-servers-api-openapi.yml
- filename: mcpindex-ai-trust-api-openapi.yml
  format: yaml
  label: mcpindex Trust API
  slug: mcpindex-ai-trust-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpindex-ai/openapi/mcpindex-ai-trust-api-openapi.yml
consequence_counts:
  read: 11
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: mcpindex Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'mcpindex exposes 13 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: mcpindex
provider_slug: mcpindex-ai
slug: mcpindex-ai-agentic-access
source_filename: mcpindex-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/mcpindex-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 11\n    acting: 2\n  by_consequence:\n    read: 11\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/search\n  method: get\n  operationId: searchServers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/servers\n  method: get\n  operationId: listServers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/server/{slug}\n  method:\
  \ get\n  operationId: getServer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/recommend\n  method: get\n  operationId: recommendServers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/preflight\n  method: get\n  operationId: preflight\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/trust/server/{server_id}\n  method: get\n  operationId: trustServer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/trust/tool/{server_id}/{tool_name}\n  method: get\n  operationId: trustTool\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ledger\n  method: get\n  operationId: driftLedger\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/diff\n  method: get\n  operationId: registryDiff\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/drift/any\n  method: get\n  operationId: driftAny\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/drift/any\n  method: post\n  operationId: driftAnyBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/screen\n  method: post\n  operationId: screenTool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/badge/{slug}\n  method: get\n  operationId: serverBadge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/mcpindex-ai/agentic-access/mcpindex-ai-agentic-access.yml
summary_line: 13 operations · 2 acting
tags:
- Company
- Trust
- Artificial Intelligence
- Security
- Tools
---
