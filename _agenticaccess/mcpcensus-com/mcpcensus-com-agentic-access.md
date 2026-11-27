---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 10
api_specs:
- filename: mcpcensus-com-audit-api-openapi.yml
  format: yaml
  label: MCP Census Audit API
  slug: mcpcensus-com-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpcensus-com/openapi/mcpcensus-com-audit-api-openapi.yml
- filename: mcpcensus-com-changes-api-openapi.yml
  format: yaml
  label: MCP Census Changes API
  slug: mcpcensus-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpcensus-com/openapi/mcpcensus-com-changes-api-openapi.yml
- filename: mcpcensus-com-coverage-api-openapi.yml
  format: yaml
  label: MCP Census Coverage API
  slug: mcpcensus-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpcensus-com/openapi/mcpcensus-com-coverage-api-openapi.yml
- filename: mcpcensus-com-evaluations-api-openapi.yml
  format: yaml
  label: MCP Census Evaluations API
  slug: mcpcensus-com-evaluations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpcensus-com/openapi/mcpcensus-com-evaluations-api-openapi.yml
- filename: mcpcensus-com-policies-api-openapi.yml
  format: yaml
  label: MCP Census Policies API
  slug: mcpcensus-com-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpcensus-com/openapi/mcpcensus-com-policies-api-openapi.yml
- filename: mcpcensus-com-preflight-api-openapi.yml
  format: yaml
  label: MCP Census Preflight API
  slug: mcpcensus-com-preflight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpcensus-com/openapi/mcpcensus-com-preflight-api-openapi.yml
- filename: mcpcensus-com-recent-api-openapi.yml
  format: yaml
  label: MCP Census Recent API
  slug: mcpcensus-com-recent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpcensus-com/openapi/mcpcensus-com-recent-api-openapi.yml
- filename: mcpcensus-com-resolve-api-openapi.yml
  format: yaml
  label: MCP Census Resolve API
  slug: mcpcensus-com-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpcensus-com/openapi/mcpcensus-com-resolve-api-openapi.yml
- filename: mcpcensus-com-search-api-openapi.yml
  format: yaml
  label: MCP Census Search API
  slug: mcpcensus-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpcensus-com/openapi/mcpcensus-com-search-api-openapi.yml
- filename: mcpcensus-com-server-api-openapi.yml
  format: yaml
  label: MCP Census Server API
  slug: mcpcensus-com-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpcensus-com/openapi/mcpcensus-com-server-api-openapi.yml
- filename: mcpcensus-com-stats-api-openapi.yml
  format: yaml
  label: MCP Census Stats API
  slug: mcpcensus-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpcensus-com/openapi/mcpcensus-com-stats-api-openapi.yml
- filename: mcpcensus-com-watch-api-openapi.yml
  format: yaml
  label: MCP Census Watch API
  slug: mcpcensus-com-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpcensus-com/openapi/mcpcensus-com-watch-api-openapi.yml
consequence_counts:
  read: 10
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MCP Census Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'MCP Census exposes 15 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MCP Census
provider_slug: mcpcensus-com
slug: mcpcensus-com-agentic-access
source_filename: mcpcensus-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/mcpcensus-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 10\n    acting: 5\n  by_consequence:\n    read: 10\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/policies\n  method: get\n  operationId: listPreflightPolicies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/preflight\n  method: post\n  operationId: evaluateMcpServerPreflight\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/evaluations\n  method: get\n  operationId: listPreflightEvaluations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/evaluations/{id}\n  method: get\n  operationId: getPreflightEvaluation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search\n  method: get\n  operationId: searchMcpServers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/server\n  method: get\n  operationId: getMcpServerEvidence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/stats\n  method: get\n  operationId: getEcosystemStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/recent\n  method: get\n  operationId: getRecentlyDiscoveredServers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/coverage\n  method: get\n  operationId: getCoverageReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/watch\n  method: post\n  operationId: createServerWatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/watch\n  method: get\n  operationId: listServerWatches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/watch\n  method: delete\n  operationId: deleteServerWatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/audit\n  method: post\n  operationId: auditMcpConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/resolve\n  method: post\n  operationId: resolveMcpConfig\n  x-agentic-access:\n   \
  \ action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/changes\n  method: get\n  operationId: listCensusChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/mcpcensus-com/agentic-access/mcpcensus-com-agentic-access.yml
summary_line: 15 operations · 5 acting
tags:
- MCP
- Census
- Verification
- Public Evidence
---
