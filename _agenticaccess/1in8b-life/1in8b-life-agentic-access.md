---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 9
api_specs:
- filename: 1in8b-life-1in8b-engine-api-api-openapi.yml
  format: yaml
  label: 1 in 8 Billion 1in8b Engine API
  slug: 1in8b-life-1in8b-engine-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1in8b-life/openapi/1in8b-life-1in8b-engine-api-api-openapi.yml
- filename: 1in8b-life-causes-api-openapi.yml
  format: yaml
  label: 1 in 8 Billion Causes API
  slug: 1in8b-life-causes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1in8b-life/openapi/1in8b-life-causes-api-openapi.yml
- filename: 1in8b-life-countries-api-openapi.yml
  format: yaml
  label: 1 in 8 Billion Countries API
  slug: 1in8b-life-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1in8b-life/openapi/1in8b-life-countries-api-openapi.yml
- filename: 1in8b-life-groups-api-openapi.yml
  format: yaml
  label: 1 in 8 Billion Groups API
  slug: 1in8b-life-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1in8b-life/openapi/1in8b-life-groups-api-openapi.yml
- filename: 1in8b-life-jobs-api-openapi.yml
  format: yaml
  label: 1 in 8 Billion Jobs API
  slug: 1in8b-life-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1in8b-life/openapi/1in8b-life-jobs-api-openapi.yml
- filename: 1in8b-life-life-api-openapi.yml
  format: yaml
  label: 1 in 8 Billion Life API
  slug: 1in8b-life-life-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1in8b-life/openapi/1in8b-life-life-api-openapi.yml
- filename: 1in8b-life-lineage-api-openapi.yml
  format: yaml
  label: 1 in 8 Billion Lineage API
  slug: 1in8b-life-lineage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1in8b-life/openapi/1in8b-life-lineage-api-openapi.yml
- filename: 1in8b-life-live-api-openapi.yml
  format: yaml
  label: 1 in 8 Billion Live API
  slug: 1in8b-life-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1in8b-life/openapi/1in8b-life-live-api-openapi.yml
- filename: 1in8b-life-person-api-openapi.yml
  format: yaml
  label: 1 in 8 Billion Person API
  slug: 1in8b-life-person-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1in8b-life/openapi/1in8b-life-person-api-openapi.yml
- filename: 1in8b-life-simulate-api-openapi.yml
  format: yaml
  label: 1 in 8 Billion Simulate API
  slug: 1in8b-life-simulate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1in8b-life/openapi/1in8b-life-simulate-api-openapi.yml
consequence_counts:
  read: 9
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: 1 in 8 Billion Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: '1 in 8 Billion exposes 10 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: 1 in 8 Billion
provider_slug: 1in8b-life
slug: 1in8b-life-agentic-access
source_filename: 1in8b-life-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: generated\nsource: openapi/1in8b-life-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 9\n    acting: 1\n  by_consequence:\n    read: 9\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/life\n  method: get\n  operationId: getLives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/simulate\n  method: get\n  operationId: simulateOutlook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/person\n  method: get\n  operationId:\
  \ meetPerson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/lineage\n  method: get\n  operationId: getLineage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/live\n  method: post\n  operationId: liveLife\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1\n  method: get\n  operationId: getIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/countries\n  method: get\n  operationId: getCountries\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/causes\n  method: get\n  operationId: getCauses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/jobs\n  method: get\n  operationId: getJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/groups\n  method: get\n  operationId: getGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/1in8b-life/agentic-access/1in8b-life-agentic-access.yml
summary_line: 10 operations · 1 acting
tags:
- Company
- Simulation
- Games
- Demographics
- Education
- Research
- Statistics
- MCP
---
