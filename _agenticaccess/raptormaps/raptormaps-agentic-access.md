---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 54
api_specs:
- filename: raptormaps-anomalies-api-openapi.yml
  format: yaml
  label: Raptormaps Anomalies API
  slug: raptormaps-anomalies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-anomalies-api-openapi.yml
- filename: raptormaps-control-centers-api-openapi.yml
  format: yaml
  label: Raptormaps Control Centers API
  slug: raptormaps-control-centers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-control-centers-api-openapi.yml
- filename: raptormaps-cyber-assets-api-openapi.yml
  format: yaml
  label: Raptormaps Cyber Assets API
  slug: raptormaps-cyber-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-cyber-assets-api-openapi.yml
- filename: raptormaps-cyber-systems-api-openapi.yml
  format: yaml
  label: Raptormaps Cyber Systems API
  slug: raptormaps-cyber-systems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-cyber-systems-api-openapi.yml
- filename: raptormaps-data-upload-api-openapi.yml
  format: yaml
  label: Raptormaps Data Upload API
  slug: raptormaps-data-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-data-upload-api-openapi.yml
- filename: raptormaps-facilities-api-openapi.yml
  format: yaml
  label: Raptormaps Facilities API
  slug: raptormaps-facilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-facilities-api-openapi.yml
- filename: raptormaps-file-exports-api-openapi.yml
  format: yaml
  label: Raptormaps File Exports API
  slug: raptormaps-file-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-file-exports-api-openapi.yml
- filename: raptormaps-ingestor-api-openapi.yml
  format: yaml
  label: Raptormaps Ingestor API
  slug: raptormaps-ingestor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-ingestor-api-openapi.yml
- filename: raptormaps-inspections-api-openapi.yml
  format: yaml
  label: Raptormaps Inspections API
  slug: raptormaps-inspections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-inspections-api-openapi.yml
- filename: raptormaps-oauth-api-openapi.yml
  format: yaml
  label: Raptormaps OAuth API
  slug: raptormaps-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-oauth-api-openapi.yml
- filename: raptormaps-physical-areas-api-openapi.yml
  format: yaml
  label: Raptormaps Physical Areas API
  slug: raptormaps-physical-areas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-physical-areas-api-openapi.yml
- filename: raptormaps-solar-farms-api-openapi.yml
  format: yaml
  label: Raptormaps Solar Farms API
  slug: raptormaps-solar-farms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-solar-farms-api-openapi.yml
- filename: raptormaps-solar-inspections-api-openapi.yml
  format: yaml
  label: Raptormaps Solar Inspections API
  slug: raptormaps-solar-inspections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-solar-inspections-api-openapi.yml
- filename: raptormaps-upload-session-api-openapi.yml
  format: yaml
  label: Raptormaps Upload Session API
  slug: raptormaps-upload-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-upload-session-api-openapi.yml
- filename: raptormaps-work-order-tasks-api-openapi.yml
  format: yaml
  label: Raptormaps Work Order Tasks API
  slug: raptormaps-work-order-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-work-order-tasks-api-openapi.yml
- filename: raptormaps-work-orders-api-openapi.yml
  format: yaml
  label: Raptormaps Work Orders API
  slug: raptormaps-work-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-work-orders-api-openapi.yml
