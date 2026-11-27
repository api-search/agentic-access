---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 33
api_specs:
- filename: car-api-account-api-openapi.yml
  format: yaml
  label: Car API (carapi.app) Account API
  slug: car-api-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/car-api/openapi/car-api-account-api-openapi.yml
- filename: car-api-auth-api-openapi.yml
  format: yaml
  label: Car API (carapi.app) Auth API
  slug: car-api-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/car-api/openapi/car-api-auth-api-openapi.yml
- filename: car-api-bodies-api-openapi.yml
  format: yaml
  label: Car API (carapi.app) Bodies API
  slug: car-api-bodies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/car-api/openapi/car-api-bodies-api-openapi.yml
- filename: car-api-colors-exterior-api-openapi.yml
  format: yaml
  label: Car API (carapi.app) Colors (Exterior) API
  slug: car-api-colors-exterior-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/car-api/openapi/car-api-colors-exterior-api-openapi.yml
- filename: car-api-colors-interior-api-openapi.yml
  format: yaml
  label: Car API (carapi.app) Colors (Interior) API
  slug: car-api-colors-interior-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/car-api/openapi/car-api-colors-interior-api-openapi.yml
- filename: car-api-data-feeds-api-openapi.yml
  format: yaml
  label: Car API (carapi.app) Data Feeds API
  slug: car-api-data-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/car-api/openapi/car-api-data-feeds-api-openapi.yml
- filename: car-api-engines-api-openapi.yml
  format: yaml
  label: Car API (carapi.app) Engines API
  slug: car-api-engines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/car-api/openapi/car-api-engines-api-openapi.yml
- filename: car-api-makes-api-openapi.yml
  format: yaml
  label: Car API (carapi.app) Makes API
  slug: car-api-makes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/car-api/openapi/car-api-makes-api-openapi.yml
- filename: car-api-mileages-api-openapi.yml
  format: yaml
  label: Car API (carapi.app) Mileages API
  slug: car-api-mileages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/car-api/openapi/car-api-mileages-api-openapi.yml
- filename: car-api-models-api-openapi.yml
  format: yaml
  label: Car API (carapi.app) Models API
  slug: car-api-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/car-api/openapi/car-api-models-api-openapi.yml
- filename: car-api-trims-api-openapi.yml
  format: yaml
  label: Car API (carapi.app) Trims API
  slug: car-api-trims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/car-api/openapi/car-api-trims-api-openapi.yml
- filename: car-api-vehicle-attributes-api-openapi.yml
  format: yaml
  label: Car API (carapi.app) Vehicle Attributes API
  slug: car-api-vehicle-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/car-api/openapi/car-api-vehicle-attributes-api-openapi.yml
- filename: car-api-vin-decoder-api-openapi.yml
  format: yaml
  label: Car API (carapi.app) Vin Decoder API
  slug: car-api-vin-decoder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/car-api/openapi/car-api-vin-decoder-api-openapi.yml
- filename: car-api-years-api-openapi.yml
  format: yaml
  label: Car API (carapi.app) Years API
  slug: car-api-years-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/car-api/openapi/car-api-years-api-openapi.yml
- filename: car-api-license-plate-api-openapi.yml
  format: yaml
  label: Car API (carapi.app) License Plate API
  slug: car-api-license-plate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/car-api/openapi/car-api-license-plate-api-openapi.yml
- filename: car-api-obd-codes-api-openapi.yml
  format: yaml
  label: Car API (carapi.app) OBD Codes API
  slug: car-api-obd-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/car-api/openapi/car-api-obd-codes-api-openapi.yml
- filename: car-api-sub-models-api-openapi.yml
  format: yaml
  label: Car API (carapi.app) Sub Models API
  slug: car-api-sub-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/car-api/openapi/car-api-sub-models-api-openapi.yml
