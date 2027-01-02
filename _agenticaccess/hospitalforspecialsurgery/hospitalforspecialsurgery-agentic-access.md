---
acting_count: 0
action_class_counts:
  connected: 17
api_specs:
- filename: hospitalforspecialsurgery-articles-api-openapi.yml
  format: yaml
  label: Hospitalforspecialsurgery Articles API
  slug: hospitalforspecialsurgery-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hospitalforspecialsurgery/openapi/hospitalforspecialsurgery-articles-api-openapi.yml
- filename: hospitalforspecialsurgery-conditions-api-openapi.yml
  format: yaml
  label: Hospitalforspecialsurgery Conditions API
  slug: hospitalforspecialsurgery-conditions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hospitalforspecialsurgery/openapi/hospitalforspecialsurgery-conditions-api-openapi.yml
- filename: hospitalforspecialsurgery-departments-api-openapi.yml
  format: yaml
  label: Hospitalforspecialsurgery Departments API
  slug: hospitalforspecialsurgery-departments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hospitalforspecialsurgery/openapi/hospitalforspecialsurgery-departments-api-openapi.yml
- filename: hospitalforspecialsurgery-locations-api-openapi.yml
  format: yaml
  label: Hospitalforspecialsurgery Locations API
  slug: hospitalforspecialsurgery-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hospitalforspecialsurgery/openapi/hospitalforspecialsurgery-locations-api-openapi.yml
- filename: hospitalforspecialsurgery-patient-stories-api-openapi.yml
  format: yaml
  label: Hospitalforspecialsurgery Patient Stories API
  slug: hospitalforspecialsurgery-patient-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hospitalforspecialsurgery/openapi/hospitalforspecialsurgery-patient-stories-api-openapi.yml
- filename: hospitalforspecialsurgery-providers-api-openapi.yml
  format: yaml
  label: Hospitalforspecialsurgery Providers API
  slug: hospitalforspecialsurgery-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hospitalforspecialsurgery/openapi/hospitalforspecialsurgery-providers-api-openapi.yml
- filename: hospitalforspecialsurgery-search-api-openapi.yml
  format: yaml
  label: Hospitalforspecialsurgery Search API
  slug: hospitalforspecialsurgery-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hospitalforspecialsurgery/openapi/hospitalforspecialsurgery-search-api-openapi.yml
- filename: hospitalforspecialsurgery-system-api-openapi.yml
  format: yaml
  label: Hospitalforspecialsurgery System API
  slug: hospitalforspecialsurgery-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hospitalforspecialsurgery/openapi/hospitalforspecialsurgery-system-api-openapi.yml
- filename: hospitalforspecialsurgery-treatments-api-openapi.yml
  format: yaml
  label: Hospitalforspecialsurgery Treatments API
  slug: hospitalforspecialsurgery-treatments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hospitalforspecialsurgery/openapi/hospitalforspecialsurgery-treatments-api-openapi.yml
consequence_counts:
  read: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Hospitalforspecialsurgery Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'Hospitalforspecialsurgery exposes 17 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hospitalforspecialsurgery
provider_slug: hospitalforspecialsurgery
slug: hospitalforspecialsurgery-agentic-access
source_filename: hospitalforspecialsurgery-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: generated\nsource: openapi/hospitalforspecialsurgery-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 17\n  by_consequence:\n    read: 17\n  human_in_the_loop_required: 0\noperations:\n- path: /api/knowledge/articles\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/knowledge/articles/{slug}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/knowledge/conditions\n  method: get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/knowledge/conditions/{slug}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/knowledge/departments\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/knowledge/departments/{slug}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/knowledge/locations\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/knowledge/locations/{slug}\n  method: get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/knowledge/patient-stories\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/knowledge/patient-stories/{slug}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/knowledge/providers\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/knowledge/providers/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/knowledge/search\n  method: get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/version\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/knowledge/treatments\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/knowledge/treatments/{slug}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/hospitalforspecialsurgery/agentic-access/hospitalforspecialsurgery-agentic-access.yml
summary_line: 17 operations
tags:
- Company
---