consequence_counts:
  physical: 10
  read: 54
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Raptormaps Agentic Access
name_suffix: Agentic Access
notable_actions:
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
operation_count: 71
overview: 'Raptormaps exposes 71 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 54 read, 7 write, and 10 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Raptormaps
provider_slug: raptormaps
slug: raptormaps-agentic-access
source_filename: raptormaps-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: generated\nsource: openapi/raptormaps-core-services-api-openapi.yml, openapi/raptormaps-next-gen-apis-api-openapi.yml,\n  openapi/raptormaps-raptor-app-legacy-api-openapi.yml, openapi/raptormaps-raptor-maps-authentication-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 71\n  by_action_class:\n    connected: 54\n    acting: 17\n  by_consequence:\n    read: 54\n    write: 7\n    physical: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v2/solar_farms/{solar_farm_uuid}/solar_inspections\n  method: get\n  operationId: apiv2solar_farmssolar_farm_uuidsolar_inspections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /solar_farms\n  method: get\n  operationId: search_solar_farms_by_name\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}\n  method: get\n  operationId: get_solar_farm_by_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/defects/{defect_id}/work_order_tasks\n  method: get\n  operationId: get_work_order_tasks_by_defect_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/geospatial_rows/{row_id}/child_geojson\n  method: get\n  operationId: get_geospatial_row_child_geojson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/modules/{module_id}\n  method: get\n  operationId: get_solar_farm_module\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/my_work_order_summaries\n  method: get\n  operationId: get_my_solar_farm_work_order_summaries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/objects/geojson\n  method: get\n  operationId: get_farm_object_geojson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/ppa\n  method: get\n  operationId: get_solar_farm_ppa\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/ppa\n  method: put\n  operationId: upsert_solar_farm_ppa\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /solar_farms/{solar_farm_id}/solar_inspections/ppa\n  method: put\n  operationId: update_farm_inspection_ppa_rates\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /solar_farms/{solar_farm_id}/strings/{string_id}/child_geojson\n  method: get\n  operationId: get_string_child_geojson\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/summary\n  method: get\n  operationId: get_solar_farm_summary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/work_order_by_user_id\n  method: get\n  operationId: get_my_solar_farm_work_order_summaries_by_user_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/work_order_summaries\n  method: get\n  operationId: get_solar_farm_work_order_summaries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/work_orders\n  method: get\n  operationId:\
  \ get_solar_farm_work_orders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/work_orders\n  method: post\n  operationId: create_work_order\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /solar_farms/{solar_farm_id}/work_orders\n  method: put\n  operationId: update_work_order\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n \
  \     - high-value\n    audit: required\n- path: /solar_farms/{solar_farm_id}/work_orders\n  method: delete\n  operationId: delete_work_order\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}\n  method: get\n  operationId: get_solar_farm_work_order\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}/task_farm_objects\n  method: get\n  operationId: get_work_order_task_farm_objects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}/task_resolution\n  method: patch\n  operationId: update_work_order_task_resolution\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}/task_summaries\n  method: get\n  operationId: get_work_order_task_summaries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}/task_summaries_by_user\n  method: get\n  operationId: get_work_order_task_summaries_by_user\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}/tasks\n  method: get\n  operationId: get_work_order_tasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}/tasks\n  method: post\n  operationId: create_work_order_tasks\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}/tasks\n  method: put\n  operationId: update_work_order_tasks\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}/tasks\n  method: delete\n  operationId: delete_work_order_tasks\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}/tasks/defects\n  method: post\n  operationId: create_work_order_tasks_for_inspection_tag_id\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}/tasks/{task_id}\n  method: get\n  operationId: get_work_order_task\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}/tasks/{task_id}/defect\n  method: get\n  operationId: get_work_order_task_defect\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}/tasks/{task_id}/farm_object\n  method: get\n  operationId: get_work_order_task_farm_object\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}/tasks/{work_order_task_id}/files\n  method: get\n  operationId: get_work_order_task_files\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}/tasks/{work_order_task_id}/files\n  method: post\n  operationId: create_work_order_task_files\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}/tasks/{work_order_task_id}/files\n\
  \  method: delete\n  operationId: delete_work_order_task_files\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /solar_farms/{solar_farm_id}/work_orders/{work_order_id}/tasks_status_summary\n  method: get\n  operationId: get_solar_farm_work_order_tasks_status_summary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/work_orders_overview\n  method: get\n  operationId: get_user_work_orders_overview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_inspections/{inspection_id}/defects\n\
  \  method: get\n  operationId: get_inspection_defects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_inspections/{inspection_id}/exports/anomaly_docx\n  method: get\n  operationId: export_anomaly_locations_docx\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_inspections/{inspection_id}/findings\n  method: get\n  operationId: get_inspection_findings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /work_order_tasks/{work_order_id}/tasks/geopaginated_geojson\n  method: post\n  operationId: get_geopaginated_tasks_geojson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /ingestor/upload_sessions\n  method: post\n  operationId: create_ingestor_upload_session_endpoint_ingestor_upload_sessions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /solar_farms\n  method: get\n  operationId: get_solar_farms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/anomalies\n  method: patch\n  operationId: update_list_of_anomalies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /solar_farms/{solar_farm_id}\n  method: get\n  operationId: get_solar_farm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}\n  method: patch\n  operationId: update_solar_farm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /solar_farms/{solar_farm_id}/objects/geojson\n  method: get\n  operationId: get_farm_object_geojson_solar_farms__solar_farm_id__objects_geojson_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/solar_inspections\n  method: get\n  operationId: get_solar_inspection\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_farms/{solar_farm_id}/solar_inspections/defect_images\n  method: get\n  operationId: get_solar_inspections_defect_images\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_inspections/{inspection_id}/anomalies\n  method: get\n  operationId: get_inspection_anomalies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_inspections/{inspection_id}/anomalies/{defect_id}\n  method: get\n  operationId: get_anomaly\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_inspections/{inspection_id}/exports/anomaly_docx\n\
  \  method: get\n  operationId: export_anomaly_locations_docx\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_inspections/{inspection_id}/exports/csv\n  method: get\n  operationId: export_inspection_csv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_inspections/{inspection_id}/exports/defect_images\n  method: get\n  operationId: export_defect_images\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_inspections/{inspection_id}/exports/findings_pdf\n  method: get\n  operationId: export_findings_pdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_inspections/{inspection_id}/exports/kml\n\
  \  method: get\n  operationId: export_kml\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_inspections/{inspection_id}/exports/map_exports\n  method: get\n  operationId: export_map_exports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_inspections/{inspection_id}/exports/shapefiles\n  method: get\n  operationId: export_shapefile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solar_inspections/{inspection_id}/findings\n  method: get\n  operationId: get_inspection_findings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/ingestor/upload_sessions\n\
  \  method: post\n  operationId: apiv2ingestorupload_sessions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/solar_farms\n  method: get\n  operationId: apiv2solar_farms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/solar_farms/{solar_farm_uuid}\n  method: get\n  operationId: apiv2solar_farmssolar_farm_uuid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/solar_farms/{solar_farm_uuid}/contributors\n  method: get\n  operationId: apiv2solar_farmssolar_farm_uuidcontributors\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/solar_farms/{solar_farm_uuid}/solar_inspections\n  method: get\n  operationId: apiv2solar_farmssolar_farm_uuidsolar_inspections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/solar_inspections/{inspection_uuid}\n  method: get\n  operationId: apiv2solar_inspectionsinspection_uuid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/solar_inspections/{inspection_uuid}/defects\n  method: get\n  operationId: apiv2solar_inspectionsinspection_uuiddefects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/solar_inspections/{inspection_uuid}/jobs\n  method:\
  \ get\n  operationId: apiv2solar_inspectionsinspection_uuidjobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/solar_inspections/{inspection_uuid}/tile_maps\n  method: get\n  operationId: apiv2solar_inspectionsinspection_uuidtile_maps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/solar_inspections/{inspection_uuid}/token\n  method: get\n  operationId: apiv2solar_inspectionsinspection_uuidtoken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/upload_session/{upload_session_id}/status\n  method: get\n  operationId: apiv2upload_sessionupload_session_idstatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/token\n  method: post\n  operationId: get-api-access-token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/raptormaps/agentic-access/raptormaps-agentic-access.yml
summary_line: 71 operations · 17 acting
tags:
- Company
- Solar
- Artificial Intelligence
- Drone
- Energy
---
