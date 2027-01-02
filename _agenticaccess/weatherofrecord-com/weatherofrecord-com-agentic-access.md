---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 6
api_specs:
- filename: weatherofrecord-com-forecast-api-openapi.yml
  format: yaml
  label: Weather of Record Forecast API
  slug: weatherofrecord-com-forecast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weatherofrecord-com/openapi/weatherofrecord-com-forecast-api-openapi.yml
- filename: weatherofrecord-com-keys-api-openapi.yml
  format: yaml
  label: Weather of Record Keys API
  slug: weatherofrecord-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weatherofrecord-com/openapi/weatherofrecord-com-keys-api-openapi.yml
- filename: weatherofrecord-com-lookups-api-openapi.yml
  format: yaml
  label: Weather of Record Lookups API
  slug: weatherofrecord-com-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weatherofrecord-com/openapi/weatherofrecord-com-lookups-api-openapi.yml
- filename: weatherofrecord-com-openapi-json-api-openapi.yml
  format: yaml
  label: Weather of Record Openapi.json API
  slug: weatherofrecord-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weatherofrecord-com/openapi/weatherofrecord-com-openapi-json-api-openapi.yml
- filename: weatherofrecord-com-storms-api-openapi.yml
  format: yaml
  label: Weather of Record Storms API
  slug: weatherofrecord-com-storms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weatherofrecord-com/openapi/weatherofrecord-com-storms-api-openapi.yml
consequence_counts:
  read: 6
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Weather of Record Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Weather of Record exposes 10 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Weather of Record
provider_slug: weatherofrecord-com
slug: weatherofrecord-com-agentic-access
source_filename: weatherofrecord-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/weatherofrecord-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    acting: 4\n    connected: 6\n  by_consequence:\n    write: 4\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/keys\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/keys/confirm/{req_id}/{exp}/{sig}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/keys/confirm/{req_id}/{exp}/{sig}\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/lookups\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/lookups/{lookup_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/openapi.json\n  method: get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/forecast\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/forecast\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/storms\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/storms/{state}/{county}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/weatherofrecord-com/agentic-access/weatherofrecord-com-agentic-access.yml
summary_line: 10 operations · 4 acting
tags:
- Weather
- Records
- Data
- Insurance
---
