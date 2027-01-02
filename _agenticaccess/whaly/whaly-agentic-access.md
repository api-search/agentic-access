---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 24
api_specs:
- filename: whaly-cdn-api-openapi.yml
  format: yaml
  label: Whaly CDN API
  slug: whaly-cdn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whaly/openapi/whaly-cdn-api-openapi.yml
- filename: whaly-documents-api-openapi.yml
  format: yaml
  label: Whaly Documents API
  slug: whaly-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whaly/openapi/whaly-documents-api-openapi.yml
- filename: whaly-exports-api-openapi.yml
  format: yaml
  label: Whaly Exports API
  slug: whaly-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whaly/openapi/whaly-exports-api-openapi.yml
- filename: whaly-object-events-api-openapi.yml
  format: yaml
  label: Whaly Object Events API
  slug: whaly-object-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whaly/openapi/whaly-object-events-api-openapi.yml
- filename: whaly-object-storage-api-openapi.yml
  format: yaml
  label: Whaly Object Storage API
  slug: whaly-object-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whaly/openapi/whaly-object-storage-api-openapi.yml
- filename: whaly-objects-api-openapi.yml
  format: yaml
  label: Whaly Objects API
  slug: whaly-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whaly/openapi/whaly-objects-api-openapi.yml
- filename: whaly-partner-portals-api-openapi.yml
  format: yaml
  label: Whaly Partner Portals API
  slug: whaly-partner-portals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whaly/openapi/whaly-partner-portals-api-openapi.yml
- filename: whaly-roles-api-openapi.yml
  format: yaml
  label: Whaly Roles API
  slug: whaly-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whaly/openapi/whaly-roles-api-openapi.yml
- filename: whaly-user-attributes-api-openapi.yml
  format: yaml
  label: Whaly User Attributes API
  slug: whaly-user-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whaly/openapi/whaly-user-attributes-api-openapi.yml
- filename: whaly-warehouses-api-openapi.yml
  format: yaml
  label: Whaly Warehouses API
  slug: whaly-warehouses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whaly/openapi/whaly-warehouses-api-openapi.yml
consequence_counts:
  read: 24
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Whaly Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 37
overview: 'Whaly exposes 37 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read and 13 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Whaly
provider_slug: whaly
slug: whaly-agentic-access
source_filename: whaly-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/whaly-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 37\n  by_action_class:\n    connected: 24\n    acting: 13\n  by_consequence:\n    read: 24\n    write: 13\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/cdn/{cdnId}/files/{fileName}\n  method: head\n  operationId: CdnController_headFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cdn/{cdnId}/files/{fileName}\n  method: put\n  operationId: CdnController_putFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/documents\n  method: get\n  operationId: DocumentsController_listAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/documents\n  method: post\n  operationId: DocumentsController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/documents/{documentId}\n  method: get\n  operationId: DocumentsController_findOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/documents/{documentId}\n\
  \  method: put\n  operationId: DocumentsController_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/documents/{documentId}\n  method: delete\n  operationId: DocumentsController_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/exports\n  method: get\n  operationId: ExportsController_listAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/exports/{exportId}\n  method: get\n  operationId: ExportsController_findOne\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/exports/{exportId}/runs\n  method: get\n  operationId: ExportsController_listRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/exports/{exportId}/runs\n  method: post\n  operationId: ExportsController_startRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/exports/{exportId}/runs/{runId}\n  method: get\n  operationId: ExportsController_findRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/exports/{exportId}/runs/{runId}/cancel\n  method: post\n  operationId: ExportsController_cancelRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/objects/{objectId}/events\n  method: get\n  operationId: ObjectEventsController_listAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/objects/{objectId}/events\n  method: post\n  operationId: ObjectEventsController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/objects/{objectId}/events/{eventId}\n  method: get\n  operationId: ObjectEventsController_findOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/objects/{objectId}/events/{eventId}\n  method: put\n  operationId: ObjectEventsController_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/objects/{objectId}/events/{eventId}\n  method: delete\n  operationId: ObjectEventsController_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n  \
  \    - abnormal\n      - high-value\n    audit: required\n- path: /v1/object-storages\n  method: get\n  operationId: ObjectStoragesController_listAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/object-storages/{objectStorageId}\n  method: get\n  operationId: ObjectStoragesController_findOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/object-storages/{objectStorageId}/upload\n  method: post\n  operationId: ObjectStoragesController_upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/object-storages/{objectStorageId}/download\n\
  \  method: get\n  operationId: ObjectStoragesController_download\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/objects\n  method: get\n  operationId: ObjectsController_listAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/objects/{objectId}\n  method: get\n  operationId: ObjectsController_findOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner-portals\n  method: get\n  operationId: PortalsController_listAllPortals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner-portals/{portalId}\n  method: get\n  operationId: PortalsController_findOnePortal\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner-portals/{portalId}/users\n  method: get\n  operationId: PortalsController_listAllPortalUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner-portals/{portalId}/users\n  method: post\n  operationId: PortalsController_createPortalUsers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner-portals/{portalId}/users/{userId}\n  method: get\n  operationId: PortalsController_findOnePortalUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner-portals/{portalId}/users/{userId}\n  method: delete\n  operationId: PortalsController_deleteOnePortalUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/roles\n  method: get\n  operationId: RolesController_listAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/roles/{roleId}\n  method: get\n  operationId: RolesController_findOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/user-attributes\n  method: get\n  operationId: UserAttributesController_listAll\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/user-attributes/{userAttributeId}\n  method: get\n  operationId: UserAttributesController_findOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/warehouses\n  method: get\n  operationId: WarehousesController_listAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/warehouses/{warehouseId}\n  method: get\n  operationId: WarehousesController_findOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/warehouses/{warehouseId}/persistence-engine/run\n  method: post\n  operationId: WarehousesController_runPersistenceEngine\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/whaly/agentic-access/whaly-agentic-access.yml
summary_line: 37 operations · 13 acting
tags:
- Company
- Analytics
- Business Intelligence
- Sales
- Revenue Intelligence
- Retail
- Data Warehouse
- Embedded Analytics
---