consequence_counts:
  read: 33
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Car API (carapi.app) Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 34
overview: 'Car API (carapi.app) exposes 34 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 33 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Car API (carapi.app)
provider_slug: car-api
slug: car-api-agentic-access
source_filename: car-api-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/car-api-account-api-openapi.yml, openapi/car-api-auth-api-openapi.yml, openapi/car-api-bodies-api-openapi.yml,\n  openapi/car-api-colors-exterior-api-openapi.yml, openapi/car-api-colors-interior-api-openapi.yml,\n  openapi/car-api-data-feeds-api-openapi.yml, openapi/car-api-engines-api-openapi.yml, openapi/car-api-license-plate-api-openapi.yml,\n  openapi/car-api-makes-api-openapi.yml, openapi/car-api-mileages-api-openapi.yml, openapi/car-api-models-api-openapi.yml,\n  openapi/car-api-obd-codes-api-openapi.yml, openapi/car-api-sub-models-api-openapi.yml, openapi/car-api-trims-api-openapi.yml,\n  openapi/car-api-vehicle-attributes-api-openapi.yml, openapi/car-api-vin-decoder-api-openapi.yml,\n  openapi/car-api-years-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n\
  \  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 34\n  by_action_class:\n    connected: 33\n    acting: 1\n  by_consequence:\n    read: 33\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/account/requests\n  method: get\n  operationId: account:requests:get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account/requests-today\n  method: get\n  operationId: account:requeststoday:get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/login\n  method: post\n  operationId: auth:api:post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/bodies\n  method: get\n  operationId: makemodeltrimbodies:index:get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/bodies/v2\n  method: get\n  operationId: makemodeltrimbodies:index2:get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/exterior-colors\n  method: get\n  operationId: makemodeltrimexteriorcolors:index:get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/exterior-colors/v2\n  method: get\n  operationId: makemodeltrimexteriorcolors:index2:get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n  \
  \  audit: none\n- path: /api/interior-colors\n  method: get\n  operationId: makemodeltriminteriorcolors:index:get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/interior-colors/v2\n  method: get\n  operationId: makemodeltriminteriorcolors:index2:get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/data-feeds/download\n  method: get\n  operationId: datafeeds:download:get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/data-feeds/last-updated\n  method: get\n  operationId: datafeeds:lastupdated:get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/engines\n\
  \  method: get\n  operationId: makemodeltrimengines:index:get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/engines/v2\n  method: get\n  operationId: makemodeltrimengines:index2:get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/license-plate\n  method: get\n  operationId: licenseplate:index:get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/makes\n  method: get\n  operationId: makes:index:get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/makes/powersports\n  method: get\n  operationId: makes:powersports:get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/makes/v2\n  method: get\n  operationId: makes:index2:get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mileages\n  method: get\n  operationId: makemodeltrimmileages:index:get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mileages/v2\n  method: get\n  operationId: makemodeltrimmileages:index2:get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/models\n  method: get\n  operationId: makemodels:index:get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /api/models/powersports\n  method: get\n  operationId: oemmakemodels:powersports:get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/models/v2\n  method: get\n  operationId: oemmakemodels:index:get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/obd-codes\n  method: get\n  operationId: obdcodes:index:get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/obd-codes/{code}\n  method: get\n  operationId: obdcodes:code:get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/submodels/v2\n  method: get\n  operationId: oemmakemodelsubmodels:index:get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/trims\n  method: get\n  operationId: makemodeltrims:index:get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/trims/v2\n  method: get\n  operationId: oemtrims:index:get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/trims/v2/{id}\n  method: get\n  operationId: oemtrims:view:get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/trims/{id}\n  method: get\n  operationId: makemodeltrims:view:get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/vehicle-attributes\n  method: get\n  operationId: vehicleattributes:display:get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/vin/{vin}\n  method: get\n  operationId: vindecoder:index:get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/years\n  method: get\n  operationId: years:index:get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/years/powersports\n  method: get\n  operationId: years:powersports:get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/years/v2\n  method: get\n  operationId: years:index2:get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/car-api/agentic-access/car-api-agentic-access.yml
summary_line: 34 operations · 1 acting
tags:
- Automobiles
- Automotive Data
- Cars
- License Plate Decoder
- OBD-II
- Power-Sports
- Vehicle API
- Vehicle Specifications
- Vehicles
- VIN Decoding
---
