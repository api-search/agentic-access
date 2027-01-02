---
acting_count: 44
action_class_counts:
  acting: 44
  connected: 53
api_specs:
- filename: terminal49-shipping-lines-api-openapi.yml
  format: yaml
  label: Terminal49 Shipping Lines API
  slug: terminal49-shipping-lines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal49/openapi/terminal49-shipping-lines-api-openapi.yml
- filename: terminal49-terminals-api-openapi.yml
  format: yaml
  label: Terminal49 Terminals API
  slug: terminal49-terminals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal49/openapi/terminal49-terminals-api-openapi.yml
- filename: terminal49-tracking-requests-api-openapi.yml
  format: yaml
  label: Terminal49 Tracking Requests API
  slug: terminal49-tracking-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal49/openapi/terminal49-tracking-requests-api-openapi.yml
- filename: terminal49-transport-events-api-openapi.yml
  format: yaml
  label: Terminal49 Transport Events API
  slug: terminal49-transport-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal49/openapi/terminal49-transport-events-api-openapi.yml
- filename: terminal49-webhooks-api-openapi.yml
  format: yaml
  label: Terminal49 Webhooks API
  slug: terminal49-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal49/openapi/terminal49-webhooks-api-openapi.yml
- filename: terminal49-containers-api-openapi.yml
  format: yaml
  label: Terminal49 Containers API
  slug: terminal49-containers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal49/openapi/terminal49-containers-api-openapi.yml
- filename: terminal49-custom-field-definitions-api-openapi.yml
  format: yaml
  label: Terminal49 Custom Field Definitions API
  slug: terminal49-custom-field-definitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal49/openapi/terminal49-custom-field-definitions-api-openapi.yml
- filename: terminal49-custom-field-options-api-openapi.yml
  format: yaml
  label: Terminal49 Custom Field Options API
  slug: terminal49-custom-field-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal49/openapi/terminal49-custom-field-options-api-openapi.yml
- filename: terminal49-custom-fields-api-openapi.yml
  format: yaml
  label: Terminal49 Custom Fields API
  slug: terminal49-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal49/openapi/terminal49-custom-fields-api-openapi.yml
- filename: terminal49-document-schemas-api-openapi.yml
  format: yaml
  label: Terminal49 Document Schemas API
  slug: terminal49-document-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal49/openapi/terminal49-document-schemas-api-openapi.yml
- filename: terminal49-documents-api-openapi.yml
  format: yaml
  label: Terminal49 Documents API
  slug: terminal49-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal49/openapi/terminal49-documents-api-openapi.yml
- filename: terminal49-email-submissions-api-openapi.yml
  format: yaml
  label: Terminal49 Email Submissions API
  slug: terminal49-email-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal49/openapi/terminal49-email-submissions-api-openapi.yml
- filename: terminal49-metro-areas-api-openapi.yml
  format: yaml
  label: Terminal49 Metro Areas API
  slug: terminal49-metro-areas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal49/openapi/terminal49-metro-areas-api-openapi.yml
- filename: terminal49-parties-api-openapi.yml
  format: yaml
  label: Terminal49 Parties API
  slug: terminal49-parties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal49/openapi/terminal49-parties-api-openapi.yml
- filename: terminal49-ports-api-openapi.yml
  format: yaml
  label: Terminal49 Ports API
  slug: terminal49-ports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal49/openapi/terminal49-ports-api-openapi.yml
- filename: terminal49-routing-paid-api-openapi.yml
  format: yaml
  label: Terminal49 Routing (Paid) API
  slug: terminal49-routing-paid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal49/openapi/terminal49-routing-paid-api-openapi.yml
- filename: terminal49-search-api-openapi.yml
  format: yaml
  label: Terminal49 Search API
  slug: terminal49-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal49/openapi/terminal49-search-api-openapi.yml
- filename: terminal49-shipments-api-openapi.yml
  format: yaml
  label: Terminal49 Shipments API
  slug: terminal49-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal49/openapi/terminal49-shipments-api-openapi.yml
- filename: terminal49-vessels-api-openapi.yml
  format: yaml
  label: Terminal49 Vessels API
  slug: terminal49-vessels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal49/openapi/terminal49-vessels-api-openapi.yml
- filename: terminal49-webhook-notifications-api-openapi.yml
  format: yaml
  label: Terminal49 Webhook Notifications API
  slug: terminal49-webhook-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal49/openapi/terminal49-webhook-notifications-api-openapi.yml
- filename: terminal49-account-api-openapi.yml
  format: yaml
  label: Terminal49 Account API
  slug: terminal49-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal49/openapi/terminal49-account-api-openapi.yml
- filename: terminal49-trade-intelligence-api-openapi.yml
  format: yaml
  label: Terminal49 Trade Intelligence API
  slug: terminal49-trade-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal49/openapi/terminal49-trade-intelligence-api-openapi.yml
