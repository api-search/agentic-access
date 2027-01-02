---
acting_count: 15
action_class_counts:
  acting: 15
  connected: 16
api_specs:
- filename: eliseai-maintenance-api-openapi.yml
  format: yaml
  label: EliseAI Maintenance API
  slug: eliseai-maintenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eliseai/openapi/eliseai-maintenance-api-openapi.yml
- filename: eliseai-properties-v2-api-openapi.yml
  format: yaml
  label: EliseAI Properties v2 API
  slug: eliseai-properties-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eliseai/openapi/eliseai-properties-v2-api-openapi.yml
- filename: eliseai-property-api-openapi.yml
  format: yaml
  label: EliseAI Property API
  slug: eliseai-property-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eliseai/openapi/eliseai-property-api-openapi.yml
- filename: eliseai-prospect-api-openapi.yml
  format: yaml
  label: EliseAI Prospect API
  slug: eliseai-prospect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eliseai/openapi/eliseai-prospect-api-openapi.yml
- filename: eliseai-support-api-openapi.yml
  format: yaml
  label: EliseAI Support API
  slug: eliseai-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eliseai/openapi/eliseai-support-api-openapi.yml
- filename: eliseai-units-v2-api-openapi.yml
  format: yaml
  label: EliseAI Units v2 API
  slug: eliseai-units-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eliseai/openapi/eliseai-units-v2-api-openapi.yml
- filename: eliseai-workflows-api-openapi.yml
  format: yaml
  label: EliseAI Workflows API
  slug: eliseai-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eliseai/openapi/eliseai-workflows-api-openapi.yml
- filename: eliseai-calendar-api-openapi.yml
  format: yaml
  label: EliseAI Calendar API
  slug: eliseai-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eliseai/openapi/eliseai-calendar-api-openapi.yml
- filename: eliseai-identity-verification-api-openapi.yml
  format: yaml
  label: EliseAI Identity Verification API
  slug: eliseai-identity-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eliseai/openapi/eliseai-identity-verification-api-openapi.yml
consequence_counts:
  physical: 3
  read: 16
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: EliseAI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/maintenance/properties/{property_id}/work_orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v2/maintenance/work_orders/external/{external_work_order_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v2/maintenance/work_orders/{work_order_id}
operation_count: 31
overview: 'EliseAI exposes 31 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read, 12 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: EliseAI
provider_slug: eliseai
slug: eliseai-agentic-access
source_filename: eliseai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: generated\nsource: openapi/eliseai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 31\n  by_action_class:\n    connected: 16\n    acting: 15\n  by_consequence:\n    read: 16\n    write: 12\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/prospect/{elise_prospect_id}\n  method: get\n  operationId: get_prospect_v1_prospect__elise_prospect_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/prospect/bulk-search\n  method: post\n  operationId: bulk_get_prospects_v1_prospect_bulk_search_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/prospect\n  method: post\n  operationId: create_prospect_endpoint_v1_prospect_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/prospect/internal-note\n  method: post\n  operationId: create_internal_note_endpoint_v1_prospect_internal_note_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/prospect/vendor_chat\n\
  \  method: post\n  operationId: post_vendor_chat_v1_prospect_vendor_chat_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/properties/ils-config\n  method: get\n  operationId: get_ils_config_v1_properties_ils_config_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/property/{property_id}/appointments/availability\n  method: get\n  operationId: get_appointment_availability_v1_property__property_id__appointments_availability_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/prospect/{elise_prospect_id}/appointment\n  method:\
  \ post\n  operationId: book_appointment_for_prospect_v1_prospect__elise_prospect_id__appointment_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/prospect/appointment\n  method: post\n  operationId: create_prospect_with_appointment_v1_prospect_appointment_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/appointment/{appointment_id}\n  method: delete\n  operationId: cancel_appointment_v1_appointment__appointment_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/appointment/{appointment_id}\n  method: patch\n  operationId: update_appointment_v1_appointment__appointment_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/appointment/{appointment_id}/outcome\n  method: post\n  operationId: mark_appointment_outcome_v1_appointment__appointment_id__outcome_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /v1/property/{property_id}/lead-sources\n  method: get\n  operationId: get_property_lead_sources_v1_property__property_id__lead_sources_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/property/{property_id}/activity\n  method: get\n  operationId: get_property_activity_v1_property__property_id__activity_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/property/{property_id}/residents\n  method: get\n  operationId: get_property_residents_v1_property__property_id__residents_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/property/{property_id}/units/{unit_id}\n  method: get\n  operationId: get_unit_v1_property__property_id__units__unit_id__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/property/{property_id}/units\n  method: get\n  operationId: property_units_v1_property__property_id__units_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/property/{property_id}/units/virtual-tour-links\n  method: post\n  operationId: update_virtual_tour_links_v1_property__property_id__units_virtual_tour_links_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/idv/status\n  method: post\n  operationId: post_idv_status_v1_idv_status_post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/support\n  method: get\n  operationId: fetch_support_lookup_v1_support_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/properties\n  method: get\n  operationId: list_properties_v2_properties_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/properties/lookup\n  method: get\n  operationId: lookup_property_by_external_id_v2_properties_lookup_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/properties/{property_id}\n\
  \  method: get\n  operationId: get_property_v2_properties__property_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/properties/{property_id}/units\n  method: get\n  operationId: list_units_v2_properties__property_id__units_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/properties/{property_id}/units/{unit_id}\n  method: get\n  operationId: get_unit_v2_properties__property_id__units__unit_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workflows/initiate/{workflow_id}\n  method: post\n  operationId: initiate_workflow_v1_workflows_initiate__workflow_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/maintenance/properties/{property_id}/work_orders\n  method: get\n  operationId: list_work_orders_v2_maintenance_properties__property_id__work_orders_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/maintenance/properties/{property_id}/work_orders\n  method: post\n  operationId: create_work_order_v2_maintenance_properties__property_id__work_orders_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v2/maintenance/work_orders/{work_order_id}\n  method: get\n  operationId: get_work_order_v2_maintenance_work_orders__work_order_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/maintenance/work_orders/{work_order_id}\n  method: patch\n  operationId: update_work_order_v2_maintenance_work_orders__work_order_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/maintenance/work_orders/external/{external_work_order_id}\n  method: patch\n  operationId: update_work_order_by_external_id_v2_maintenance_work_orders_external__external_work_order_id__patch\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/eliseai/agentic-access/eliseai-agentic-access.yml
summary_line: 31 operations · 15 acting
tags:
- Company
- Artificial Intelligence
- Conversational AI
- Property Management
- Real Estate
- Healthcare
- Leasing
- Voice AI
- Automation
- CRM
---
