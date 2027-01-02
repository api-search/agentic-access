---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 6
api_specs:
- filename: stealthstack-ai-domains-api-openapi.yml
  format: yaml
  label: StealthStack Domains API
  slug: stealthstack-ai-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stealthstack-ai/openapi/stealthstack-ai-domains-api-openapi.yml
- filename: stealthstack-ai-explore-api-openapi.yml
  format: yaml
  label: StealthStack Explore API
  slug: stealthstack-ai-explore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stealthstack-ai/openapi/stealthstack-ai-explore-api-openapi.yml
- filename: stealthstack-ai-healthz-api-openapi.yml
  format: yaml
  label: StealthStack Healthz API
  slug: stealthstack-ai-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stealthstack-ai/openapi/stealthstack-ai-healthz-api-openapi.yml
- filename: stealthstack-ai-registries-api-openapi.yml
  format: yaml
  label: StealthStack Registries API
  slug: stealthstack-ai-registries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stealthstack-ai/openapi/stealthstack-ai-registries-api-openapi.yml
- filename: stealthstack-ai-resources-api-openapi.yml
  format: yaml
  label: StealthStack Resources API
  slug: stealthstack-ai-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stealthstack-ai/openapi/stealthstack-ai-resources-api-openapi.yml
- filename: stealthstack-ai-search-api-openapi.yml
  format: yaml
  label: StealthStack Search API
  slug: stealthstack-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stealthstack-ai/openapi/stealthstack-ai-search-api-openapi.yml
- filename: stealthstack-ai-stats-api-openapi.yml
  format: yaml
  label: StealthStack Stats API
  slug: stealthstack-ai-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stealthstack-ai/openapi/stealthstack-ai-stats-api-openapi.yml
consequence_counts:
  read: 6
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: StealthStack Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'StealthStack exposes 8 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: StealthStack
provider_slug: stealthstack-ai
slug: stealthstack-ai-agentic-access
source_filename: stealthstack-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/stealthstack-ai-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 6\n    acting: 2\n  by_consequence:\n    read: 6\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /healthz\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /resources\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /resources/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /registries\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /explore\n  method: post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/stealthstack-ai/agentic-access/stealthstack-ai-agentic-access.yml
summary_line: 8 operations · 2 acting
tags:
- Company
- Artificial Intelligence
- Catalog
- Index
- Agentic Web
---