consequence_counts:
  physical: 6
  read: 53
  safety-critical: 2
  write: 36
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Terminal49 Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /shipments/{id}/stop_tracking
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /shipments/{id}/stop_tracking
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /shipments/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /shipments/{id}/resume_tracking
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /shipments/{id}/resume_tracking
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /shipments/{shipment_id}/custom_fields
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /shipments/{shipment_id}/custom_fields/{api_slug}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /shipments/{shipment_id}/custom_fields/{api_slug}
operation_count: 97
overview: 'Terminal49 exposes 97 API operations that an AI agent could call, of which 44 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 53 read, 36 write, 6 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Terminal49
provider_slug: terminal49
slug: terminal49-agentic-access
source_filename: terminal49-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/terminal49-containers-api-openapi.yml, openapi/terminal49-custom-field-definitions-api-openapi.yml,\n  openapi/terminal49-custom-field-options-api-openapi.yml, openapi/terminal49-custom-fields-api-openapi.yml,\n  openapi/terminal49-document-schemas-api-openapi.yml, openapi/terminal49-documents-api-openapi.yml,\n  openapi/terminal49-email-submissions-api-openapi.yml, openapi/terminal49-metro-areas-api-openapi.yml,\n  openapi/terminal49-parties-api-openapi.yml, openapi/terminal49-ports-api-openapi.yml, openapi/terminal49-routing-paid-api-openapi.yml,\n  openapi/terminal49-search-api-openapi.yml, openapi/terminal49-shipments-api-openapi.yml, openapi/terminal49-shipping-lines-api-openapi.yml,\n  openapi/terminal49-terminals-api-openapi.yml, openapi/terminal49-tracking-requests-api-openapi.yml,\n  openapi/terminal49-transport-events-api-openapi.yml, openapi/terminal49-vessels-api-openapi.yml,\n  openapi/terminal49-webhook-notifications-api-openapi.yml,\
  \ openapi/terminal49-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 97\n  by_action_class:\n    connected: 53\n    acting: 44\n  by_consequence:\n    read: 53\n    write: 36\n    physical: 6\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /containers\n  method: get\n  operationId: listContainers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /containers\n  method: patch\n  operationId: patch-containers-id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /containers/{id}\n  method: get\n  operationId: getContainer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /containers/{id}\n  method: patch\n  operationId: updateContainer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /containers/{id}/refresh\n  method: post\n  operationId: refreshContainer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n \
  \   audit: required\n- path: /containers/{id}/refresh\n  method: patch\n  operationId: patch-containers-id-refresh\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /containers/{id}/map\n  method: get\n  operationId: getContainerMap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /containers/{id}/raw_events\n  method: get\n  operationId: get-containers-id-raw_events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /containers/{id}/transport_events\n  method: get\n  operationId: get-containers-id-transport_events\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /containers/{id}/map_geojson\n  method: get\n  operationId: get-containers-id-map-geojson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /containers/{container_id}/custom_fields\n  method: get\n  operationId: get-containers-custom-fields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /containers/{container_id}/custom_fields\n  method: post\n  operationId: post-containers-custom-fields\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /containers/{container_id}/custom_fields/{api_slug}\n  method: patch\n  operationId: patch-containers-custom-fields-api-slug\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /containers/{container_id}/custom_fields/{api_slug}\n  method: delete\n  operationId: delete-containers-custom-fields-api-slug\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /custom_field_definitions\n  method: get\n  operationId: get-custom-field-definitions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /custom_field_definitions\n  method: post\n  operationId: post-custom-field-definitions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /custom_field_definitions/{id}\n  method: get\n  operationId: get-custom-field-definitions-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /custom_field_definitions/{id}\n  method: patch\n  operationId: patch-custom-field-definitions-id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /custom_field_definitions/{id}\n  method: delete\n  operationId: delete-custom-field-definitions-id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /custom_field_definitions/{definition_id}/options\n  method: get\n  operationId: get-custom-field-options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /custom_field_definitions/{definition_id}/options\n  method: post\n  operationId: post-custom-field-options\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /custom_field_definitions/{definition_id}/options/{option_id}\n  method: get\n  operationId: get-custom-field-options-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /custom_field_definitions/{definition_id}/options/{option_id}\n  method: patch\n  operationId: patch-custom-field-options-id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /custom_field_definitions/{definition_id}/options/{option_id}\n  method: delete\n  operationId: delete-custom-field-options-id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /custom_fields\n  method: get\n  operationId: get-custom-fields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /custom_fields\n  method: post\n  operationId: post-custom-fields\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /custom_fields/{id}\n  method: get\n  operationId: get-custom-fields-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /custom_fields/{id}\n\
  \  method: patch\n  operationId: patch-custom-fields-id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /custom_fields/{id}\n  method: delete\n  operationId: delete-custom-fields-id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /document_schemas/{id}\n  method: get\n  operationId: get-document_schemas-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /documents\n  method: get\n  operationId: get-documents\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /documents\n  method: post\n  operationId: post-documents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /documents/types\n  method: get\n  operationId: get-documents-types\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /documents/{id}\n  method: get\n  operationId: get-documents-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /documents/{id}\n  method: patch\n  operationId: patch-documents-id\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /documents/{id}\n  method: delete\n  operationId: delete-documents-id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /documents/{id}/download_url\n  method: get\n  operationId: get-documents-id-download_url\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /documents/{id}/reextract\n  method: post\n  operationId: post-documents-id-reextract\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /documents/{id}/reclassify\n  method: post\n  operationId: post-documents-id-reclassify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /documents/{id}/relink\n  method: post\n  operationId: post-documents-id-relink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /documents/{id}/rotate\n\
  \  method: post\n  operationId: post-documents-id-rotate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /email_submissions\n  method: get\n  operationId: get-email_submissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /email_submissions/{id}\n  method: get\n  operationId: get-email_submissions-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metro_areas/{id}\n  method: get\n  operationId: get-metro-area-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /parties\n  method: get\n  operationId: list-parties\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /parties\n  method: post\n  operationId: post-party\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /parties/{id}\n  method: get\n  operationId: get-parties-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /parties/{id}\n  method: patch\n  operationId: edit-party\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ports/{id}\n  method: get\n  operationId: get-port-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /containers/{id}/map_geojson\n  method: get\n  operationId: get-containers-id-map-geojson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vessels/{id}/future_positions\n  method: get\n  operationId: get-vessels-id-future-positions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vessels/{id}/future_positions_with_coordinates\n  method: get\n  operationId: get-vessels-id-future-positions-with-coordinates\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  operationId: searchAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shipments\n  method: get\n  operationId: listShipments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shipments/{id}\n  method: get\n  operationId: getShipment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shipments/{id}\n  method: patch\n  operationId: updateShipment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shipments/{id}/stop_tracking\n  method: post\n  operationId: stopTrackingShipment\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /shipments/{id}/stop_tracking\n  method: patch\n  operationId: patch-shipments-id-stop-tracking\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /shipments/{id}/resume_tracking\n \
  \ method: post\n  operationId: resumeTrackingShipment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shipments/{id}/resume_tracking\n  method: patch\n  operationId: patch-shipments-id-resume-tracking\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shipments/{shipment_id}/custom_fields\n  method: get\n  operationId: get-shipments-custom-fields\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shipments/{shipment_id}/custom_fields\n  method: post\n  operationId: post-shipments-custom-fields\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shipments/{shipment_id}/custom_fields/{api_slug}\n  method: patch\n  operationId: patch-shipments-custom-fields-api-slug\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shipments/{shipment_id}/custom_fields/{api_slug}\n\
  \  method: delete\n  operationId: delete-shipments-custom-fields-api-slug\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shipping_lines\n  method: get\n  operationId: listShippingLines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shipping_lines/{id}\n  method: get\n  operationId: getShippingLine\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /terminals/{id}\n  method: get\n  operationId: getTerminal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracking_requests\n  method: get\n  operationId: listTrackingRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracking_requests\n  method: post\n  operationId: createTrackingRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tracking_requests/{id}\n  method: get\n  operationId: getTrackingRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracking_requests/{id}\n  method: patch\n  operationId: updateTrackingRequest\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tracking_requests/infer_number\n  method: post\n  operationId: post-infer-number\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tracking_requests/{tracking_request_id}/custom_fields\n  method: get\n  operationId: get-tracking-requests-custom-fields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracking_requests/{tracking_request_id}/custom_fields\n  method: post\n  operationId: post-tracking-requests-custom-fields\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tracking_requests/{tracking_request_id}/custom_fields/{api_slug}\n  method: patch\n  operationId: patch-tracking-requests-custom-fields-api-slug\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tracking_requests/{tracking_request_id}/custom_fields/{api_slug}\n  method: delete\n  operationId: delete-tracking-requests-custom-fields-api-slug\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /containers/{id}/transport_events\n  method: get\n  operationId: listContainerTransportEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /containers/{id}/raw_events\n  method: get\n  operationId: listContainerRawEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transport_events\n  method: get\n  operationId: listTransportEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vessels/{id}\n  method: get\n  operationId: get-vessels-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vessels/{imo}\n  method: get\n  operationId: get-vessels-imo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vessels/{id}/future_positions\n  method: get\n  operationId: get-vessels-id-future-positions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vessels/{id}/future_positions_with_coordinates\n  method: get\n  operationId: get-vessels-id-future-positions-with-coordinates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook_notifications/{id}\n  method: get\n  operationId: get-webhook-notification-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook_notifications\n  method: get\n  operationId: get-webhook-notifications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook_notifications/examples\n  method: get\n  operationId: get-webhook-notifications-example\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}\n  method: get\n  operationId: getWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{id}\n  method: patch\n  operationId: updateWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /webhooks/{id}/test\n  method: post\n  operationId: testWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook_notifications\n  method: get\n  operationId: listWebhookNotifications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook_notifications/{id}\n  method: get\n  operationId: getWebhookNotification\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/events\n  method: get\n  operationId: get-webhooks-events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /webhooks/ips\n  method: get\n  operationId: get-webhooks-ips\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/trigger\n  method: post\n  operationId: post-webhooks-trigger\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/terminal49/agentic-access/terminal49-agentic-access.yml
summary_line: 97 operations · 44 acting · 2 human-in-the-loop
tags:
- Container Tracking
- Ocean Freight
- Supply Chain
- Logistics
- Shipping
- Freight
---
