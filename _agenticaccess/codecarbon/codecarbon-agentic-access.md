---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 24
api_specs:
- filename: codecarbon-auth-api-openapi.yml
  format: yaml
  label: CodeCarbon Auth API
  slug: codecarbon-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codecarbon/openapi/codecarbon-auth-api-openapi.yml
- filename: codecarbon-codecarbon-api-api-openapi.yml
  format: yaml
  label: CodeCarbon CodeCarbon API
  slug: codecarbon-codecarbon-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codecarbon/openapi/codecarbon-codecarbon-api-api-openapi.yml
- filename: codecarbon-emissions-api-openapi.yml
  format: yaml
  label: CodeCarbon Emissions API
  slug: codecarbon-emissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codecarbon/openapi/codecarbon-emissions-api-openapi.yml
- filename: codecarbon-experiments-api-openapi.yml
  format: yaml
  label: CodeCarbon Experiments API
  slug: codecarbon-experiments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codecarbon/openapi/codecarbon-experiments-api-openapi.yml
- filename: codecarbon-fastapi-api-openapi.yml
  format: yaml
  label: CodeCarbon Fast API
  slug: codecarbon-fastapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codecarbon/openapi/codecarbon-fastapi-api-openapi.yml
- filename: codecarbon-organizations-api-openapi.yml
  format: yaml
  label: CodeCarbon Organizations API
  slug: codecarbon-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codecarbon/openapi/codecarbon-organizations-api-openapi.yml
- filename: codecarbon-project-tokens-api-openapi.yml
  format: yaml
  label: CodeCarbon Project tokens API
  slug: codecarbon-project-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codecarbon/openapi/codecarbon-project-tokens-api-openapi.yml
- filename: codecarbon-projects-api-openapi.yml
  format: yaml
  label: CodeCarbon Projects API
  slug: codecarbon-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codecarbon/openapi/codecarbon-projects-api-openapi.yml
- filename: codecarbon-runs-api-openapi.yml
  format: yaml
  label: CodeCarbon Runs API
  slug: codecarbon-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codecarbon/openapi/codecarbon-runs-api-openapi.yml
- filename: codecarbon-telemetry-api-openapi.yml
  format: yaml
  label: CodeCarbon Telemetry API
  slug: codecarbon-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codecarbon/openapi/codecarbon-telemetry-api-openapi.yml
consequence_counts:
  read: 24
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CodeCarbon Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 37
overview: 'CodeCarbon exposes 37 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read and 13 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CodeCarbon
provider_slug: codecarbon
slug: codecarbon-agentic-access
source_filename: codecarbon-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/codecarbon-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 37\n  by_action_class:\n    connected: 24\n    acting: 13\n  by_consequence:\n    read: 24\n    write: 13\n  human_in_the_loop_required: 0\noperations:\n- path: /auth/check\n  method: get\n  operationId: auth_check_auth_check_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/login\n  method: get\n  operationId: login_auth_login_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/logout\n \
  \ method: get\n  operationId: logout_auth_logout_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/account\n  method: get\n  operationId: account_auth_account_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations\n  method: get\n  operationId: list_organizations_organizations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations\n  method: post\n  operationId: add_organization_organizations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /organizations/{organization_id}\n  method: patch\n  operationId: update_organization_organizations__organization_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organization_id}\n  method: get\n  operationId: read_organization_organizations__organization_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organization_id}/sums\n  method: get\n  operationId: read_organization_detailed_sums_organizations__organization_id__sums_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /organizations/{organization_id}/users\n  method: get\n  operationId: list_organization_users_organizations__organization_id__users_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{organization_id}/add-user\n  method: post\n  operationId: organization_add_user_organizations__organization_id__add_user_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{organization_id}/users/{user_id}\n  method: delete\n  operationId: organization_remove_user_organizations__organization_id__users__user_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects\n  method: post\n  operationId: add_project_projects_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects\n  method: get\n  operationId: list_projects_projects_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}\n  method: delete\n  operationId: delete_project_projects__project_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n  \
  \  escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}\n  method: patch\n  operationId: patch_project_projects__project_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}\n  method: get\n  operationId: read_project_projects__project_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/sums\n  method: get\n  operationId: read_project_detailed_sums_projects__project_id__sums_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /organizations/{organization_id}/projects\n  method: get\n  operationId: list_projects_nested_organizations__organization_id__projects_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/api-tokens\n  method: post\n  operationId: add_project_token_projects__project_id__api_tokens_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{project_id}/api-tokens\n  method: get\n  operationId: get_all_project_tokens_projects__project_id__api_tokens_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /projects/{project_id}/api-tokens/{token_id}\n  method: delete\n  operationId: delete_project_token_projects__project_id__api_tokens__token_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /experiments\n  method: post\n  operationId: add_experiment_experiments_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /experiments/{experiment_id}\n  method: get\n  operationId: read_experiment_experiments__experiment_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/experiments\n  method: get\n  operationId: read_project_experiments_projects__project_id__experiments_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{project_id}/experiments/sums\n  method: get\n  operationId: read_project_detailed_sums_by_experiment_projects__project_id__experiments_sums_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /runs\n  method: post\n  operationId: add_run_runs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n   \
  \ audit: required\n- path: /runs\n  method: get\n  operationId: list_runs_runs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /runs/{run_id}\n  method: get\n  operationId: read_run_runs__run_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /experiments/{experiment_id}/runs\n  method: get\n  operationId: read_runs_from_experiment_experiments__experiment_id__runs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /experiments/{experiment_id}/runs/sums\n  method: get\n  operationId: read_experiment_detailed_sums_by_run_experiments__experiment_id__runs_sums_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /lastrun/project/{project_id}\n  method: get\n  operationId: read_project_last_run_lastrun_project__project_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /emissions\n  method: post\n  operationId: add_emission_emissions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /emissions/{emission_id}\n  method: get\n  operationId: read_emission_emissions__emission_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /runs/{run_id}/emissions\n  method: get\n  operationId: get_emissions_from_run_runs__run_id__emissions_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /telemetry\n  method: post\n  operationId: add_telemetry_telemetry_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /\n  method: get\n  operationId: default__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/codecarbon/agentic-access/codecarbon-agentic-access.yml
summary_line: 37 operations · 13 acting
tags:
- Company
- Carbon Emissions
- Sustainability
- Machine Learning
- Open Source
- Python
- Green Software
---
