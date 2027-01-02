---
acting_count: 37
action_class_counts:
  acting: 37
  connected: 30
api_specs:
- filename: turno-assignments-api-openapi.yml
  format: yaml
  label: Turno Assignments API
  slug: turno-assignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turno/openapi/turno-assignments-api-openapi.yml
- filename: turno-blocked-dates-api-openapi.yml
  format: yaml
  label: Turno Blocked Dates API
  slug: turno-blocked-dates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turno/openapi/turno-blocked-dates-api-openapi.yml
- filename: turno-bookings-api-openapi.yml
  format: yaml
  label: Turno Bookings API
  slug: turno-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turno/openapi/turno-bookings-api-openapi.yml
- filename: turno-checklists-api-openapi.yml
  format: yaml
  label: Turno Checklists API
  slug: turno-checklists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turno/openapi/turno-checklists-api-openapi.yml
- filename: turno-cleaners-api-openapi.yml
  format: yaml
  label: Turno Cleaners API
  slug: turno-cleaners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turno/openapi/turno-cleaners-api-openapi.yml
- filename: turno-ext-1-0-api-openapi.yml
  format: yaml
  label: Turno Ext.1.0 API
  slug: turno-ext-1-0-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turno/openapi/turno-ext-1-0-api-openapi.yml
- filename: turno-oauth-api-openapi.yml
  format: yaml
  label: Turno OAuth API
  slug: turno-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turno/openapi/turno-oauth-api-openapi.yml
- filename: turno-problems-api-openapi.yml
  format: yaml
  label: Turno Problems API
  slug: turno-problems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turno/openapi/turno-problems-api-openapi.yml
- filename: turno-projects-api-openapi.yml
  format: yaml
  label: Turno Projects API
  slug: turno-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turno/openapi/turno-projects-api-openapi.yml
- filename: turno-properties-api-openapi.yml
  format: yaml
  label: Turno Properties API
  slug: turno-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turno/openapi/turno-properties-api-openapi.yml
- filename: turno-reviews-api-openapi.yml
  format: yaml
  label: Turno Reviews API
  slug: turno-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turno/openapi/turno-reviews-api-openapi.yml
