---
acting_count: 62
action_class_counts:
  acting: 62
  connected: 47
api_specs:
- filename: refuel-ai-applications-api-openapi.yml
  format: yaml
  label: Refuel Applications API
  slug: refuel-ai-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refuel-ai/openapi/refuel-ai-applications-api-openapi.yml
- filename: refuel-ai-access-api-openapi.yml
  format: yaml
  label: Refuel Access API
  slug: refuel-ai-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refuel-ai/openapi/refuel-ai-access-api-openapi.yml
- filename: refuel-ai-csp-reports-api-openapi.yml
  format: yaml
  label: Refuel Csp Reports API
  slug: refuel-ai-csp-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refuel-ai/openapi/refuel-ai-csp-reports-api-openapi.yml
- filename: refuel-ai-datasets-api-openapi.yml
  format: yaml
  label: Refuel Datasets API
  slug: refuel-ai-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refuel-ai/openapi/refuel-ai-datasets-api-openapi.yml
- filename: refuel-ai-finetuned-models-api-openapi.yml
  format: yaml
  label: Refuel Finetuned Models API
  slug: refuel-ai-finetuned-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refuel-ai/openapi/refuel-ai-finetuned-models-api-openapi.yml
- filename: refuel-ai-integrations-api-openapi.yml
  format: yaml
  label: Refuel Integrations API
  slug: refuel-ai-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refuel-ai/openapi/refuel-ai-integrations-api-openapi.yml
- filename: refuel-ai-labs-api-openapi.yml
  format: yaml
  label: Refuel Labs API
  slug: refuel-ai-labs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refuel-ai/openapi/refuel-ai-labs-api-openapi.yml
- filename: refuel-ai-models-api-openapi.yml
  format: yaml
  label: Refuel Models API
  slug: refuel-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refuel-ai/openapi/refuel-ai-models-api-openapi.yml
- filename: refuel-ai-projects-api-openapi.yml
  format: yaml
  label: Refuel Projects API
  slug: refuel-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refuel-ai/openapi/refuel-ai-projects-api-openapi.yml
- filename: refuel-ai-schema-api-openapi.yml
  format: yaml
  label: Refuel Schema API
  slug: refuel-ai-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refuel-ai/openapi/refuel-ai-schema-api-openapi.yml
- filename: refuel-ai-tasks-api-openapi.yml
  format: yaml
  label: Refuel Tasks API
  slug: refuel-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refuel-ai/openapi/refuel-ai-tasks-api-openapi.yml
- filename: refuel-ai-team-api-openapi.yml
  format: yaml
  label: Refuel Team API
  slug: refuel-ai-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refuel-ai/openapi/refuel-ai-team-api-openapi.yml
- filename: refuel-ai-teams-api-openapi.yml
  format: yaml
  label: Refuel Teams API
  slug: refuel-ai-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refuel-ai/openapi/refuel-ai-teams-api-openapi.yml
- filename: refuel-ai-usage-api-openapi.yml
  format: yaml
  label: Refuel Usage API
  slug: refuel-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refuel-ai/openapi/refuel-ai-usage-api-openapi.yml
- filename: refuel-ai-user-api-openapi.yml
  format: yaml
  label: Refuel User API
  slug: refuel-ai-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refuel-ai/openapi/refuel-ai-user-api-openapi.yml
- filename: refuel-ai-users-api-openapi.yml
  format: yaml
  label: Refuel Users API
  slug: refuel-ai-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refuel-ai/openapi/refuel-ai-users-api-openapi.yml
- filename: refuel-ai-webhook-api-openapi.yml
  format: yaml
  label: Refuel Webhook API
  slug: refuel-ai-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refuel-ai/openapi/refuel-ai-webhook-api-openapi.yml
- filename: refuel-ai-webhooks-api-openapi.yml
  format: yaml
  label: Refuel Webhooks API
  slug: refuel-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refuel-ai/openapi/refuel-ai-webhooks-api-openapi.yml
- filename: refuel-ai-fastapi-api-openapi.yml
  format: yaml
  label: Refuel Fast API
  slug: refuel-ai-fastapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refuel-ai/openapi/refuel-ai-fastapi-api-openapi.yml
