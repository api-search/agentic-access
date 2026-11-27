---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 27
api_specs:
- filename: georgiacivicdata-org-datasets-api-openapi.yml
  format: yaml
  label: Georgia Civic Data Datasets API
  slug: georgiacivicdata-org-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiacivicdata-org/openapi/georgiacivicdata-org-datasets-api-openapi.yml
- filename: georgiacivicdata-org-datatalk-api-openapi.yml
  format: yaml
  label: Georgia Civic Data Datatalk API
  slug: georgiacivicdata-org-datatalk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiacivicdata-org/openapi/georgiacivicdata-org-datatalk-api-openapi.yml
- filename: georgiacivicdata-org-dimensions-api-openapi.yml
  format: yaml
  label: Georgia Civic Data Dimensions API
  slug: georgiacivicdata-org-dimensions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiacivicdata-org/openapi/georgiacivicdata-org-dimensions-api-openapi.yml
- filename: georgiacivicdata-org-discovery-api-openapi.yml
  format: yaml
  label: Georgia Civic Data Discovery API
  slug: georgiacivicdata-org-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiacivicdata-org/openapi/georgiacivicdata-org-discovery-api-openapi.yml
- filename: georgiacivicdata-org-geometry-api-openapi.yml
  format: yaml
  label: Georgia Civic Data Geometry API
  slug: georgiacivicdata-org-geometry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiacivicdata-org/openapi/georgiacivicdata-org-geometry-api-openapi.yml
- filename: georgiacivicdata-org-locate-api-openapi.yml
  format: yaml
  label: Georgia Civic Data Locate API
  slug: georgiacivicdata-org-locate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiacivicdata-org/openapi/georgiacivicdata-org-locate-api-openapi.yml
- filename: georgiacivicdata-org-meta-api-openapi.yml
  format: yaml
  label: Georgia Civic Data Meta API
  slug: georgiacivicdata-org-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/georgiacivicdata-org/openapi/georgiacivicdata-org-meta-api-openapi.yml
consequence_counts:
  read: 27
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Georgia Civic Data Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 30
overview: 'Georgia Civic Data exposes 30 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 27 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Georgia Civic Data
provider_slug: georgiacivicdata-org
slug: georgiacivicdata-org-agentic-access
source_filename: georgiacivicdata-org-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-09'\nmethod: generated\nsource: openapi/georgiacivicdata-org-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 30\n  by_action_class:\n    connected: 27\n    acting: 3\n  by_consequence:\n    read: 27\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: root__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /healthz\n  method: get\n  operationId: healthz_healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/school_attendance_zones/rows\n\
  \  method: get\n  operationId: read_zones_api_v1_datasets_school_attendance_zones_rows_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/school_attendance_zones\n  method: get\n  operationId: zones_schema_api_v1_datasets_school_attendance_zones_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/school_attendance_zones/contract\n  method: get\n  operationId: zones_contract_api_v1_datasets_school_attendance_zones_contract_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/school_attendance_zones/coverage\n  method: get\n  operationId: zones_coverage_api_v1_datasets_school_attendance_zones_coverage_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/school_attendance_zones/school_status\n  method: get\n  operationId: zones_school_status_api_v1_datasets_school_attendance_zones_school_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/school_attendance_zones/attendance_rules\n  method: get\n  operationId: zones_attendance_rules_api_v1_datasets_school_attendance_zones_attendance_rules_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/school_district_boundaries\n  method: get\n  operationId: districts_schema_api_v1_datasets_school_district_boundaries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/school_district_boundaries/rows\n  method: get\n  operationId: read_district_boundaries_api_v1_datasets_school_district_boundaries_rows_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/locate\n  method: get\n  operationId: lookup_get_api_v1_locate_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/locate\n  method: post\n  operationId: lookup_post_api_v1_locate_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets\n  method: get\n  operationId: list_datasets_api_v1_datasets_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/{name}\n  method: get\n  operationId: get_dataset_api_v1_datasets__name__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/{name}/contract\n  method: get\n  operationId: get_dataset_contract_api_v1_datasets__name__contract_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/{name}/openapi.json\n  method: get\n  operationId: get_dataset_openapi_api_v1_datasets__name__openapi_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/{name}/rows\n  method: get\n  operationId: get_rows_api_v1_datasets__name__rows_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/{name}/query\n  method: post\n  operationId: post_query_api_v1_datasets__name__query_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/datasets/{name}/download\n  method: get\n  operationId: download_api_v1_datasets__name__download_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/{name}/values\n  method: get\n  operationId: get_values_api_v1_datasets__name__values_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/{name}/aggregate\n  method: get\n  operationId: get_aggregate_api_v1_datasets__name__aggregate_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dimensions\n  method: get\n  operationId: list_dimensions_api_v1_dimensions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dimensions/{name}\n  method: get\n  operationId: get_dimension_api_v1_dimensions__name__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dimensions/{name}/rows\n  method: get\n  operationId: get_dimension_rows_api_v1_dimensions__name__rows_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search\n  method: get\n  operationId: search_api_v1_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/resolve\n  method: get\n  operationId: resolve_api_v1_resolve_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datatalk/sessions\n  method: post\n  operationId: create_session_api_v1_datatalk_sessions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/datatalk/sessions/{session_id}/messages\n  method: post\n  operationId:\
  \ post_message_api_v1_datatalk_sessions__session_id__messages_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/datatalk/sessions/{session_id}/results/{result_id}.xlsx\n  method: get\n  operationId: download_excel_api_v1_datatalk_sessions__session_id__results__result_id__xlsx_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datatalk/sessions/{session_id}/analyses/{analysis_id}.py\n  method: get\n  operationId: download_analysis_script_api_v1_datatalk_sessions__session_id__analyses__analysis_id__py_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n"
source_yaml_url: https://artifacts.apis.io/georgiacivicdata-org/agentic-access/georgiacivicdata-org-agentic-access.yml
summary_line: 30 operations · 3 acting
tags:
- Data
- Public Data
- Georgia
- MCP
---
