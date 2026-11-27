---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 23
api_specs:
- filename: climate-fieldview-fields-api-openapi.yml
  format: yaml
  label: Climate FieldView Fields API
  slug: climate-fieldview-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climate-fieldview/openapi/climate-fieldview-fields-api-openapi.yml
- filename: climate-fieldview-boundaries-api-openapi.yml
  format: yaml
  label: Climate FieldView Boundaries API
  slug: climate-fieldview-boundaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climate-fieldview/openapi/climate-fieldview-boundaries-api-openapi.yml
- filename: climate-fieldview-exports-api-openapi.yml
  format: yaml
  label: Climate FieldView Exports API
  slug: climate-fieldview-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climate-fieldview/openapi/climate-fieldview-exports-api-openapi.yml
- filename: climate-fieldview-farmorganizations-api-openapi.yml
  format: yaml
  label: Climate FieldView Farm Organizations API
  slug: climate-fieldview-farmorganizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climate-fieldview/openapi/climate-fieldview-farmorganizations-api-openapi.yml
- filename: climate-fieldview-layers-api-openapi.yml
  format: yaml
  label: Climate FieldView Layers API
  slug: climate-fieldview-layers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climate-fieldview/openapi/climate-fieldview-layers-api-openapi.yml
- filename: climate-fieldview-operations-api-openapi.yml
  format: yaml
  label: Climate FieldView Operations API
  slug: climate-fieldview-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climate-fieldview/openapi/climate-fieldview-operations-api-openapi.yml
- filename: climate-fieldview-resourceowners-api-openapi.yml
  format: yaml
  label: Climate FieldView Resource Owners API
  slug: climate-fieldview-resourceowners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climate-fieldview/openapi/climate-fieldview-resourceowners-api-openapi.yml
- filename: climate-fieldview-uploads-api-openapi.yml
  format: yaml
  label: Climate FieldView Uploads API
  slug: climate-fieldview-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climate-fieldview/openapi/climate-fieldview-uploads-api-openapi.yml
consequence_counts:
  read: 23
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Climate FieldView Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 28
overview: 'Climate FieldView exposes 28 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Climate FieldView
provider_slug: climate-fieldview
slug: climate-fieldview-agentic-access
source_filename: climate-fieldview-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/climate-fieldview-boundaries-api-openapi.yml, openapi/climate-fieldview-exports-api-openapi.yml,\n  openapi/climate-fieldview-farmorganizations-api-openapi.yml, openapi/climate-fieldview-fields-api-openapi.yml,\n  openapi/climate-fieldview-layers-api-openapi.yml, openapi/climate-fieldview-operations-api-openapi.yml,\n  openapi/climate-fieldview-resourceowners-api-openapi.yml, openapi/climate-fieldview-uploads-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    connected: 23\n    acting: 5\n  by_consequence:\n    read: 23\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /v4/boundaries/{boundaryId}\n  method: get\n  operationId:\
  \ fetchBoundaryById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - fields:read\n    - platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/boundaries/query\n  method: post\n  operationId: fetchBoundaries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - fields:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/boundaries\n  method: post\n  operationId: uploadBoundary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - boundaries:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/exports\n  method: post\n  operationId: postExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    scope:\n    - exports:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/exports/{exportId}/status\n  method: get\n  operationId: fetchExportStatusById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - exports:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/exports/{exportId}/contents\n  method: get\n  operationId: fetchExportContentsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - exports:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/farmOrganizations/{farmOrganizationType}/{farmOrganizationId}\n  method: get\n  operationId: fetchFarmOrganizationByTypeAndId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    scope:\n    - farmOrganizations:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/fields\n  method: get\n  operationId: fetchFields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - fields:read\n    - platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/fields/{fieldId}\n  method: get\n  operationId: fetchFieldById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - fields:read\n    - platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/layers/scoutingObservations\n  method: get\n  operationId: getV4LayersScoutingObservations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - platform\n    - scouting:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/layers/scoutingObservations/{scoutingObservationId}\n  method: get\n  operationId:\
  \ getV4LayersScoutingObservationsByScoutingObservationId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - platform\n    - scouting:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/layers/scoutingObservations/{scoutingObservationId}/attachments\n  method: get\n  operationId: getV4LayersScoutingObservationsByScoutingObservationIdAttachments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - platform\n    - scouting:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/layers/scoutingObservations/{scoutingObservationId}/attachments/{attachmentId}/contents\n  method: get\n  operationId: getV4LayersScoutingObservationsByScoutingObservationIdAttachmentsByAttachmentIdContents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - platform\n    - scouting:read\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v4/layers/asPlanted\n  method: get\n  operationId: getV4LayersAsPlanted\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - asPlanted:read\n    - platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/layers/asPlanted/{activityId}/contents\n  method: get\n  operationId: getV4LayersAsPlantedByActivityIdContents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - asPlanted:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/layers/asPlanted/{activityId}\n  method: get\n  operationId: getV4LayersAsPlantedByActivityId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - asPlanted:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/layers/asApplied\n  method: get\n  operationId: getV4LayersAsApplied\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - asApplied:read\n    - platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/layers/asApplied/{activityId}/contents\n  method: get\n  operationId: getV4LayersAsAppliedByActivityIdContents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - asApplied:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/layers/asApplied/{activityId}\n  method: get\n  operationId: getV4LayersAsAppliedByActivityId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - asApplied:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/layers/asHarvested\n  method: get\n  operationId: getV4LayersAsHarvested\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - asHarvested:read\n    - platform\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/layers/asHarvested/{activityId}/contents\n  method: get\n  operationId: getV4LayersAsHarvestedByActivityIdContents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - asHarvested:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/layers/asHarvested/{activityId}\n  method: get\n  operationId: getV4LayersAsHarvestedByActivityId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - asHarvested:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/operations/all\n  method: get\n  operationId: fetchOperations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - operations:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/resourceOwners/{resourceOwnerId}\n  method: get\n  operationId: getResourceOwner\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - platform\n    - resourceOwners:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/uploads\n  method: post\n  operationId: postUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - asApplied:write\n    - asHarvested:write\n    - asPlanted:write\n    - fields:write\n    - imagery:write\n    - platform\n    - rx:write\n    - standCount:write\n    - weedCount:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/uploads/{uploadId}\n  method: put\n  operationId: chunkedUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - asApplied:write\n    - asHarvested:write\n    - asPlanted:write\n\
  \    - fields:write\n    - imagery:write\n    - platform\n    - rx:write\n    - soil:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/uploads/{uploadId}/status\n  method: get\n  operationId: fetchUploadStatusById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - asApplied:write\n    - asHarvested:write\n    - asPlanted:write\n    - fields:write\n    - imagery:write\n    - platform\n    - rx:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/uploads/status/query\n  method: post\n  operationId: fetchUploadStatuses\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - asApplied:write\n    - asHarvested:write\n    - asPlanted:write\n    - fields:write\n    - imagery:write\n    - platform\n    - rx:write\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/climate-fieldview/agentic-access/climate-fieldview-agentic-access.yml
summary_line: 28 operations · 5 acting
tags:
- Agriculture
- Bayer
- Crop Data
- Field Boundaries
- Harvest
- OAuth
- Planting
- Precision Agriculture
- AgTech
- Authentication
---