consequence_counts:
  physical: 1
  read: 47
  write: 61
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Refuel Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /applications/{applicationName}/label
operation_count: 109
overview: 'Refuel exposes 109 API operations that an AI agent could call, of which 62 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 47 read, 61 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Refuel
provider_slug: refuel-ai
slug: refuel-ai-agentic-access
source_filename: refuel-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/refuel-ai-access-api-openapi.yml, openapi/refuel-ai-applications-api-openapi.yml,\n  openapi/refuel-ai-csp-reports-api-openapi.yml, openapi/refuel-ai-datasets-api-openapi.yml,\n  openapi/refuel-ai-fastapi-api-openapi.yml, openapi/refuel-ai-finetuned-models-api-openapi.yml,\n  openapi/refuel-ai-integrations-api-openapi.yml, openapi/refuel-ai-labs-api-openapi.yml, openapi/refuel-ai-models-api-openapi.yml,\n  openapi/refuel-ai-projects-api-openapi.yml, openapi/refuel-ai-schema-api-openapi.yml, openapi/refuel-ai-tasks-api-openapi.yml,\n  openapi/refuel-ai-team-api-openapi.yml, openapi/refuel-ai-teams-api-openapi.yml, openapi/refuel-ai-usage-api-openapi.yml,\n  openapi/refuel-ai-user-api-openapi.yml, openapi/refuel-ai-users-api-openapi.yml, openapi/refuel-ai-webhook-api-openapi.yml,\n  openapi/refuel-ai-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n\
  \  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 109\n  by_action_class:\n    acting: 62\n    connected: 47\n  by_consequence:\n    write: 61\n    read: 47\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /access/llm\n  method: post\n  operationId: request_llm_access_access_llm_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /access/llm/interactions\n  method: post\n  operationId: handle_llm_slack_interactions_access_llm_interactions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n \
  \   escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /access/product\n  method: post\n  operationId: request_product_access_access_product_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /access/product/interactions\n  method: post\n  operationId: handle_product_slack_interactions_access_product_interactions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications\n  method: get\n  operationId: get_team_applications_applications_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{application_id}\n  method: get\n  operationId: get_application_applications__application_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{application_id}\n  method: delete\n  operationId: delete_application_applications__application_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/{application_id}/label\n  method: post\n  operationId: online_label_applications__application_id__label_post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/{application_id}/items/{item_id}\n  method: get\n  operationId: get_application_item_applications__application_id__items__item_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{application_id}/items\n  method: get\n  operationId: get_items_from_application_applications__application_id__items_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{application_id}/items/{item_id}/label\n  method: post\n  operationId: application_feedback_applications__application_id__items__item_id__label_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/{application_id}/usage\n  method: get\n  operationId: get_application_usage_applications__application_id__usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{applicationName}/label\n  method: post\n  operationId: labelWithApplication\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /csp-reports\n  method:\
  \ post\n  operationId: csp_reports_csp_reports_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /datasets/url\n  method: post\n  operationId: get_presigned_url_datasets_url_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasets/infer_schema\n  method: post\n  operationId: infer_schema_datasets_infer_schema_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /datasets/ingest\n  method: post\n  operationId:\
  \ ingest_dataset_datasets_ingest_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /datasets\n  method: get\n  operationId: get_datasets_datasets_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasets/{dataset_id}\n  method: get\n  operationId: get_items_from_dataset_datasets__dataset_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasets/{dataset_id}\n  method: delete\n  operationId: delete_dataset_datasets__dataset_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /datasets/{dataset_id}\n  method: patch\n  operationId: update_dataset_datasets__dataset_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /datasets/{dataset_id}/projects\n  method: get\n  operationId: get_dataset_projects_datasets__dataset_id__projects_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasets/{dataset_id}/projects/{project_id}\n  method: post\n  operationId: add_project_to_dataset_datasets__dataset_id__projects__project_id__post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /datasets/{dataset_id}/projects/{project_id}\n  method: delete\n  operationId: delete_project_from_dataset_datasets__dataset_id__projects__project_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /datasets/{dataset_id}/items/{item_id}\n  method: get\n  operationId: get_item_from_dataset_datasets__dataset_id__items__item_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /datasets/{dataset_id}/items/{item_id}\n  method: delete\n  operationId: delete_item_from_dataset_datasets__dataset_id__items__item_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /datasets/{dataset_id}/items\n  method: post\n  operationId: add_items_to_dataset_datasets__dataset_id__items_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /datasets/{dataset_id}/exports\n  method: post\n  operationId: export_dataset_datasets__dataset_id__exports_post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /datasets/{dataset_id}/exports/{export_id}\n  method: get\n  operationId: download_dataset_datasets__dataset_id__exports__export_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasets/{dataset_id}/sample\n  method: post\n  operationId: sample_dataset_datasets__dataset_id__sample_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /datasets/{dataset_id}/append\n  method: post\n  operationId: append_dataset_datasets__dataset_id__append_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /\n  method: get\n  operationId: read_root__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /finetuned_models/{model_id}\n  method: get\n  operationId: get_finetuned_model_from_id_finetuned_models__model_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /finetuned_models/{model_id}\n  method: delete\n  operationId: delete_finetuned_model_from_id_finetuned_models__model_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finetuned_models/{model_id}\n  method: patch\n  operationId: update_finetuned_model_finetuned_models__model_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integrations\n  method: get\n  operationId: get_integrations_integrations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integrations/{integration_id}\n  method: get\n  operationId: get_integration_integrations__integration_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integrations/{integration_id}\n  method: patch\n  operationId: update_integration_integrations__integration_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /labs/label\n  method: post\n  operationId: label_labs_label_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /labs/feedback\n  method: post\n  operationId: collect_feedback_labs_feedback_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /models\n  method: get\n  operationId: get_models_models_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects\n  method: get\n  operationId: get_projects_projects_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects\n  method: post\n  operationId: create_project_projects_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}\n\
  \  method: get\n  operationId: get_project_projects__project_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}\n  method: delete\n  operationId: delete_project_projects__project_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}/datasets\n  method: post\n  operationId: ingest_dataset_v2_projects__project_id__datasets_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /projects/{project_id}/tasks\n  method: get\n  operationId: get_tasks_projects__project_id__tasks_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/tasks\n  method: post\n  operationId: create_task_projects__project_id__tasks_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}/applications\n  method: get\n  operationId: get_applications_projects__project_id__applications_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/applications\n  method: post\n  operationId:\
  \ create_application_projects__project_id__applications_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}/finetuned_models\n  method: get\n  operationId: get_finetuned_models_for_project_task_projects__project_id__finetuned_models_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/finetuned_models\n  method: post\n  operationId: finetune_model_for_task_projects__project_id__finetuned_models_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n   \
  \   triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schema\n  method: post\n  operationId: validate_schema_schema_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks\n  method: get\n  operationId: get_team_tasks_tasks_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{task_id}\n  method: get\n  operationId: get_task_tasks__task_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{task_id}\n  method: post\n  operationId: edit_task_tasks__task_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{task_id}\n  method: delete\n  operationId: delete_task_tasks__task_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{task_id}/models\n  method: get\n  operationId: get_task_models_tasks__task_id__models_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{task_id}/subtasks/{subtask_id}\n  method: delete\n  operationId: delete_subtask_tasks__task_id__subtasks__subtask_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n   \
  \ token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{task_id}/transforms/{transform_id}\n  method: delete\n  operationId: delete_transform_tasks__task_id__transforms__transform_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{task_id}/datasets/{dataset_id}\n  method: get\n  operationId: get_items_from_task_run_tasks__task_id__datasets__dataset_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{task_id}/seedset\n  method: get\n  operationId: get_items_from_seedset_tasks__task_id__seedset_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{task_id}/evalset\n  method: get\n  operationId: get_items_from_evalset_tasks__task_id__evalset_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{task_id}/evalset\n  method: post\n  operationId: create_evalset_tasks__task_id__evalset_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{task_id}/runs/{dataset_id}/metrics\n  method: get\n  operationId: get_metrics_for_task_run_tasks__task_id__runs__dataset_id__metrics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{task_id}/evalset/metrics\n  method: get\n  operationId: get_evalset_metrics_for_task_run_tasks__task_id__evalset_metrics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{task_id}/runs/{dataset_id}\n  method: get\n  operationId: get_task_run_tasks__task_id__runs__dataset_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{task_id}/runs/{dataset_id}\n  method: post\n  operationId: update_task_run_tasks__task_id__runs__dataset_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /tasks/{task_id}/runs/{dataset_id}\n  method: delete\n  operationId: clear_task_run_tasks__task_id__runs__dataset_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{task_id}/runs\n  method: get\n  operationId: get_task_runs_tasks__task_id__runs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{task_id}/runs\n  method: post\n  operationId: update_task_run_v2_tasks__task_id__runs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{task_id}/datasets/{dataset_id}/items/{item_id}/label\n  method: get\n  operationId: preview_labels_v2_tasks__task_id__datasets__dataset_id__items__item_id__label_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{task_id}/datasets/{dataset_id}/items/{item_id}/label\n  method: post\n  operationId: edit_labels_v2_tasks__task_id__datasets__dataset_id__items__item_id__label_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{task_id}/evalset/items/{item_id}\n  method: delete\n  operationId: remove_item_from_evalset_tasks__task_id__evalset_items__item_id__delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{task_id}/evalset/items\n  method: post\n  operationId: add_item_to_evalset_tasks__task_id__evalset_items_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{task_id}/seedset/items/{item_id}\n  method: delete\n  operationId: remove_item_from_seedset_tasks__task_id__seedset_items__item_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{task_id}/seedset/items\n  method: post\n  operationId: add_item_to_seedset_tasks__task_id__seedset_items_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{task_id}/datasets/{dataset_id}/items/{item_id}\n  method: get\n  operationId: get_item_from_task_run_tasks__task_id__datasets__dataset_id__items__item_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{task_id}/datasets/{dataset_id}/items/{item_id}\n  method: post\n  operationId: modify_item_properties_tasks__task_id__datasets__dataset_id__items__item_id__post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{task_id}/evalset/runs\n  method: get\n  operationId: get_evalset_run_tasks__task_id__evalset_runs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{task_id}/evalset/runs\n  method: post\n  operationId: update_task_run_evalset_tasks__task_id__evalset_runs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{task_id}/{tag}/exports\n  method: post\n\
  \  operationId: export_task_tasks__task_id___tag__exports_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{task_id}/{tag}/exports/{export_id}\n  method: get\n  operationId: download_export_task_tasks__task_id___tag__exports__export_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{task_id}/taxonomies/{taxonomy_id}\n  method: get\n  operationId: get_taxonomy_tasks__task_id__taxonomies__taxonomy_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{task_id}/taxonomies/{taxonomy_id}\n  method: post\n  operationId:\
  \ add_labels_to_taxonomy_with_file_tasks__task_id__taxonomies__taxonomy_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{task_id}/taxonomies/{taxonomy_id}\n  method: delete\n  operationId: delete_taxonomy_tasks__task_id__taxonomies__taxonomy_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{task_id}/taxonomies\n  method: post\n  operationId: create_taxonomy_with_labels_file_tasks__task_id__taxonomies_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{task_id}/taxonomies/{taxonomy_id}/labels/{label_id}\n  method: delete\n  operationId: delete_subtask_label_tasks__task_id__taxonomies__taxonomy_id__labels__label_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{task_id}/taxonomies/{taxonomy_id}/labels/{label_id}\n  method: patch\n  operationId: edit_taxonomy_label_tasks__task_id__taxonomies__taxonomy_id__labels__label_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{task_id}/taxonomies/{taxonomy_id}/duplicate\n  method: post\n  operationId: duplicate_taxonomy_tasks__task_id__taxonomies__taxonomy_id__duplicate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{task_id}/calibrations\n  method: get\n  operationId: get_calibration_models_tasks__task_id__calibrations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{task_id}/calibrations\n  method: post\n  operationId: calibrate_task_tasks__task_id__calibrations_post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{task_id}/calibrations/{calibration_id}\n  method: get\n  operationId: get_calibration_model_from_id_tasks__task_id__calibrations__calibration_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (36 KB total) ---\n# Full source: https://artifacts.apis.io/refuel-ai/agentic-access/refuel-ai-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/refuel-ai/agentic-access/refuel-ai-agentic-access.yml
summary_line: 109 operations · 62 acting
tags:
- Artificial Intelligence
- LLM
- Data Labeling
- Data Enrichment
- Autolabel
- Machine Learning
- Data Quality
- Training Data
- Fine-Tuning
- Data Transformation
- Entity Resolution
- Content Moderation
- A2A
---
