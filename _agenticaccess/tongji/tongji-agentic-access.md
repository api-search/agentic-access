---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 39
api_specs:
- filename: tongji-ai-services-api-openapi.yml
  format: yaml
  label: Tongji University AI Services API
  slug: tongji-ai-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tongji/openapi/tongji-ai-services-api-openapi.yml
- filename: tongji-assets-and-procurement-api-openapi.yml
  format: yaml
  label: Tongji University Assets and Procurement API
  slug: tongji-assets-and-procurement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tongji/openapi/tongji-assets-and-procurement-api-openapi.yml
- filename: tongji-education-data-verification-api-openapi.yml
  format: yaml
  label: Tongji University Education Data Verification API
  slug: tongji-education-data-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tongji/openapi/tongji-education-data-verification-api-openapi.yml
- filename: tongji-library-api-openapi.yml
  format: yaml
  label: Tongji University Library API
  slug: tongji-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tongji/openapi/tongji-library-api-openapi.yml
- filename: tongji-reference-metadata-api-openapi.yml
  format: yaml
  label: Tongji University Reference Metadata API
  slug: tongji-reference-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tongji/openapi/tongji-reference-metadata-api-openapi.yml
- filename: tongji-research-api-openapi.yml
  format: yaml
  label: Tongji University Research API
  slug: tongji-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tongji/openapi/tongji-research-api-openapi.yml
consequence_counts:
  read: 39
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Tongji University Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 42
overview: 'Tongji University exposes 42 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 39 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tongji University
provider_slug: tongji
slug: tongji-agentic-access
source_filename: tongji-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: generated\nsource: openapi/tongji-ai-services-api-openapi.yml, openapi/tongji-assets-and-procurement-api-openapi.yml,\n  openapi/tongji-education-data-verification-api-openapi.yml, openapi/tongji-library-api-openapi.yml,\n  openapi/tongji-reference-metadata-api-openapi.yml, openapi/tongji-research-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 42\n  by_action_class:\n    connected: 39\n    acting: 3\n  by_consequence:\n    read: 39\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/ai/audio/transcriptions/result\n  method: get\n  operationId: v1_ai_audio_transcriptions_result\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ai/audio/transcriptions/task\n  method: post\n  operationId: v1_ai_audio_transcriptions_task\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ai/tools/file2md/result\n  method: get\n  operationId: v1_ai_tools_file2md_result\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ai/tools/file2md/task\n  method: post\n  operationId: v1_ai_tools_file2md_task\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/dc/contract_info/contract\n  method: get\n  operationId: v1_dc_contract_info_contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rt/purchase/contract_info_by_number\n  method: get\n  operationId: v1_rt_purchase_contract_info_by_number\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rt/purchase/contract_info_by_org_supplier\n  method: get\n  operationId: v1_rt_purchase_contract_info_by_org_supplier\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/dc/asset/equipment_info\n  method: get\n  operationId: v2_dc_asset_equipment_info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/dc/asset/purchase_requisition_info\n  method: get\n  operationId: v2_dc_asset_purchase_requisition_info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/infra/education_data/degree\n  method: get\n  operationId: v1_infra_education_data_degree\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/infra/education_data/education\n  method: get\n  operationId: v1_infra_education_data_education\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/infra/education_data/employee_insurance\n  method: get\n  operationId: v1_infra_education_data_employee_insurance\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/infra/education_data/face_check\n  method: post\n  operationId: v1_infra_education_data_face_check\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/infra/education_data/id_card_info_check\n  method: get\n  operationId: v1_infra_education_data_id_card_info_check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/infra/education_data/id_card_info_query\n  method: get\n  operationId: v1_infra_education_data_id_card_info_query\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/infra/education_data/school_roll\n  method: get\n  operationId: v1_infra_education_data_school_roll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/infra/education_data/sh_qrcode_query\n  method: get\n  operationId: v1_infra_education_data_sh_qrcode_query\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dc/lib/lib_access_control\n  method: get\n  operationId: v1_dc_lib_lib_access_control\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rt/lib/lib_access\n  method: get\n  operationId: v1_rt_lib_lib_access\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v2/dc/lib/lend_info_all\n  method: get\n  operationId: v2_dc_lib_lend_info_all\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/rt/book/library_current_borrow\n  method: get\n  operationId: v2_rt_book_library_current_borrow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/metadata/asset/campus_gate\n  method: get\n  operationId: v1_metadata_asset_campus_gate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/metadata/meeting/meeting_room\n  method: get\n  operationId: v1_metadata_meeting_meeting_room\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/metadata/teacher/send_user_types\n  method: get\n  operationId: v1_metadata_teacher_send_user_types\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/metadata/teacher/status\n  method: get\n  operationId: v1_metadata_teacher_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/metadata/teacher/tech_job_code\n  method: get\n  operationId: v1_metadata_teacher_tech_job_code\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/metadata/teacher/tech_job_level_code\n  method: get\n  operationId: v1_metadata_teacher_tech_job_level_code\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/metadata/teacher/tech_level_of_workers_code\n  method: get\n  operationId: v1_metadata_teacher_tech_level_of_workers_code\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/metadata/teacher/title_code\n  method: get\n  operationId: v1_metadata_teacher_title_code\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/metadata/teacher/types\n  method: get\n  operationId: v1_metadata_teacher_types\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/metadata/user/person_idcard_type\n  method: get\n  operationId: v1_metadata_user_person_idcard_type\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/metadata/user/sex_code\n  method: get\n  operationId: v1_metadata_user_sex_code\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/metadata/student/accom_building_code\n  method: get\n  operationId: v2_metadata_student_accom_building_code\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/metadata/student/accom_region_code\n  method: get\n  operationId: v2_metadata_student_accom_region_code\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rt/research/patent\n  method: get\n  operationId: v1_rt_research_patent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rt/research/software_works\n  method: get\n  operationId: v1_rt_research_software_works\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/dc/research/longitudinal_project_for_PD\n  method: get\n  operationId: v2_dc_research_longitudinal_project_for_PD\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/dc/research/longitudinal_project_fund\n  method: get\n  operationId: v2_dc_research_longitudinal_project_fund\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/dc/research/patent\n  method: get\n  operationId: v2_dc_research_patent\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/dc/research/reward\n  method: get\n  operationId: v2_dc_research_reward\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/dc/research/scientific_paper_data\n  method: get\n  operationId: v2_dc_research_scientific_paper_data\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/dc/research/work\n  method: get\n  operationId: v2_dc_research_work\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tongji/agentic-access/tongji-agentic-access.yml
summary_line: 42 operations · 3 acting
tags:
- University
- Higher Education
- Education
- China
- Shanghai
- Double First-Class
- Open Platform
- Campus Data
- Identity Federation
- Research Data
- Library
- Course Catalog
- Reference Data
---
