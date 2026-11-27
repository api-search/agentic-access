---
acting_count: 19
action_class_counts:
  acting: 19
  connected: 13
api_specs:
- filename: kamai-io-blueprints-actions-api-openapi.yml
  format: yaml
  label: Kamai Blueprints / Actions API
  slug: kamai-io-blueprints-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kamai-io/openapi/kamai-io-blueprints-actions-api-openapi.yml
- filename: kamai-io-blueprints-api-openapi.yml
  format: yaml
  label: Kamai Blueprints API
  slug: kamai-io-blueprints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kamai-io/openapi/kamai-io-blueprints-api-openapi.yml
- filename: kamai-io-blueprints-drawing-text-api-openapi.yml
  format: yaml
  label: Kamai Blueprints / Drawing text API
  slug: kamai-io-blueprints-drawing-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kamai-io/openapi/kamai-io-blueprints-drawing-text-api-openapi.yml
- filename: kamai-io-blueprints-files-api-openapi.yml
  format: yaml
  label: Kamai Blueprints / Files API
  slug: kamai-io-blueprints-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kamai-io/openapi/kamai-io-blueprints-files-api-openapi.yml
- filename: kamai-io-blueprints-markups-api-openapi.yml
  format: yaml
  label: Kamai Blueprints / Markups API
  slug: kamai-io-blueprints-markups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kamai-io/openapi/kamai-io-blueprints-markups-api-openapi.yml
- filename: kamai-io-conversations-api-openapi.yml
  format: yaml
  label: Kamai Conversations API
  slug: kamai-io-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kamai-io/openapi/kamai-io-conversations-api-openapi.yml
- filename: kamai-io-messages-api-openapi.yml
  format: yaml
  label: Kamai Messages API
  slug: kamai-io-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kamai-io/openapi/kamai-io-messages-api-openapi.yml
- filename: kamai-io-projects-api-openapi.yml
  format: yaml
  label: Kamai Projects API
  slug: kamai-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kamai-io/openapi/kamai-io-projects-api-openapi.yml
- filename: kamai-io-projects-jobs-api-openapi.yml
  format: yaml
  label: Kamai Projects / Jobs API
  slug: kamai-io-projects-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kamai-io/openapi/kamai-io-projects-jobs-api-openapi.yml
- filename: kamai-io-turns-api-openapi.yml
  format: yaml
  label: Kamai Turns API
  slug: kamai-io-turns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kamai-io/openapi/kamai-io-turns-api-openapi.yml
consequence_counts:
  physical: 1
  read: 13
  write: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Kamai Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/conversations/{conversation_id}/messages
operation_count: 32
overview: 'Kamai exposes 32 API operations that an AI agent could call, of which 19 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read, 18 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Kamai
provider_slug: kamai-io
slug: kamai-io-agentic-access
source_filename: kamai-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/kamai-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 32\n  by_action_class:\n    acting: 19\n    connected: 13\n  by_consequence:\n    write: 18\n    read: 13\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/blueprints/upload\n  method: post\n  operationId: upload_blueprint_v1_blueprints_upload_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/blueprints/upload/init\n  method: post\n  operationId: init_blueprint_upload_v1_blueprints_upload_init_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/blueprints/upload/complete\n  method: post\n  operationId: complete_blueprint_upload_v1_blueprints_upload_complete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/blueprints/{blueprint_id}/files\n  method: get\n  operationId: get_blueprint_file_urls_v1_blueprints__blueprint_id__files_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/blueprints/{blueprint_id}/words\n\
  \  method: get\n  operationId: get_sheet_words_v1_blueprints__blueprint_id__words_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/blueprints/{blueprint_id}/tables\n  method: get\n  operationId: list_printed_tables_v1_blueprints__blueprint_id__tables_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/blueprints/{blueprint_id}/tables/{table_id}\n  method: get\n  operationId: get_printed_table_v1_blueprints__blueprint_id__tables__table_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/blueprints/{blueprint_id}/markups\n  method: get\n  operationId: list_markups_v1_blueprints__blueprint_id__markups_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/blueprints/{blueprint_id}/markups\n  method: post\n  operationId: create_markup_v1_blueprints__blueprint_id__markups_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/blueprints/{blueprint_id}/markups/{markup_id}\n  method: patch\n  operationId: update_markup_v1_blueprints__blueprint_id__markups__markup_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/blueprints/{blueprint_id}/markups/{markup_id}\n\
  \  method: delete\n  operationId: delete_markup_v1_blueprints__blueprint_id__markups__markup_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/blueprints/{blueprint_id}/markups/clip\n  method: post\n  operationId: clip_markups_v1_blueprints__blueprint_id__markups_clip_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/blueprints/{blueprint_id}\n  method: get\n  operationId: get_blueprint_v1_blueprints__blueprint_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/blueprints/{blueprint_id}\n  method: put\n  operationId: update_blueprint_v1_blueprints__blueprint_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/blueprints/{blueprint_id}/rotation\n  method: put\n  operationId: set_blueprint_rotation_v1_blueprints__blueprint_id__rotation_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/jobs\n  method: get\n  operationId: list_project_jobs_v1_projects__project_id__jobs_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/jobs/{job_id}\n  method: get\n  operationId: get_project_job_v1_projects__project_id__jobs__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}/jobs/{job_id}\n  method: delete\n  operationId: delete_project_job_v1_projects__project_id__jobs__job_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/jobs/{job_id}/cancel\n  method: post\n  operationId: cancel_project_job_v1_projects__project_id__jobs__job_id__cancel_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects\n  method: get\n  operationId: list_projects_v1_projects_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects\n  method: post\n  operationId: create_project_v1_projects_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}\n  method: get\n  operationId: get_project_v1_projects__project_id__get\n  x-agentic-access:\n \
  \   action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}\n  method: patch\n  operationId: update_project_v1_projects__project_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}\n  method: delete\n  operationId: delete_project_v1_projects__project_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/sheets\n  method: get\n  operationId: list_sheets_v1_projects__project_id__sheets_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/conversations\n  method: post\n  operationId: create_conversation_v1_conversations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/conversations\n  method: get\n  operationId: list_conversations_v1_conversations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/conversations/{conversation_id}\n  method: get\n  operationId: get_conversation_v1_conversations__conversation_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/conversations/{conversation_id}\n  method: patch\n  operationId: rename_conversation_v1_conversations__conversation_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/conversations/{conversation_id}\n  method: delete\n  operationId: delete_conversation_v1_conversations__conversation_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/conversations/{conversation_id}/messages\n  method: post\n  operationId: send_message_v1_conversations__conversation_id__messages_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/conversations/{conversation_id}/turns/{turn_id}/feedback\n  method: post\n  operationId: rate_turn_v1_conversations__conversation_id__turns__turn_id__feedback_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/kamai-io/agentic-access/kamai-io-agentic-access.yml
summary_line: 32 operations · 19 acting
tags:
- Construction
- Artificial Intelligence
- Blueprint Extraction
- Takeoff
- Estimation
- RFI extraction
- Submittal review
- Spec review
---
