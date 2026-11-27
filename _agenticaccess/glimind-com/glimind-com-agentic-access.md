---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 9
api_specs:
- filename: glimind-com-alternatives-api-openapi.yml
  format: yaml
  label: Glimind Alternatives API
  slug: glimind-com-alternatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glimind-com/openapi/glimind-com-alternatives-api-openapi.yml
- filename: glimind-com-breakages-api-openapi.yml
  format: yaml
  label: Glimind Breakages API
  slug: glimind-com-breakages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glimind-com/openapi/glimind-com-breakages-api-openapi.yml
- filename: glimind-com-health-api-openapi.yml
  format: yaml
  label: Glimind Health API
  slug: glimind-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glimind-com/openapi/glimind-com-health-api-openapi.yml
- filename: glimind-com-ingest-api-openapi.yml
  format: yaml
  label: Glimind Ingest API
  slug: glimind-com-ingest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glimind-com/openapi/glimind-com-ingest-api-openapi.yml
- filename: glimind-com-keys-api-openapi.yml
  format: yaml
  label: Glimind Keys API
  slug: glimind-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glimind-com/openapi/glimind-com-keys-api-openapi.yml
- filename: glimind-com-ping-api-openapi.yml
  format: yaml
  label: Glimind Ping API
  slug: glimind-com-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glimind-com/openapi/glimind-com-ping-api-openapi.yml
- filename: glimind-com-reliability-api-openapi.yml
  format: yaml
  label: Glimind Reliability API
  slug: glimind-com-reliability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glimind-com/openapi/glimind-com-reliability-api-openapi.yml
- filename: glimind-com-report-api-openapi.yml
  format: yaml
  label: Glimind Report API
  slug: glimind-com-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glimind-com/openapi/glimind-com-report-api-openapi.yml
- filename: glimind-com-route-api-openapi.yml
  format: yaml
  label: Glimind Route API
  slug: glimind-com-route-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glimind-com/openapi/glimind-com-route-api-openapi.yml
- filename: glimind-com-score-api-openapi.yml
  format: yaml
  label: Glimind Score API
  slug: glimind-com-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glimind-com/openapi/glimind-com-score-api-openapi.yml
- filename: glimind-com-search-api-openapi.yml
  format: yaml
  label: Glimind Search API
  slug: glimind-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glimind-com/openapi/glimind-com-search-api-openapi.yml
consequence_counts:
  read: 9
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Glimind Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'Glimind exposes 12 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Glimind
provider_slug: glimind-com
slug: glimind-com-agentic-access
source_filename: glimind-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/glimind-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 9\n    acting: 3\n  by_consequence:\n    read: 9\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/ping\n  method: get\n  operationId: ping\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search\n  method: get\n  operationId: searchTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/route\n  method: get\n  operationId: routeTask\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health/{toolId}\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/score/{toolId}\n  method: get\n  operationId: getScore\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/alternatives/{toolId}\n  method: get\n  operationId: getAlternatives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/breakages\n  method: get\n  operationId: listBreakages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/reliability/feed\n  method: get\n  operationId: reliabilityFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reliability/lookup\n  method: post\n  operationId: reliabilityLookup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/report\n  method: get\n  operationId: getReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys\n  method: post\n  operationId: createKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ingest\n  method: post\n  operationId: ingestOutcomes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/glimind-com/agentic-access/glimind-com-agentic-access.yml
summary_line: 12 operations · 3 acting
tags:
- Artificial Intelligence
- Reliability
- MCP
- Tools
- Platform
---
