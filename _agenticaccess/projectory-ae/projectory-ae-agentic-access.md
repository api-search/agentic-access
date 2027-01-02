---
acting_count: 0
action_class_counts:
  connected: 8
api_specs:
- filename: projectory-ae-health-api-openapi.yml
  format: yaml
  label: Projectory Portal L.L.C Health API
  slug: projectory-ae-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectory-ae/openapi/projectory-ae-health-api-openapi.yml
- filename: projectory-ae-openapi-json-api-openapi.yml
  format: yaml
  label: Projectory Portal L.L.C Openapi.json API
  slug: projectory-ae-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectory-ae/openapi/projectory-ae-openapi-json-api-openapi.yml
- filename: projectory-ae-projectory-public-api-api-openapi.yml
  format: yaml
  label: Projectory Portal L.L.C Projectory Public API
  slug: projectory-ae-projectory-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectory-ae/openapi/projectory-ae-projectory-public-api-api-openapi.yml
- filename: projectory-ae-projects-api-openapi.yml
  format: yaml
  label: Projectory Portal L.L.C Projects API
  slug: projectory-ae-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectory-ae/openapi/projectory-ae-projects-api-openapi.yml
- filename: projectory-ae-ready-api-openapi.yml
  format: yaml
  label: Projectory Portal L.L.C Ready API
  slug: projectory-ae-ready-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectory-ae/openapi/projectory-ae-ready-api-openapi.yml
- filename: projectory-ae-robots-txt-api-openapi.yml
  format: yaml
  label: Projectory Portal L.L.C Robots.txt API
  slug: projectory-ae-robots-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectory-ae/openapi/projectory-ae-robots-txt-api-openapi.yml
- filename: projectory-ae-transactions-api-openapi.yml
  format: yaml
  label: Projectory Portal L.L.C Transactions API
  slug: projectory-ae-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectory-ae/openapi/projectory-ae-transactions-api-openapi.yml
consequence_counts:
  read: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Projectory Portal L.L.C Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Projectory Portal L.L.C exposes 8 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Projectory Portal L.L.C
provider_slug: projectory-ae
slug: projectory-ae-agentic-access
source_filename: projectory-ae-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/projectory-ae-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 8\n  by_consequence:\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /robots.txt\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /ready\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/openapi.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{slug}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transactions\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/projectory-ae/agentic-access/projectory-ae-agentic-access.yml
summary_line: 8 operations
tags:
- Real Estate
- Property Listings
- United Arab Emirates
- Off-Plan
- Marketplace
---
