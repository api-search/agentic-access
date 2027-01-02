---
acting_count: 0
action_class_counts:
  connected: 16
api_specs:
- filename: whichtrim-com-advisories-api-openapi.yml
  format: yaml
  label: WhichTrim Advisories API
  slug: whichtrim-com-advisories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whichtrim-com/openapi/whichtrim-com-advisories-api-openapi.yml
- filename: whichtrim-com-bulletins-api-openapi.yml
  format: yaml
  label: WhichTrim Bulletins API
  slug: whichtrim-com-bulletins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whichtrim-com/openapi/whichtrim-com-bulletins-api-openapi.yml
- filename: whichtrim-com-compare-api-openapi.yml
  format: yaml
  label: WhichTrim Compare API
  slug: whichtrim-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whichtrim-com/openapi/whichtrim-com-compare-api-openapi.yml
- filename: whichtrim-com-grades-api-openapi.yml
  format: yaml
  label: WhichTrim Grades API
  slug: whichtrim-com-grades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whichtrim-com/openapi/whichtrim-com-grades-api-openapi.yml
- filename: whichtrim-com-meta-api-openapi.yml
  format: yaml
  label: WhichTrim Meta API
  slug: whichtrim-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whichtrim-com/openapi/whichtrim-com-meta-api-openapi.yml
- filename: whichtrim-com-recalls-api-openapi.yml
  format: yaml
  label: WhichTrim Recalls API
  slug: whichtrim-com-recalls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whichtrim-com/openapi/whichtrim-com-recalls-api-openapi.yml
- filename: whichtrim-com-trouble-codes-api-openapi.yml
  format: yaml
  label: WhichTrim Trouble codes API
  slug: whichtrim-com-trouble-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whichtrim-com/openapi/whichtrim-com-trouble-codes-api-openapi.yml
- filename: whichtrim-com-vehicles-api-openapi.yml
  format: yaml
  label: WhichTrim Vehicles API
  slug: whichtrim-com-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whichtrim-com/openapi/whichtrim-com-vehicles-api-openapi.yml
consequence_counts:
  read: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: WhichTrim Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'WhichTrim exposes 16 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: WhichTrim
provider_slug: whichtrim-com
slug: whichtrim-com-agentic-access
source_filename: whichtrim-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/whichtrim-com-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 16\n  by_consequence:\n    read: 16\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: getIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /meta\n  method: get\n  operationId: getMeta\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vehicles\n  method: get\n  operationId: listVehicles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vehicles/{id}\n  method: get\n  operationId: getVehicleById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vehicles/{make}/{model}/{year}\n  method: get\n  operationId: getVehicle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /compare\n  method: get\n  operationId: compare\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vin/{vin}\n  method: get\n\
  \  operationId: decodeVin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /grades\n  method: get\n  operationId: listGrades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /advisories\n  method: get\n  operationId: listAdvisories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recalls\n  method: get\n  operationId: listRecalls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recalls/{campaign}\n  method: get\n  operationId: getRecall\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n  \
  \  audit: none\n- path: /bulletins\n  method: get\n  operationId: listBulletins\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bulletins/{make}/{number}\n  method: get\n  operationId: getBulletin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dtc\n  method: get\n  operationId: listDtc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dtc/{code}\n  method: get\n  operationId: getDtc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/whichtrim-com/agentic-access/whichtrim-com-agentic-access.yml
summary_line: 16 operations
tags:
- Automotive
- Data
- VIN
- Recalls
---
