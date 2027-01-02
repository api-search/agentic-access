---
acting_count: 70
action_class_counts:
  acting: 70
  connected: 72
api_specs:
- filename: inferedge-agents-api-openapi.yml
  format: yaml
  label: InferEdge Agents API
  slug: inferedge-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inferedge/openapi/inferedge-agents-api-openapi.yml
- filename: inferedge-auth-api-openapi.yml
  format: yaml
  label: InferEdge Auth API
  slug: inferedge-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inferedge/openapi/inferedge-auth-api-openapi.yml
- filename: inferedge-catalog-api-openapi.yml
  format: yaml
  label: InferEdge Catalog API
  slug: inferedge-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inferedge/openapi/inferedge-catalog-api-openapi.yml
- filename: inferedge-cli-api-openapi.yml
  format: yaml
  label: InferEdge Cli API
  slug: inferedge-cli-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inferedge/openapi/inferedge-cli-api-openapi.yml
- filename: inferedge-datasets-api-openapi.yml
  format: yaml
  label: InferEdge Datasets API
  slug: inferedge-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inferedge/openapi/inferedge-datasets-api-openapi.yml
- filename: inferedge-evaluators-api-openapi.yml
  format: yaml
  label: InferEdge Evaluators API
  slug: inferedge-evaluators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inferedge/openapi/inferedge-evaluators-api-openapi.yml
- filename: inferedge-experiments-api-openapi.yml
  format: yaml
  label: InferEdge Experiments API
  slug: inferedge-experiments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inferedge/openapi/inferedge-experiments-api-openapi.yml
- filename: inferedge-fixtures-api-openapi.yml
  format: yaml
  label: InferEdge Fixtures API
  slug: inferedge-fixtures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inferedge/openapi/inferedge-fixtures-api-openapi.yml
- filename: inferedge-health-api-openapi.yml
  format: yaml
  label: InferEdge Health API
  slug: inferedge-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inferedge/openapi/inferedge-health-api-openapi.yml
- filename: inferedge-imports-api-openapi.yml
  format: yaml
  label: InferEdge Imports API
  slug: inferedge-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inferedge/openapi/inferedge-imports-api-openapi.yml
- filename: inferedge-inbox-api-openapi.yml
  format: yaml
  label: InferEdge Inbox API
  slug: inferedge-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inferedge/openapi/inferedge-inbox-api-openapi.yml
- filename: inferedge-llm-providers-api-openapi.yml
  format: yaml
  label: InferEdge llm providers API
  slug: inferedge-llm-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inferedge/openapi/inferedge-llm-providers-api-openapi.yml
- filename: inferedge-meta-api-openapi.yml
  format: yaml
  label: InferEdge Meta API
  slug: inferedge-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inferedge/openapi/inferedge-meta-api-openapi.yml
- filename: inferedge-otel-api-openapi.yml
  format: yaml
  label: InferEdge Otel API
  slug: inferedge-otel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inferedge/openapi/inferedge-otel-api-openapi.yml
- filename: inferedge-review-api-openapi.yml
  format: yaml
  label: InferEdge Review API
  slug: inferedge-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inferedge/openapi/inferedge-review-api-openapi.yml
- filename: inferedge-site-api-openapi.yml
  format: yaml
  label: InferEdge Site API
  slug: inferedge-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inferedge/openapi/inferedge-site-api-openapi.yml
- filename: inferedge-tokens-api-openapi.yml
  format: yaml
  label: InferEdge Tokens API
  slug: inferedge-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inferedge/openapi/inferedge-tokens-api-openapi.yml
- filename: inferedge-trace-sources-api-openapi.yml
  format: yaml
  label: InferEdge trace sources API
  slug: inferedge-trace-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inferedge/openapi/inferedge-trace-sources-api-openapi.yml
- filename: inferedge-traces-api-openapi.yml
  format: yaml
  label: InferEdge Traces API
  slug: inferedge-traces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inferedge/openapi/inferedge-traces-api-openapi.yml
- filename: inferedge-users-api-openapi.yml
  format: yaml
  label: InferEdge Users API
  slug: inferedge-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inferedge/openapi/inferedge-users-api-openapi.yml
