---
acting_count: 0
action_class_counts:
  connected: 17
api_specs:
- filename: getfreecarcheck-co-uk-defects-api-openapi.yml
  format: yaml
  label: GetFreeCarCheck Defects API
  slug: getfreecarcheck-co-uk-defects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfreecarcheck-co-uk/openapi/getfreecarcheck-co-uk-defects-api-openapi.yml
- filename: getfreecarcheck-co-uk-emissions-api-openapi.yml
  format: yaml
  label: GetFreeCarCheck Emissions API
  slug: getfreecarcheck-co-uk-emissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfreecarcheck-co-uk/openapi/getfreecarcheck-co-uk-emissions-api-openapi.yml
- filename: getfreecarcheck-co-uk-mileage-api-openapi.yml
  format: yaml
  label: GetFreeCarCheck Mileage API
  slug: getfreecarcheck-co-uk-mileage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfreecarcheck-co-uk/openapi/getfreecarcheck-co-uk-mileage-api-openapi.yml
- filename: getfreecarcheck-co-uk-models-api-openapi.yml
  format: yaml
  label: GetFreeCarCheck Models API
  slug: getfreecarcheck-co-uk-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfreecarcheck-co-uk/openapi/getfreecarcheck-co-uk-models-api-openapi.yml
- filename: getfreecarcheck-co-uk-national-api-openapi.yml
  format: yaml
  label: GetFreeCarCheck National API
  slug: getfreecarcheck-co-uk-national-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfreecarcheck-co-uk/openapi/getfreecarcheck-co-uk-national-api-openapi.yml
- filename: getfreecarcheck-co-uk-rankings-api-openapi.yml
  format: yaml
  label: GetFreeCarCheck Rankings API
  slug: getfreecarcheck-co-uk-rankings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfreecarcheck-co-uk/openapi/getfreecarcheck-co-uk-rankings-api-openapi.yml
- filename: getfreecarcheck-co-uk-recalls-api-openapi.yml
  format: yaml
  label: GetFreeCarCheck Recalls API
  slug: getfreecarcheck-co-uk-recalls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfreecarcheck-co-uk/openapi/getfreecarcheck-co-uk-recalls-api-openapi.yml
- filename: getfreecarcheck-co-uk-reliability-api-openapi.yml
  format: yaml
  label: GetFreeCarCheck Reliability API
  slug: getfreecarcheck-co-uk-reliability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfreecarcheck-co-uk/openapi/getfreecarcheck-co-uk-reliability-api-openapi.yml
- filename: getfreecarcheck-co-uk-tax-api-openapi.yml
  format: yaml
  label: GetFreeCarCheck Tax API
  slug: getfreecarcheck-co-uk-tax-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfreecarcheck-co-uk/openapi/getfreecarcheck-co-uk-tax-api-openapi.yml
- filename: getfreecarcheck-co-uk-usage-api-openapi.yml
  format: yaml
  label: GetFreeCarCheck Usage API
  slug: getfreecarcheck-co-uk-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfreecarcheck-co-uk/openapi/getfreecarcheck-co-uk-usage-api-openapi.yml
- filename: getfreecarcheck-co-uk-vehicles-api-openapi.yml
  format: yaml
  label: GetFreeCarCheck Vehicles API
  slug: getfreecarcheck-co-uk-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfreecarcheck-co-uk/openapi/getfreecarcheck-co-uk-vehicles-api-openapi.yml
- filename: getfreecarcheck-co-uk-zones-api-openapi.yml
  format: yaml
  label: GetFreeCarCheck Zones API
  slug: getfreecarcheck-co-uk-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfreecarcheck-co-uk/openapi/getfreecarcheck-co-uk-zones-api-openapi.yml
consequence_counts:
  read: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: GetFreeCarCheck Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'GetFreeCarCheck exposes 17 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GetFreeCarCheck
provider_slug: getfreecarcheck-co-uk
slug: getfreecarcheck-co-uk-agentic-access
source_filename: getfreecarcheck-co-uk-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: generated\nsource: openapi/getfreecarcheck-co-uk-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 17\n  by_consequence:\n    read: 17\n  human_in_the_loop_required: 0\noperations:\n- path: /models\n  method: get\n  operationId: models\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /models/{make}\n  method: get\n  operationId: make\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /models/{make}/{model}\n  method: get\n  operationId: model\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reliability/{make}/{model}\n  method: get\n  operationId: reliability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /defects/{make}/{model}\n  method: get\n  operationId: defects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mileage/{make}/{model}\n  method: get\n  operationId: mileage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recalls/{make}/{model}\n  method: get\n  operationId: recalls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /emissions/{make}/{model}\n  method: get\n  operationId: emissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rankings\n  method: get\n  operationId: rankings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /national\n  method: get\n  operationId: national\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vehicles/{reg}\n  method: get\n  operationId: vehicle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vehicles/{reg}/mot\n  method: get\n  operationId: vehicle-mot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vehicles/{reg}/mileage\n  method: get\n  operationId: vehicle-mileage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vehicles/{reg}/check\n  method: get\n  operationId: vehicle-check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tax/ved\n  method: get\n  operationId: tax\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /zones\n  method: get\n  operationId: zones\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  operationId: usage\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/getfreecarcheck-co-uk/agentic-access/getfreecarcheck-co-uk-agentic-access.yml
summary_line: 17 operations
tags:
- Vehicle History
- MOT Checks
- Emissions
- Vehicle Tax
- Safety Recalls
- Reliability Index
---
