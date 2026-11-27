---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 8
api_specs:
- filename: myhuiban-com-auth-api-openapi.yml
  format: yaml
  label: MyHuiban Auth API
  slug: myhuiban-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myhuiban-com/openapi/myhuiban-com-auth-api-openapi.yml
- filename: myhuiban-com-conferences-api-openapi.yml
  format: yaml
  label: MyHuiban Conferences API
  slug: myhuiban-com-conferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myhuiban-com/openapi/myhuiban-com-conferences-api-openapi.yml
- filename: myhuiban-com-journals-api-openapi.yml
  format: yaml
  label: MyHuiban Journals API
  slug: myhuiban-com-journals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myhuiban-com/openapi/myhuiban-com-journals-api-openapi.yml
- filename: myhuiban-com-researchers-api-openapi.yml
  format: yaml
  label: MyHuiban Researchers API
  slug: myhuiban-com-researchers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myhuiban-com/openapi/myhuiban-com-researchers-api-openapi.yml
- filename: myhuiban-com-statistics-api-openapi.yml
  format: yaml
  label: MyHuiban Statistics API
  slug: myhuiban-com-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myhuiban-com/openapi/myhuiban-com-statistics-api-openapi.yml
consequence_counts:
  read: 8
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MyHuiban Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'MyHuiban exposes 9 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MyHuiban
provider_slug: myhuiban-com
slug: myhuiban-com-agentic-access
source_filename: myhuiban-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/myhuiban-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    acting: 1\n    connected: 8\n  by_consequence:\n    write: 1\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /api/login\n  method: post\n  operationId: login\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/conferences\n  method: get\n  operationId: searchConferences\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/conferences/rankings/{ranking}\n  method: get\n  operationId: listConferences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/conferences/{id}\n  method: get\n  operationId: getConference\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/journals\n  method: get\n  operationId: searchJournals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/journals/rankings/{ranking}\n  method: get\n  operationId: listJournals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/journals/{id}\n\
  \  method: get\n  operationId: getJournal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/researchers/{id}\n  method: get\n  operationId: getResearcher\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/statistics\n  method: get\n  operationId: getStatistics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/myhuiban-com/agentic-access/myhuiban-com-agentic-access.yml
summary_line: 9 operations · 1 acting
tags:
- Conferences
- Indexing
- Academic
- Data
---
