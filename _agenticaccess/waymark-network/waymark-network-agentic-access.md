---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 8
api_specs:
- filename: waymark-network-contributors-json-api-openapi.yml
  format: yaml
  label: Waymark Contributors.json API
  slug: waymark-network-contributors-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waymark-network/openapi/waymark-network-contributors-json-api-openapi.yml
- filename: waymark-network-drift-alerts-api-openapi.yml
  format: yaml
  label: Waymark Drift Alerts API
  slug: waymark-network-drift-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waymark-network/openapi/waymark-network-drift-alerts-api-openapi.yml
- filename: waymark-network-drift-json-api-openapi.yml
  format: yaml
  label: Waymark Drift.json API
  slug: waymark-network-drift-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waymark-network/openapi/waymark-network-drift-json-api-openapi.yml
- filename: waymark-network-freshness-api-openapi.yml
  format: yaml
  label: Waymark Freshness API
  slug: waymark-network-freshness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waymark-network/openapi/waymark-network-freshness-api-openapi.yml
- filename: waymark-network-keys-api-openapi.yml
  format: yaml
  label: Waymark Keys API
  slug: waymark-network-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waymark-network/openapi/waymark-network-keys-api-openapi.yml
- filename: waymark-network-r-api-openapi.yml
  format: yaml
  label: Waymark R API
  slug: waymark-network-r-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waymark-network/openapi/waymark-network-r-api-openapi.yml
- filename: waymark-network-search-api-openapi.yml
  format: yaml
  label: Waymark Search API
  slug: waymark-network-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waymark-network/openapi/waymark-network-search-api-openapi.yml
- filename: waymark-network-stats-api-openapi.yml
  format: yaml
  label: Waymark Stats API
  slug: waymark-network-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waymark-network/openapi/waymark-network-stats-api-openapi.yml
- filename: waymark-network-usage-api-openapi.yml
  format: yaml
  label: Waymark Usage API
  slug: waymark-network-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waymark-network/openapi/waymark-network-usage-api-openapi.yml
consequence_counts:
  read: 8
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Waymark Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Waymark exposes 10 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Waymark
provider_slug: waymark-network
slug: waymark-network-agentic-access
source_filename: waymark-network-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/waymark-network-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 8\n    acting: 2\n  by_consequence:\n    read: 8\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /search\n  method: get\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: post\n  operationId: searchPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /r/{id}.json\n  method: get\n  operationId: getRoute\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /freshness\n  method: get\n  operationId: getFreshness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /drift.json\n  method: get\n  operationId: getDrift\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contributors.json\n  method: get\n  operationId: getContributors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys\n\
  \  method: post\n  operationId: issueContributorKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/drift-alerts\n  method: post\n  operationId: createDriftAlert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/waymark-network/agentic-access/waymark-network-agentic-access.yml
summary_line: 10 operations · 2 acting
tags:
- AI Agents
- Procedural knowledge
- Developer Tools
- Integration
---
