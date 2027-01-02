---
acting_count: 0
action_class_counts:
  connected: 8
api_specs:
- filename: speedrun-talent-network-com-collections-api-openapi.yml
  format: yaml
  label: Speedrun Talent Network Collections API
  slug: speedrun-talent-network-com-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speedrun-talent-network-com/openapi/speedrun-talent-network-com-collections-api-openapi.yml
- filename: speedrun-talent-network-com-companies-api-openapi.yml
  format: yaml
  label: Speedrun Talent Network Companies API
  slug: speedrun-talent-network-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speedrun-talent-network-com/openapi/speedrun-talent-network-com-companies-api-openapi.yml
- filename: speedrun-talent-network-com-jobs-api-openapi.yml
  format: yaml
  label: Speedrun Talent Network Jobs API
  slug: speedrun-talent-network-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speedrun-talent-network-com/openapi/speedrun-talent-network-com-jobs-api-openapi.yml
- filename: speedrun-talent-network-com-openapi-json-api-openapi.yml
  format: yaml
  label: Speedrun Talent Network Openapi.json API
  slug: speedrun-talent-network-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speedrun-talent-network-com/openapi/speedrun-talent-network-com-openapi-json-api-openapi.yml
- filename: speedrun-talent-network-com-stats-api-openapi.yml
  format: yaml
  label: Speedrun Talent Network Stats API
  slug: speedrun-talent-network-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speedrun-talent-network-com/openapi/speedrun-talent-network-com-stats-api-openapi.yml
consequence_counts:
  read: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Speedrun Talent Network Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Speedrun Talent Network exposes 8 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Speedrun Talent Network
provider_slug: speedrun-talent-network-com
slug: speedrun-talent-network-com-agentic-access
source_filename: speedrun-talent-network-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/speedrun-talent-network-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 8\n  by_consequence:\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/jobs\n  method: get\n  operationId: searchJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/jobs/{id}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies\n  method: get\n  operationId: listCompanies\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{slug}\n  method: get\n  operationId: getCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/collections\n  method: get\n  operationId: listCollections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/collections/{slug}\n  method: get\n  operationId: getCollection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stats/hiring\n  method: get\n  operationId: getHiringStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/openapi.json\n  method: get\n  operationId: getOpenApiSpec\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/speedrun-talent-network-com/agentic-access/speedrun-talent-network-com-agentic-access.yml
summary_line: 8 operations
tags:
- Hiring
- Talent
- Startups
- a16z
- Job
---
