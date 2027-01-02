---
acting_count: 25
action_class_counts:
  acting: 25
  connected: 76
api_specs:
- filename: raptor-maps-anomalies-api-openapi.yml
  format: yaml
  label: Raptor Maps Anomalies API
  slug: raptor-maps-anomalies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-anomalies-api-openapi.yml
- filename: raptor-maps-control-centers-api-openapi.yml
  format: yaml
  label: Raptor Maps Control Centers API
  slug: raptor-maps-control-centers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-control-centers-api-openapi.yml
- filename: raptor-maps-cyber-assets-api-openapi.yml
  format: yaml
  label: Raptor Maps Cyber Assets API
  slug: raptor-maps-cyber-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-cyber-assets-api-openapi.yml
- filename: raptor-maps-cyber-systems-api-openapi.yml
  format: yaml
  label: Raptor Maps Cyber Systems API
  slug: raptor-maps-cyber-systems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-cyber-systems-api-openapi.yml
- filename: raptor-maps-data-upload-api-openapi.yml
  format: yaml
  label: Raptor Maps Data Upload API
  slug: raptor-maps-data-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-data-upload-api-openapi.yml
- filename: raptor-maps-facilities-api-openapi.yml
  format: yaml
  label: Raptor Maps Facilities API
  slug: raptor-maps-facilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-facilities-api-openapi.yml
- filename: raptor-maps-file-exports-api-openapi.yml
  format: yaml
  label: Raptor Maps File Exports API
  slug: raptor-maps-file-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-file-exports-api-openapi.yml
- filename: raptor-maps-ingestor-api-openapi.yml
  format: yaml
  label: Raptor Maps Ingestor API
  slug: raptor-maps-ingestor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-ingestor-api-openapi.yml
- filename: raptor-maps-inspections-api-openapi.yml
  format: yaml
  label: Raptor Maps Inspections API
  slug: raptor-maps-inspections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-inspections-api-openapi.yml
- filename: raptor-maps-oauth-api-openapi.yml
  format: yaml
  label: Raptor Maps OAuth API
  slug: raptor-maps-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-oauth-api-openapi.yml
- filename: raptor-maps-physical-areas-api-openapi.yml
  format: yaml
  label: Raptor Maps Physical Areas API
  slug: raptor-maps-physical-areas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-physical-areas-api-openapi.yml
- filename: raptor-maps-solar-farms-api-openapi.yml
  format: yaml
  label: Raptor Maps Solar Farms API
  slug: raptor-maps-solar-farms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-solar-farms-api-openapi.yml
- filename: raptor-maps-solar-inspections-api-openapi.yml
  format: yaml
  label: Raptor Maps Solar Inspections API
  slug: raptor-maps-solar-inspections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-solar-inspections-api-openapi.yml
- filename: raptor-maps-upload-session-api-openapi.yml
  format: yaml
  label: Raptor Maps Upload Session API
  slug: raptor-maps-upload-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-upload-session-api-openapi.yml
- filename: raptor-maps-work-order-tasks-api-openapi.yml
  format: yaml
  label: Raptor Maps Work Order Tasks API
  slug: raptor-maps-work-order-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-work-order-tasks-api-openapi.yml
- filename: raptor-maps-work-orders-api-openapi.yml
  format: yaml
  label: Raptor Maps Work Orders API
  slug: raptor-maps-work-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-work-orders-api-openapi.yml
