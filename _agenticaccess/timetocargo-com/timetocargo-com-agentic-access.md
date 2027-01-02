---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 9
api_specs:
- filename: timetocargo-com-companies-api-openapi.yml
  format: yaml
  label: TimeToCargo Companies API
  slug: timetocargo-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timetocargo-com/openapi/timetocargo-com-companies-api-openapi.yml
- filename: timetocargo-com-shipments-api-openapi.yml
  format: yaml
  label: TimeToCargo Shipments API
  slug: timetocargo-com-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timetocargo-com/openapi/timetocargo-com-shipments-api-openapi.yml
- filename: timetocargo-com-tracking-api-openapi.yml
  format: yaml
  label: TimeToCargo Tracking API
  slug: timetocargo-com-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timetocargo-com/openapi/timetocargo-com-tracking-api-openapi.yml
- filename: timetocargo-com-tracking-batch-api-openapi.yml
  format: yaml
  label: TimeToCargo Tracking Batch API
  slug: timetocargo-com-tracking-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timetocargo-com/openapi/timetocargo-com-tracking-batch-api-openapi.yml
- filename: timetocargo-com-webhooks-api-openapi.yml
  format: yaml
  label: TimeToCargo Webhooks API
  slug: timetocargo-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timetocargo-com/openapi/timetocargo-com-webhooks-api-openapi.yml
- filename: timetocargo-com-api-key-api-openapi.yml
  format: yaml
  label: TimeToCargo API Key API
  slug: timetocargo-com-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timetocargo-com/openapi/timetocargo-com-api-key-api-openapi.yml
consequence_counts:
  physical: 3
  read: 9
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TimeToCargo Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v2/shipments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v2/shipments/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/webhooks/{id}/test
operation_count: 16
overview: 'TimeToCargo exposes 16 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read, 4 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TimeToCargo
provider_slug: timetocargo-com
slug: timetocargo-com-agentic-access
source_filename: timetocargo-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: generated\nsource: openapi/timetocargo-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 9\n    acting: 7\n  by_consequence:\n    read: 9\n    write: 4\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v2/companies\n  method: get\n  operationId: CompaniesV2Controller_getCompaniesList_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/tracking/batch\n  method: post\n  operationId: MultipleTrackingPublicV2Controller_multipleContainerTracking_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/tracking/batch\n  method: get\n  operationId: MultipleTrackingPublicV2Controller_getContainerTrackingStatus_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/tracking\n  method: get\n  operationId: SingleTrackingPublicV2Controller_singleContainerTracking_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/shipments\n  method: get\n  operationId: ShipmentPublicV2Controller_getShipments_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/shipments\n  method:\
  \ delete\n  operationId: ShipmentPublicV2Controller_removeShipments_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/shipments/{id}\n  method: patch\n  operationId: ShipmentPublicV2Controller_updateShipment_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/apikey\n  method: get\n  operationId: ApiKeyV2Controller_getApiKeyInfo_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/webhook-event-types\n  method: get\n  operationId: WebhooksPublicV2Controller_getEventTypes_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/webhook-notifications\n  method: get\n  operationId: WebhooksPublicV2Controller_listNotifications_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/webhooks\n  method: post\n  operationId: WebhooksPublicV2Controller_create_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/webhooks\n  method: get\n  operationId:\
  \ WebhooksPublicV2Controller_list_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/webhooks/{id}\n  method: get\n  operationId: WebhooksPublicV2Controller_get_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/webhooks/{id}\n  method: patch\n  operationId: WebhooksPublicV2Controller_update_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/webhooks/{id}\n  method: delete\n  operationId: WebhooksPublicV2Controller_delete_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/webhooks/{id}/test\n  method: post\n  operationId: WebhooksPublicV2Controller_test_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/timetocargo-com/agentic-access/timetocargo-com-agentic-access.yml
summary_line: 16 operations · 7 acting
tags:
- Company
- Logistics
- Container Tracking
- Freight Visibility
---
