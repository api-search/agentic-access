---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 20
api_specs:
- filename: milemaker-com-asset-trace-management-api-openapi.yml
  format: yaml
  label: MileMaker Asset Trace Management API
  slug: milemaker-com-asset-trace-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/milemaker-com/openapi/milemaker-com-asset-trace-management-api-openapi.yml
- filename: milemaker-com-avoidareas-api-openapi.yml
  format: yaml
  label: MileMaker Avoid Areas API
  slug: milemaker-com-avoidareas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/milemaker-com/openapi/milemaker-com-avoidareas-api-openapi.yml
- filename: milemaker-com-cached-route-plan-api-openapi.yml
  format: yaml
  label: MileMaker Cached Route Plan API
  slug: milemaker-com-cached-route-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/milemaker-com/openapi/milemaker-com-cached-route-plan-api-openapi.yml
- filename: milemaker-com-content-api-openapi.yml
  format: yaml
  label: MileMaker Content API
  slug: milemaker-com-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/milemaker-com/openapi/milemaker-com-content-api-openapi.yml
- filename: milemaker-com-locations-api-openapi.yml
  format: yaml
  label: MileMaker Locations API
  slug: milemaker-com-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/milemaker-com/openapi/milemaker-com-locations-api-openapi.yml
- filename: milemaker-com-route-planning-api-openapi.yml
  format: yaml
  label: MileMaker Route Planning API
  slug: milemaker-com-route-planning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/milemaker-com/openapi/milemaker-com-route-planning-api-openapi.yml
- filename: milemaker-com-route-reconstruction-api-openapi.yml
  format: yaml
  label: MileMaker Route Reconstruction API
  slug: milemaker-com-route-reconstruction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/milemaker-com/openapi/milemaker-com-route-reconstruction-api-openapi.yml
consequence_counts:
  read: 20
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MileMaker Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 41
overview: 'MileMaker exposes 41 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read and 21 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MileMaker
provider_slug: milemaker-com
slug: milemaker-com-agentic-access
source_filename: milemaker-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/milemaker-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 41\n  by_action_class:\n    acting: 21\n    connected: 20\n  by_consequence:\n    write: 21\n    read: 20\n  human_in_the_loop_required: 0\noperations:\n- path: /routing/plan/batch\n  method: post\n  operationId: createRoutePlanBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /routing/plan/batch\n  method: get\n  operationId: getRoutePlanBatchList\n  x-agentic-access:\n \
  \   action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /routing/plan/batch/{batchId}\n  method: get\n  operationId: getRoutePlanBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /routing/plan/batch/{batchId}\n  method: patch\n  operationId: updateRoutePlanBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /routing/plan/batch/{batchId}\n  method: delete\n  operationId: deleteRoutePlanBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /routing/plan/batch/{batchId}/cancel\n  method: put\n  operationId: cancelRoutePlanBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /routing/plan\n  method: post\n  operationId: PlanRoute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /routing/basic-plan\n  method: post\n  operationId: BasicPlanRoute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n \
  \   token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /routing/reconstruct\n  method: post\n  operationId: ReconstructRoute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /routing/plan/matrix\n  method: post\n  operationId: createMatrix\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /routing/plan/matrix\n  method: get\n  operationId: getMatrixList\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /routing/plan/matrix/{matrixId}\n  method: get\n  operationId: getMatrix\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /routing/plan/matrix/{matrixId}\n  method: delete\n  operationId: deleteMatrix\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /routing/cache/{id}\n  method: get\n  operationId: getCachedRoutePlan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /location/search\n  method: get\n  operationId: FreeTextSearch\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /location/search-by-address\n  method: get\n  operationId: SearchLocationByParameters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /location/search-by-coordinates\n  method: get\n  operationId: SearchByCoordinates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /asset-trace/import-file\n  method: post\n  operationId: importAssetTraceFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /asset-trace\n  method:\
  \ get\n  operationId: getAssetTraces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /asset-trace\n  method: post\n  operationId: createAssetTrace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /asset-trace/{traceId}\n  method: get\n  operationId: getAssetTrace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /asset-trace/{traceId}\n  method: delete\n  operationId: deleteAssetTrace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /asset-trace/{traceId}/get-original-trace\n  method: get\n  operationId: getOriginalTrace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /asset-trace/{traceId}/items\n  method: get\n  operationId: getAssetTraceItemsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /content/locations\n  method: post\n  operationId: createCustomLocation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /content/locations\n  method: get\n\
  \  operationId: getCustomLocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /content/locations/{locationId}\n  method: get\n  operationId: getCustomLocation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /content/locations/{locationId}\n  method: put\n  operationId: updateCustomLocation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /content/locations/{locationId}\n  method: delete\n  operationId: deleteCustomLocation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n \
  \   token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /content/locations/page\n  method: get\n  operationId: getCustomLocationPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /content/locations/search\n  method: get\n  operationId: searchCustomLocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /content/locations/group\n  method: post\n  operationId: createGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /content/locations/group\n\
  \  method: get\n  operationId: getGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /content/locations/group/{groupId}\n  method: put\n  operationId: updateGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /content/locations/group/{groupId}\n  method: get\n  operationId: getGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /content/locations/group/{groupId}\n  method: delete\n  operationId: deleteGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n \
  \     max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /content/areas\n  method: post\n  operationId: createAvoidArea\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /content/areas\n  method: get\n  operationId: listAvoidAreas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /content/areas/{id}\n  method: get\n  operationId: getAvoidArea\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /content/areas/{id}\n  method: put\n  operationId: updateAvoidArea\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /content/areas/{id}\n  method: delete\n  operationId: deleteAvoidArea\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/milemaker-com/agentic-access/milemaker-com-agentic-access.yml
summary_line: 41 operations · 21 acting
tags:
- Logistics
- Transportation
- Routing
- Mileage
- Trucking
---