- filename: turno-webhooks-api-openapi.yml
  format: yaml
  label: Turno Webhooks API
  slug: turno-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turno/openapi/turno-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 30
  write: 36
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Turno Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/projects/{id}/notify-early-checkout
operation_count: 67
overview: 'Turno exposes 67 API operations that an AI agent could call, of which 37 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 30 read, 36 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Turno
provider_slug: turno
slug: turno-agentic-access
source_filename: turno-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2027-01-01'\nmethod: generated\nsource: openapi/turno-openapi.yml, openapi/turno-v1-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 67\n  by_action_class:\n    acting: 37\n    connected: 30\n  by_consequence:\n    write: 36\n    read: 30\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v2/assignments\n  method: post\n  operationId: postV2Assignments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/assignments\n  method: delete\n  operationId: deleteV2Assignments\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/blocked-dates\n  method: get\n  operationId: getV2BlockedDates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/blocked-dates\n  method: post\n  operationId: postV2BlockedDates\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/blocked-dates/{id}\n  method: get\n  operationId: getV2BlockedDatesById\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/blocked-dates/{id}\n  method: patch\n  operationId: patchV2BlockedDatesById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/blocked-dates/{id}\n  method: delete\n  operationId: deleteV2BlockedDatesById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/bookings\n  method: get\n  operationId: getV2Bookings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v2/bookings\n  method: post\n  operationId: postV2Bookings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/bookings/{id}\n  method: get\n  operationId: getV2BookingsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/bookings/{id}\n  method: patch\n  operationId: patchV2BookingsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/bookings/{id}\n  method: delete\n  operationId:\
  \ deleteV2BookingsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/checklists\n  method: get\n  operationId: getV2Checklists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/contractors/{id}/properties\n  method: get\n  operationId: getV2ContractorsByIdProperties\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/contractors/{id}/properties/{id2}\n  method: post\n  operationId: postV2ContractorsByIdPropertiesById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n   \
  \ token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/contractors/{id}/properties/{id2}\n  method: patch\n  operationId: patchV2ContractorsByIdPropertiesById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/contractors/{id}/properties/{id2}\n  method: delete\n  operationId: deleteV2ContractorsByIdPropertiesById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/contractors\n  method: get\n  operationId:\
  \ getV2Contractors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/oauth/authorize\n  method: get\n  operationId: getV2OauthAuthorize\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/oauth/token\n  method: post\n  operationId: postV2OauthToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/userinfo\n  method: get\n  operationId: getV2Userinfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/problems\n  method: get\n  operationId:\
  \ getV2Problems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/problems\n  method: post\n  operationId: postV2Problems\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/problems/{id}\n  method: patch\n  operationId: patchV2ProblemsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/projects/{id}/checklist\n  method: get\n  operationId: getV2ProjectsByIdChecklist\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/projects\n  method: get\n  operationId: getV2Projects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/projects\n  method: post\n  operationId: postV2Projects\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/projects/{id}\n  method: get\n  operationId: getV2ProjectsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/projects/{id}\n  method: patch\n  operationId: patchV2ProjectsById\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/projects/{id}\n  method: delete\n  operationId: deleteV2ProjectsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/projects/{id}/notify-early-checkout\n  method: post\n  operationId: postV2ProjectsByIdNotifyEarlyCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v2/projects/available-types\n  method: get\n  operationId: getV2ProjectsAvailableTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/properties/{id}/checklists\n  method: get\n  operationId: getV2PropertiesByIdChecklists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/properties/{id}/checklists\n  method: delete\n  operationId: deleteV2PropertiesByIdChecklists\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/properties/{id}/checklists/{id2}\n  method: patch\n  operationId: patchV2PropertiesByIdChecklistsById\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/properties/{id}/contractors\n  method: get\n  operationId: getV2PropertiesByIdContractors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/properties/{id}/contractors/{id2}\n  method: post\n  operationId: postV2PropertiesByIdContractorsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/properties/{id}/contractors/{id2}\n  method: patch\n  operationId: patchV2PropertiesByIdContractorsById\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/properties/{id}/contractors/{id2}\n  method: delete\n  operationId: deleteV2PropertiesByIdContractorsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/properties/{id}/disconnect\n  method: post\n  operationId: postV2PropertiesByIdDisconnect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /v2/properties\n  method: get\n  operationId: getV2Properties\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/properties\n  method: post\n  operationId: postV2Properties\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/properties/{id}\n  method: get\n  operationId: getV2PropertiesById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/properties/{id}\n  method: patch\n  operationId: patchV2PropertiesById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/reviews\n  method: get\n  operationId: getV2Reviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/webhooks/available-types\n  method: get\n  operationId: getV2WebhooksAvailableTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/webhooks\n  method: get\n  operationId: getV2Webhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/webhooks\n  method: post\n  operationId: postV2Webhooks\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/webhooks/{id}\n  method: get\n  operationId: getV2WebhooksById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/webhooks/{id}\n  method: delete\n  operationId: deleteV2WebhooksById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ext.1.0/contractors\n  method: get\n  operationId: getApiExt10Contractors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/ext.1.0/properties\n  method: get\n  operationId: getApiExt10Properties\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ext.1.0/properties\n  method: post\n  operationId: postApiExt10Properties\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ext.1.0/property/{id}\n  method: patch\n  operationId: patchApiExt10PropertyById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/ext.1.0/projects\n  method: get\n  operationId: getApiExt10Projects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ext.1.0/project\n  method: post\n  operationId: postApiExt10Project\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ext.1.0/projects/{id}\n  method: patch\n  operationId: patchApiExt10ProjectsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ext.1.0/projects/{id}\n  method: delete\n\
  \  operationId: deleteApiExt10ProjectsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ext.1.0/assign/{id}/{id2}\n  method: post\n  operationId: postApiExt10AssignByIdById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ext.1.0/bookings\n  method: get\n  operationId: getApiExt10Bookings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ext.1.0/booking\n  method: post\n  operationId: postApiExt10Booking\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ext.1.0/problems\n  method: get\n  operationId: getApiExt10Problems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ext.1.0/problem\n  method: post\n  operationId: postApiExt10Problem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ext.1.0/reviews\n  method: get\n  operationId: getApiExt10Reviews\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ext.1.0/webhooks\n  method: get\n  operationId: getApiExt10Webhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ext.1.0/webhook-types\n  method: get\n  operationId: getApiExt10WebhookTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ext.1.0/webhook\n  method: post\n  operationId: postApiExt10Webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/turno/agentic-access/turno-agentic-access.yml
summary_line: 67 operations · 37 acting
tags:
- Company
- Short-Term Rental
- Vacation Rentals
- Cleaning
- Turnover Management
- Property Management
- Airbnb
---
