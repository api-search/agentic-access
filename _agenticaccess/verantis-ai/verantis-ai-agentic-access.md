---
acting_count: 0
action_class_counts:
  connected: 8
api_specs:
- filename: verantis-ai-check-api-openapi.yml
  format: yaml
  label: Verantis Check API
  slug: verantis-ai-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verantis-ai/openapi/verantis-ai-check-api-openapi.yml
- filename: verantis-ai-entities-api-openapi.yml
  format: yaml
  label: Verantis Entities API
  slug: verantis-ai-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verantis-ai/openapi/verantis-ai-entities-api-openapi.yml
- filename: verantis-ai-operators-api-openapi.yml
  format: yaml
  label: Verantis Operators API
  slug: verantis-ai-operators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verantis-ai/openapi/verantis-ai-operators-api-openapi.yml
- filename: verantis-ai-overview-api-openapi.yml
  format: yaml
  label: Verantis Overview API
  slug: verantis-ai-overview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verantis-ai/openapi/verantis-ai-overview-api-openapi.yml
- filename: verantis-ai-services-api-openapi.yml
  format: yaml
  label: Verantis Services API
  slug: verantis-ai-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verantis-ai/openapi/verantis-ai-services-api-openapi.yml
- filename: verantis-ai-stats-api-openapi.yml
  format: yaml
  label: Verantis Stats API
  slug: verantis-ai-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verantis-ai/openapi/verantis-ai-stats-api-openapi.yml
- filename: verantis-ai-verdict-api-openapi.yml
  format: yaml
  label: Verantis Verdict API
  slug: verantis-ai-verdict-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verantis-ai/openapi/verantis-ai-verdict-api-openapi.yml
consequence_counts:
  read: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Verantis Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Verantis exposes 8 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Verantis
provider_slug: verantis-ai
slug: verantis-ai-agentic-access
source_filename: verantis-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/verantis-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 8\n  by_consequence:\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/entities\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/entities/{host}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/check\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stats\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/overview\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operators\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/services\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verdict\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/verantis-ai/agentic-access/verantis-ai-agentic-access.yml
summary_line: 8 operations
tags:
- Company
- Payments
- Directory
- Machine Payments
---