- filename: inferedge-workspaces-api-openapi.yml
  format: yaml
  label: InferEdge Workspaces API
  slug: inferedge-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inferedge/openapi/inferedge-workspaces-api-openapi.yml
consequence_counts:
  read: 72
  safety-critical: 2
  write: 68
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: InferEdge Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/agents/{agent}/imports/{import_id}/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/tokens/{token_id}
operation_count: 142
overview: 'InferEdge exposes 142 API operations that an AI agent could call, of which 70 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 72 read, 68 write, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: InferEdge
provider_slug: inferedge
slug: inferedge-agentic-access
source_filename: inferedge-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: generated\nsource: openapi/evalkit-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 142\n  by_action_class:\n    connected: 72\n    acting: 70\n  by_consequence:\n    read: 72\n    write: 68\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /api/cli\n  method: get\n  operationId: cli_info_api_cli_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health\n  method: get\n  operationId: health_api_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/auth/providers\n  method: get\n  operationId: providers_api_auth_providers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/login\n  method: post\n  operationId: login_api_auth_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/download-ticket\n  method: post\n  operationId: download_ticket_api_auth_download_ticket_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/logout\n\
  \  method: post\n  operationId: logout_api_auth_logout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/me\n  method: get\n  operationId: me_api_auth_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/oidc/register\n  method: post\n  operationId: register_identity_api_auth_oidc_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/appearance\n  method: get\n  operationId: get_appearance_api_appearance_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/datasets\n  method: get\n  operationId: list_all_api_datasets_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/datasets\n  method: post\n  operationId: create_api_datasets_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/datasets/{ref}\n  method: get\n  operationId: get_dataset_api_datasets__ref__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/datasets/{ref}/cases\n\
  \  method: get\n  operationId: list_cases_api_datasets__ref__cases_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/datasets/{ref}/cases/{case_id}\n  method: get\n  operationId: get_case_api_datasets__ref__cases__case_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/datasets/{ref}/cases/select\n  method: post\n  operationId: select_api_datasets__ref__cases_select_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/datasets/{ref}/tags\n  method: get\n  operationId: list_tags_api_datasets__ref__tags_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/datasets/{ref}/experiments\n  method: get\n  operationId: list_experiments_api_datasets__ref__experiments_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/datasets/{ref}/cases/{case_id}/history\n  method: get\n  operationId: case_revisions_api_datasets__ref__cases__case_id__history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/datasets/{ref}/cases/{case_id}/scores\n  method: get\n  operationId: case_scores_api_datasets__ref__cases__case_id__scores_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/datasets/{ref}/case-scores\n\
  \  method: get\n  operationId: dataset_case_scores_api_datasets__ref__case_scores_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/meta\n  method: get\n  operationId: meta_api_meta_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/experiments\n  method: post\n  operationId: create_experiment_api_experiments_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/experiments\n  method: get\n  operationId: list_experiments_api_experiments_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/experiments/compare\n  method: get\n  operationId: compare_api_experiments_compare_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/experiments/{exp_id}\n  method: get\n  operationId: get_experiment_api_experiments__exp_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/experiments/{exp_id}\n  method: patch\n  operationId: patch_experiment_api_experiments__exp_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/experiments/{exp_id}/cases\n\
  \  method: get\n  operationId: pinned_cases_api_experiments__exp_id__cases_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/experiments/{exp_id}/runs\n  method: get\n  operationId: list_runs_api_experiments__exp_id__runs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/experiments/{exp_id}/runs\n  method: post\n  operationId: record_run_api_experiments__exp_id__runs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/experiments/{exp_id}/pending\n  method: get\n  operationId: pending_runs_api_experiments__exp_id__pending_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/experiments/{exp_id}/harness-run-id\n  method: get\n  operationId: harness_run_id_used_api_experiments__exp_id__harness_run_id_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/experiments/{exp_id}/runs-to-score\n  method: get\n  operationId: runs_to_score_api_experiments__exp_id__runs_to_score_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/experiments/{exp_id}/lease\n  method: post\n  operationId: renew_lease_api_experiments__exp_id__lease_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/experiments/{exp_id}/scorecard\n  method: get\n  operationId: scorecard_api_experiments__exp_id__scorecard_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/experiments/{exp_id}/evaluate\n  method: post\n  operationId: evaluate_api_experiments__exp_id__evaluate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/experiments/{exp_id}/resume\n  method: post\n  operationId: resume_api_experiments__exp_id__resume_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/experiments/{exp_id}/runs/{run_id}/trajectory\n  method: get\n  operationId: stored_trajectory_api_experiments__exp_id__runs__run_id__trajectory_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/experiments/{exp_id}/blob\n  method: get\n  operationId: list_blob_api_experiments__exp_id__blob_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/experiments/{exp_id}/blob/{key}\n  method: put\n  operationId: put_blob_api_experiments__exp_id__blob__key__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/experiments/{exp_id}/blob/{key}\n  method: head\n  operationId: head_blob_api_experiments__exp_id__blob__key__head\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/experiments/{exp_id}/blob/{key}\n  method: get\n  operationId: get_blob_api_experiments__exp_id__blob__key__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/experiment-runs/{run_id}/evaluations\n  method: post\n  operationId: publish_evaluations_api_experiment_runs__run_id__evaluations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/experiment-runs/{run_id}/server-evaluations/{name}\n  method: post\n  operationId: score_on_server_api_experiment_runs__run_id__server_evaluations__name__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agents\n  method: get\n  operationId: list_agents_api_agents_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents\n  method: post\n  operationId: create_agent_api_agents_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n \
  \     max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agents/{ref}\n  method: get\n  operationId: get_agent_api_agents__ref__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/{ref}\n  method: patch\n  operationId: edit_agent_api_agents__ref__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agents/{ref}/archive\n  method: post\n  operationId: archive_agent_api_agents__ref__archive_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n     \
  \ max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agents/{ref}/restore\n  method: post\n  operationId: restore_agent_api_agents__ref__restore_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/evaluators\n  method: get\n  operationId: list_evaluators_api_evaluators_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/evaluators\n  method: post\n  operationId: create_evaluator_api_evaluators_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/evaluators/{ref}\n  method: patch\n  operationId: edit_evaluator_api_evaluators__ref__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/evaluators/{ref}\n  method: get\n  operationId: get_evaluator_api_evaluators__ref__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/evaluators/{ref}/archive\n  method: post\n  operationId: archive_evaluator_api_evaluators__ref__archive_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/evaluators/{ref}/restore\n  method: post\n  operationId: restore_evaluator_api_evaluators__ref__restore_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/builtin-evaluators\n  method: get\n  operationId: list_builtin_evaluators_api_builtin_evaluators_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/extension-evaluators\n  method: get\n  operationId: list_extension_evaluators_api_extension_evaluators_get\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/trace-sources\n  method: get\n  operationId: list_trace_sources_api_trace_sources_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/trace-sources\n  method: post\n  operationId: create_trace_source_api_trace_sources_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/trace-sources/{name}\n  method: patch\n  operationId: edit_trace_source_api_trace_sources__name__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/trace-sources/{name}/archive\n  method: post\n  operationId: archive_trace_source_api_trace_sources__name__archive_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/llm-providers\n  method: get\n  operationId: list_llm_providers_api_llm_providers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/llm-providers\n  method: post\n  operationId: create_llm_provider_api_llm_providers_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/llm-providers/{name}\n  method: get\n  operationId: get_llm_provider_api_llm_providers__name__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/llm-providers/{name}\n  method: patch\n  operationId: edit_llm_provider_api_llm_providers__name__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/llm-providers/{name}/archive\n  method: post\n  operationId: archive_llm_provider_api_llm_providers__name__archive_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/llm-providers/{name}/restore\n  method: post\n  operationId: restore_llm_provider_api_llm_providers__name__restore_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/judge-default\n  method: get\n  operationId: get_judge_default_api_judge_default_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/judge-default\n  method: put\n  operationId: set_judge_default_api_judge_default_put\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agents/{agent}/runs\n  method: get\n  operationId: list_runs_api_agents__agent__runs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/{agent}/runs/{run_id}/trajectory\n  method: get\n  operationId: live_trajectory_api_agents__agent__runs__run_id__trajectory_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/{agent}/runs/{run_id}/evaluations\n  method: get\n  operationId: list_evaluations_api_agents__agent__runs__run_id__evaluations_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/{agent}/runs/{run_id}/files\n  method: get\n  operationId: list_files_api_agents__agent__runs__run_id__files_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/{agent}/runs/{run_id}/zip\n  method: get\n  operationId: zip_files_api_agents__agent__runs__run_id__zip_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/{agent}/runs/{run_id}/files/{path}\n  method: get\n  operationId: get_file_api_agents__agent__runs__run_id__files__path__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/{agent}/runs/pull\n  method: post\n  operationId: pull_runs_api_agents__agent__runs_pull_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agents/{agent}/check\n  method: post\n  operationId: run_check_api_agents__agent__check_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/lint\n  method: post\n  operationId: lint_endpoint_api_lint_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n  \
  \  audit: required\n- path: /api/sync\n  method: post\n  operationId: sync_api_sync_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/datasets/{slug}/review-requests\n  method: post\n  operationId: request_review_api_datasets__slug__review_requests_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/datasets/{slug}/cases/{case_id}/review\n  method: post\n  operationId: decide_api_datasets__slug__cases__case_id__review_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/datasets/{slug}/cases/{case_id}/events\n  method: get\n  operationId: events_api_datasets__slug__cases__case_id__events_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/datasets/{slug}/cases/{case_id}/comments\n  method: get\n  operationId: comments_api_datasets__slug__cases__case_id__comments_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/datasets/{slug}/cases/{case_id}/comments\n  method: post\n  operationId: add_comment_api_datasets__slug__cases__case_id__comments_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/datasets/{slug}/cases/{case_id}/comments/{comment_id}\n  method: patch\n  operationId: resolve_comment_api_datasets__slug__cases__case_id__comments__comment_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/review/comments/{comment_id}\n  method: patch\n  operationId: resolve_comment_by_id_api_review_comments__comment_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/review/queue\n  method: get\n  operationId: queue_api_review_queue_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/fixtures\n  method: get\n  operationId: list_fixtures_api_fixtures_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/fixtures/sha256/{sha256}\n  method: head\n  operationId: head_api_fixtures_sha256__sha256__head\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/fixtures/sha256/{sha256}\n  method: get\n  operationId: download_api_fixtures_sha256__sha256__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /api/fixtures/sha256/{sha256}\n  method: put\n  operationId: upload_api_fixtures_sha256__sha256__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/users\n  method: get\n  operationId: list_users_api_users_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/users\n  method: post\n  operationId: create_user_api_users_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/users/{username}/identity\n  method: post\n  operationId: bind_identity_api_users__username__identity_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/users/{username}/archive\n  method: post\n  operationId: archive_user_api_users__username__archive_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/users/{username}/restore\n  method: post\n  operationId: restore_user_api_users__username__restore_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/users/{username}/password\n  method: post\n  operationId: set_password_api_users__username__password_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/users/{username}/promote\n  method: post\n  operationId: promote_user_api_users__username__promote_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/users/{username}/demote\n\
  \  method: post\n  operationId: demote_user_api_users__username__demote_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workspaces\n  method: get\n  operationId: list_workspaces_api_workspaces_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/workspaces\n  method: post\n  operationId: create_workspace_api_workspaces_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/workspaces/{ws}\n  method:\
  \ get\n  operationId: get_workspace_api_workspaces__ws__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/workspaces/{ws}\n  method: patch\n  operationId: update_workspace_api_workspaces__ws__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (43 KB total) ---\n# Full source: https://artifacts.apis.io/inferedge/agentic-access/inferedge-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/inferedge/agentic-access/inferedge-agentic-access.yml
summary_line: 142 operations · 70 acting · 2 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- Fintech
- Investment
- Automation
---