consequence_counts:
  physical: 10
  read: 76
  safety-critical: 1
  write: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Raptor Maps Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /control-centers/{id}/preview-impact
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /solar_farms/{solar_farm_id}/work_orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /solar_farms/{solar_farm_id}/work_orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /solar_farms/{solar_farm_id}/work_orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}/task_resolution
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}/tasks
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}/tasks
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}/tasks
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}/tasks/defects
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}/tasks/{work_order_task_id}/files
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}/tasks/{work_order_task_id}/files
operation_count: 101
overview: 'Raptor Maps exposes 101 API operations that an AI agent could call, of which 25 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 76 read, 14 write, 10 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Raptor Maps
provider_slug: raptor-maps
slug: raptor-maps-agentic-access
source_filename: raptor-maps-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/raptor-maps-app-legacy-api-openapi.yml, openapi/raptor-maps-authentication-api-openapi.yml,\n  openapi/raptor-maps-core-services-api-openapi.yml, openapi/raptor-maps-next-gen-apis-api-openapi.yml,\n  openapi/raptor-maps-raptor-comply-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 101\n  by_action_class:\n    acting: 25\n    connected: 76\n  by_consequence:\n    write: 14\n    read: 76\n    physical: 10\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v2/ingestor/upload_sessions\n  method: post\n  operationId: apiv2ingestorupload_sessions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/solar_farms\n  method: get\n  operationId: apiv2solar_farms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/solar_farms/{solar_farm_uuid}\n  method: get\n  operationId: apiv2solar_farmssolar_farm_uuid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/solar_farms/{solar_farm_uuid}/contributors\n  method: get\n  operationId: apiv2solar_farmssolar_farm_uuidcontributors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/solar_farms/{solar_farm_uuid}/solar_inspections\n\
  \  method: get\n  operationId: apiv2solar_farmssolar_farm_uuidsolar_inspections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/solar_inspections/{inspection_uuid}\n  method: get\n  operationId: apiv2solar_inspectionsinspection_uuid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/solar_inspections/{inspection_uuid}/defects\n  method: get\n  operationId: apiv2solar_inspectionsinspection_uuiddefects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/solar_inspections/{inspection_uuid}/jobs\n  method: get\n  operationId: apiv2solar_inspectionsinspection_uuidjobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/solar_inspections/{inspection_uuid}/tile_maps\n  method: get\n  operationId: apiv2solar_inspectionsinspection_uuidtile_maps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/solar_inspections/{inspection_uuid}/token\n  method: get\n  operationId: apiv2solar_inspectionsinspection_uuidtoken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/upload_session/{upload_session_id}/status\n  method: get\n  operationId: apiv2upload_sessionupload_session_idstatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/token\n  method: post\n  operationId: get-api-access-token\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/solar_farms/{solar_farm_uuid}/solar_inspections\n  method: get\n  operationId: apiv2solar_farmssolar_farm_uuidsolar_inspections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms\n  method: get\n  operationId: search_solar_farms_by_name\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}\n  method: get\n  operationId: get_solar_farm_by_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /solar_farms/{solar_farm_id}/defects/{defect_id}/work_order_tasks\n  method: get\n  operationId: get_work_order_tasks_by_defect_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/geospatial_rows/{row_id}/child_geojson\n  method: get\n  operationId: get_geospatial_row_child_geojson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/modules/{module_id}\n  method: get\n  operationId: get_solar_farm_module\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/my_work_order_summaries\n  method: get\n  operationId: get_my_solar_farm_work_order_summaries\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/objects/geojson\n  method: get\n  operationId: get_farm_object_geojson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/ppa\n  method: get\n  operationId: get_solar_farm_ppa\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/ppa\n  method: put\n  operationId: upsert_solar_farm_ppa\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /solar_farms/{solar_farm_id}/solar_inspections/ppa\n\
  \  method: put\n  operationId: update_farm_inspection_ppa_rates\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /solar_farms/{solar_farm_id}/strings/{string_id}/child_geojson\n  method: get\n  operationId: get_string_child_geojson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/summary\n  method: get\n  operationId: get_solar_farm_summary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/work_order_by_user_id\n  method: get\n  operationId: get_my_solar_farm_work_order_summaries_by_user_id\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/work_order_summaries\n  method: get\n  operationId: get_solar_farm_work_order_summaries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/work_orders\n  method: get\n  operationId: get_solar_farm_work_orders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/work_orders\n  method: post\n  operationId: create_work_order\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /solar_farms/{solar_farm_id}/work_orders\n  method: put\n  operationId: update_work_order\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /solar_farms/{solar_farm_id}/work_orders\n  method: delete\n  operationId: delete_work_order\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}\n\
  \  method: get\n  operationId: get_solar_farm_work_order\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}/task_farm_objects\n  method: get\n  operationId: get_work_order_task_farm_objects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}/task_resolution\n  method: patch\n  operationId: update_work_order_task_resolution\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}/task_summaries\n\
  \  method: get\n  operationId: get_work_order_task_summaries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}/task_summaries_by_user\n  method: get\n  operationId: get_work_order_task_summaries_by_user\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}/tasks\n  method: get\n  operationId: get_work_order_tasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}/tasks\n  method: post\n  operationId: create_work_order_tasks\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}/tasks\n  method: put\n  operationId: update_work_order_tasks\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}/tasks\n  method: delete\n  operationId: delete_work_order_tasks\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n   \
  \   purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}/tasks/defects\n  method: post\n  operationId: create_work_order_tasks_for_inspection_tag_id\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}/tasks/{task_id}\n  method: get\n  operationId: get_work_order_task\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}/tasks/{task_id}/defect\n\
  \  method: get\n  operationId: get_work_order_task_defect\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}/tasks/{task_id}/farm_object\n  method: get\n  operationId: get_work_order_task_farm_object\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}/tasks/{work_order_task_id}/files\n  method: get\n  operationId: get_work_order_task_files\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}/tasks/{work_order_task_id}/files\n  method: post\n  operationId: create_work_order_task_files\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}/tasks/{work_order_task_id}/files\n  method: delete\n  operationId: delete_work_order_task_files\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}/tasks_status_summary\n  method: get\n  operationId: get_solar_farm_work_order_tasks_status_summary\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/work_orders_overview\n  method: get\n  operationId: get_user_work_orders_overview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_inspections/{inspection_id}/defects\n  method: get\n  operationId: get_inspection_defects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_inspections/{inspection_id}/exports/anomaly_docx\n  method: get\n  operationId: export_anomaly_locations_docx\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_inspections/{inspection_id}/findings\n  method: get\n  operationId: get_inspection_findings\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /work_order_tasks/{work_order_id}/tasks/geopaginated_geojson\n  method: post\n  operationId: get_geopaginated_tasks_geojson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ingestor/upload_sessions\n  method: post\n  operationId: create_ingestor_upload_session_endpoint_ingestor_upload_sessions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /solar_farms\n  method: get\n  operationId: get_solar_farms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /solar_farms/anomalies\n  method: patch\n  operationId: update_list_of_anomalies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /solar_farms/{solar_farm_id}\n  method: get\n  operationId: get_solar_farm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}\n  method: patch\n  operationId: update_solar_farm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /solar_farms/{solar_farm_id}/objects/geojson\n  method: get\n  operationId: get_farm_object_geojson_solar_farms__solar_farm_id__objects_geojson_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/solar_inspections\n  method: get\n  operationId: get_solar_inspection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/solar_inspections/defect_images\n  method: get\n  operationId: get_solar_inspections_defect_images\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_inspections/{inspection_id}/anomalies\n  method: get\n  operationId: get_inspection_anomalies\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_inspections/{inspection_id}/anomalies/{defect_id}\n  method: get\n  operationId: get_anomaly\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_inspections/{inspection_id}/exports/anomaly_docx\n  method: get\n  operationId: export_anomaly_locations_docx\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_inspections/{inspection_id}/exports/csv\n  method: get\n  operationId: export_inspection_csv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_inspections/{inspection_id}/exports/defect_images\n  method: get\n  operationId: export_defect_images\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_inspections/{inspection_id}/exports/findings_pdf\n  method: get\n  operationId: export_findings_pdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_inspections/{inspection_id}/exports/kml\n  method: get\n  operationId: export_kml\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_inspections/{inspection_id}/exports/map_exports\n  method: get\n  operationId: export_map_exports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_inspections/{inspection_id}/exports/shapefiles\n  method: get\n  operationId: export_shapefile\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_inspections/{inspection_id}/findings\n  method: get\n  operationId: get_inspection_findings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /control-centers\n  method: get\n  operationId: getControlCenters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /control-centers/{controlCenterId}/cyber-assets\n  method: get\n  operationId: getCyberAssetsByControlCenter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /control-centers/{controlCenterId}/cyber-assets/export\n  method: get\n  operationId: exportControlCenterCyberAssetsCsv\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /control-centers/{controlCenterId}/cyber-assets/export-low\n  method: get\n  operationId: exportControlCenterLowCyberAssetsCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /control-centers/{controlCenterId}/cyber-systems\n  method: get\n  operationId: getCyberSystemsByControlCenter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /control-centers/{controlCenterId}/physical-areas\n  method: get\n  operationId: getPhysicalAreasByControlCenter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /control-centers/{id}\n  method:\
  \ get\n  operationId: getControlCenter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /control-centers/{id}/facilities\n  method: get\n  operationId: getControlCenterFacilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /control-centers/{id}/preview-impact\n  method: post\n  operationId: previewControlCenterImpact\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /cyber-assets\n  method: get\n  operationId: listCyberAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cyber-assets\n  method: post\n  operationId: createCyberAsset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cyber-assets/import/template\n  method: get\n  operationId: getCyberAssetsImportTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cyber-assets/{id}\n  method: delete\n  operationId: deleteCyberAsset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /cyber-assets/{id}\n  method: get\n  operationId: getCyberAsset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cyber-assets/{id}\n  method: patch\n  operationId: updateCyberAsset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cyber-systems\n  method: get\n  operationId: listCyberSystems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cyber-systems/{cyberSystemId}/cyber-assets\n  method: get\n  operationId: getCyberAssetsBySystem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /cyber-systems/{cyberSystemId}/cyber-assets/import\n  method: post\n  operationId: importCyberAssets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cyber-systems/{id}\n  method: get\n  operationId: getCyberSystem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /facilities\n  method: get\n  operationId: listFacilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /facilities/{facilityId}/cyber-assets\n  method: get\n  operationId: getCyberAssetsByFacility\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /facilities/{facilityId}/cyber-assets/export\n  method: get\n  operationId: exportCyberAssetsCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /facilities/{facilityId}/cyber-assets/export-low\n  method: get\n  operationId: exportLowCyberAssetsCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /facilities/{facilityId}/cyber-systems\n  method: get\n  operationId: getCyberSystemsByFacility\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /facilities/{facilityId}/physical-areas\n  method: get\n  operationId: getPhysicalAreasByFacility\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /facilities/{id}\n  method: get\n  operationId: getFacility\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /physical-areas\n  method: post\n  operationId: createPhysicalArea\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /physical-areas/{id}\n  method: delete\n  operationId: deletePhysicalArea\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /physical-areas/{id}\n  method: get\n  operationId: getPhysicalArea\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /physical-areas/{id}\n  method: put\n  operationId: updatePhysicalArea\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/raptor-maps/agentic-access/raptor-maps-agentic-access.yml
summary_line: 101 operations · 25 acting · 1 human-in-the-loop
tags:
- Company
- Solar
- Renewable Energy
- Asset Management
- Drones
- Geospatial
- Inspection
- NERC CIP
- Compliance
---
