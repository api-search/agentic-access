---
acting_count: 0
action_class_counts:
  connected: 5
api_specs:
- filename: offweb-dev-about-api-openapi.yml
  format: yaml
  label: offweb About API
  slug: offweb-dev-about-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/offweb-dev/openapi/offweb-dev-about-api-openapi.yml
- filename: offweb-dev-capabilities-api-openapi.yml
  format: yaml
  label: offweb Capabilities API
  slug: offweb-dev-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/offweb-dev/openapi/offweb-dev-capabilities-api-openapi.yml
- filename: offweb-dev-fetch-api-openapi.yml
  format: yaml
  label: offweb Fetch API
  slug: offweb-dev-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/offweb-dev/openapi/offweb-dev-fetch-api-openapi.yml
- filename: offweb-dev-health-api-openapi.yml
  format: yaml
  label: offweb Health API
  slug: offweb-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/offweb-dev/openapi/offweb-dev-health-api-openapi.yml
- filename: offweb-dev-stats-api-openapi.yml
  format: yaml
  label: offweb Stats API
  slug: offweb-dev-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/offweb-dev/openapi/offweb-dev-stats-api-openapi.yml
consequence_counts:
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: offweb Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'offweb exposes 5 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: offweb
provider_slug: offweb-dev
slug: offweb-dev-agentic-access
source_filename: offweb-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/offweb-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 5\n  by_consequence:\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /capabilities\n  method: get\n  operationId: capabilities_capabilities_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /about\n  method: get\n  operationId: about_about_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fetch\n  method: get\n  operationId: fetch_fetch_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats\n  method: get\n  operationId: stats_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/offweb-dev/agentic-access/offweb-dev-agentic-access.yml
summary_line: 5 operations
tags:
- Company
- Gemini Protocol
- Gopher
- IPFS
- Fetch
- AI Agents
- MCP
- x402
- Signed Receipts
---
