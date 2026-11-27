---
acting_count: 170
action_class_counts:
  acting: 170
  connected: 133
api_specs:
- filename: taivo-eu-account-api-openapi.yml
  format: yaml
  label: taivo Account API
  slug: taivo-eu-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taivo-eu/openapi/taivo-eu-account-api-openapi.yml
- filename: taivo-eu-accounts-api-openapi.yml
  format: yaml
  label: taivo Accounts API
  slug: taivo-eu-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taivo-eu/openapi/taivo-eu-accounts-api-openapi.yml
- filename: taivo-eu-alerts-api-openapi.yml
  format: yaml
  label: taivo Alerts API
  slug: taivo-eu-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taivo-eu/openapi/taivo-eu-alerts-api-openapi.yml
- filename: taivo-eu-config-api-openapi.yml
  format: yaml
  label: taivo Config API
  slug: taivo-eu-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taivo-eu/openapi/taivo-eu-config-api-openapi.yml
- filename: taivo-eu-health-api-openapi.yml
  format: yaml
  label: taivo Health API
  slug: taivo-eu-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taivo-eu/openapi/taivo-eu-health-api-openapi.yml
- filename: taivo-eu-healthz-api-openapi.yml
  format: yaml
  label: taivo Healthz API
  slug: taivo-eu-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taivo-eu/openapi/taivo-eu-healthz-api-openapi.yml
- filename: taivo-eu-hosting-api-openapi.yml
  format: yaml
  label: taivo Hosting API
  slug: taivo-eu-hosting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taivo-eu/openapi/taivo-eu-hosting-api-openapi.yml
- filename: taivo-eu-internal-api-openapi.yml
  format: yaml
  label: taivo Internal API
  slug: taivo-eu-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taivo-eu/openapi/taivo-eu-internal-api-openapi.yml
- filename: taivo-eu-jobs-api-openapi.yml
  format: yaml
  label: taivo Jobs API
  slug: taivo-eu-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taivo-eu/openapi/taivo-eu-jobs-api-openapi.yml
- filename: taivo-eu-legacy-api-openapi.yml
  format: yaml
  label: taivo Legacy API
  slug: taivo-eu-legacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taivo-eu/openapi/taivo-eu-legacy-api-openapi.yml
- filename: taivo-eu-me-api-openapi.yml
  format: yaml
  label: taivo Me API
  slug: taivo-eu-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taivo-eu/openapi/taivo-eu-me-api-openapi.yml
- filename: taivo-eu-options-api-openapi.yml
  format: yaml
  label: taivo Options API
  slug: taivo-eu-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taivo-eu/openapi/taivo-eu-options-api-openapi.yml
- filename: taivo-eu-projects-api-openapi.yml
  format: yaml
  label: taivo Projects API
  slug: taivo-eu-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taivo-eu/openapi/taivo-eu-projects-api-openapi.yml
- filename: taivo-eu-requests-api-openapi.yml
  format: yaml
  label: taivo Requests API
  slug: taivo-eu-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taivo-eu/openapi/taivo-eu-requests-api-openapi.yml
- filename: taivo-eu-servers-api-openapi.yml
  format: yaml
  label: taivo Servers API
  slug: taivo-eu-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taivo-eu/openapi/taivo-eu-servers-api-openapi.yml
- filename: taivo-eu-sso-api-openapi.yml
  format: yaml
  label: taivo SSO API
  slug: taivo-eu-sso-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taivo-eu/openapi/taivo-eu-sso-api-openapi.yml
- filename: taivo-eu-studio-auth-api-openapi.yml
  format: yaml
  label: taivo Studio Auth API
  slug: taivo-eu-studio-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taivo-eu/openapi/taivo-eu-studio-auth-api-openapi.yml
- filename: taivo-eu-supabase-provisioner-api-openapi.yml
  format: yaml
  label: taivo Supabase Provisioner API
  slug: taivo-eu-supabase-provisioner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taivo-eu/openapi/taivo-eu-supabase-provisioner-api-openapi.yml
- filename: taivo-eu-tokens-api-openapi.yml
  format: yaml
  label: taivo Tokens API
  slug: taivo-eu-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taivo-eu/openapi/taivo-eu-tokens-api-openapi.yml
- filename: taivo-eu-ui-api-openapi.yml
  format: yaml
  label: taivo UI API
  slug: taivo-eu-ui-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taivo-eu/openapi/taivo-eu-ui-api-openapi.yml
- filename: taivo-eu-welcome-api-openapi.yml
  format: yaml
  label: taivo Welcome API
  slug: taivo-eu-welcome-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taivo-eu/openapi/taivo-eu-welcome-api-openapi.yml
consequence_counts:
  physical: 4
  read: 133
  safety-critical: 5
  write: 161
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 5
kind: agentic-access
layout: agentic-access
method: generated
name: taivo Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/hosting/account/2fa/disable
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/hosting/admin/split-control
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/hosting/auth/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/hosting/sites/{slug}/sftp
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/tokens/{token_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/hosting/admin/billing/invoices/{invoice_id}/refund
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/hosting/admin/registrar/transfer
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /api/hosting/sites/{slug}/functions
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/projects/{project}/deploy
operation_count: 303
overview: 'taivo exposes 303 API operations that an AI agent could call, of which 170 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 133 read, 161 write, 4 physical, and 5 safety-critical.


  5 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: taivo
provider_slug: taivo-eu
slug: taivo-eu-agentic-access
source_filename: taivo-eu-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/taivo-eu-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 303\n  by_action_class:\n    connected: 133\n    acting: 170\n  by_consequence:\n    read: 133\n    write: 161\n    physical: 4\n    safety-critical: 5\n  human_in_the_loop_required: 5\noperations:\n- path: /api/config\n  method: get\n  operationId: config_api_config_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/me\n  method: get\n  operationId: me_api_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/options\n  method: get\n  operationId: options_api_options_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/servers\n  method: get\n  operationId: list_servers_api_servers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/servers\n  method: post\n  operationId: create_server_api_servers_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/servers/{name}/destroy\n  method: post\n  operationId: destroy_server_api_servers__name__destroy_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/servers/{name}/status\n  method: patch\n  operationId: set_status_api_servers__name__status_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/servers/{name}/protection\n  method: patch\n  operationId: set_protection_api_servers__name__protection_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/jobs/{job_id}\n  method: get\n  operationId: job_status_api_jobs__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/servers/{name}/credentials\n  method: get\n  operationId: credentials_api_servers__name__credentials_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health\n  method: get\n  operationId: health_api_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/servers/{name}/functions\n  method: get\n  operationId: list_functions_api_servers__name__functions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/servers/{name}/functions/{fn}\n\
  \  method: get\n  operationId: get_function_api_servers__name__functions__fn__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/servers/{name}/functions/{fn}\n  method: put\n  operationId: put_function_api_servers__name__functions__fn__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/servers/{name}/functions/{fn}\n  method: delete\n  operationId: delete_function_api_servers__name__functions__fn__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/servers/{name}/functions/logs\n  method: get\n  operationId: function_logs_api_servers__name__functions_logs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/servers/{name}/email\n  method: get\n  operationId: get_email_api_servers__name__email_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/servers/{name}/email\n  method: put\n  operationId: put_email_api_servers__name__email_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/servers/{name}/auth-providers\n  method:\
  \ get\n  operationId: get_providers_api_servers__name__auth_providers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/servers/{name}/auth-providers\n  method: put\n  operationId: put_providers_api_servers__name__auth_providers_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/servers/{name}/resize\n  method: post\n  operationId: resize_server_api_servers__name__resize_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/projects\n  method: get\n  operationId: list_projects_api_projects_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects\n  method: post\n  operationId: create_project_api_projects_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{project}/environments\n  method: post\n  operationId: add_environment_api_projects__project__environments_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/projects/{project}/environments/{env}\n  method: delete\n  operationId: delete_environment_api_projects__project__environments__env__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{project}/delete-plan\n  method: get\n  operationId: get_delete_plan_api_projects__project__delete_plan_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{project}\n  method: delete\n  operationId: delete_project_api_projects__project__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/internal/push\n  method: post\n  operationId: internal_push_api_internal_push_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{project}/promote\n  method: post\n  operationId: promote_api_projects__project__promote_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{project}/deploy\n  method: post\n  operationId: deploy_commit_api_projects__project__deploy_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{project}/environments/{env}/vars\n  method: get\n  operationId: get_vars_api_projects__project__environments__env__vars_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{project}/environments/{env}/vars\n  method: put\n  operationId: put_vars_api_projects__project__environments__env__vars_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{project}/environments/{env}/tasks\n  method: get\n  operationId: get_tasks_api_projects__project__environments__env__tasks_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{project}/environments/{env}/tasks\n  method: put\n  operationId: put_tasks_api_projects__project__environments__env__tasks_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{project}/environments/{env}/tasks/{task}/run\n  method: post\n  operationId: run_task_api_projects__project__environments__env__tasks__task__run_post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{project}/environments/{env}/tasks/{task}/log\n  method: get\n  operationId: task_log_api_projects__project__environments__env__tasks__task__log_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{project}/environments/{env}/migrations/{version}/mark-applied\n  method: post\n  operationId: mark_migration_applied_api_projects__project__environments__env__migrations__version__mark_applied_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/projects/{project}/environments/{env}/restart\n  method: post\n  operationId: restart_service_api_projects__project__environments__env__restart_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{project}/environments/{env}/logs\n  method: get\n  operationId: service_logs_api_projects__project__environments__env__logs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{project}/sync\n  method: post\n  operationId: sync_data_api_projects__project__sync_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{project}/deploys\n  method: get\n  operationId: list_deploys_api_projects__project__deploys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tokens\n  method: get\n  operationId: list_tokens_api_tokens_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tokens\n  method: post\n  operationId: create_token_api_tokens_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/tokens/{token_id}\n  method: delete\n  operationId: revoke_token_api_tokens__token_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/requests\n  method: post\n  operationId: create_request_api_requests_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/requests\n  method: get\n  operationId: list_requests_api_requests_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/requests/{rid}/approve\n  method: post\n  operationId: approve_request_api_requests__rid__approve_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/requests/{rid}/decline\n  method: post\n  operationId: decline_request_api_requests__rid__decline_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/requests/{rid}\n  method: get\n  operationId: get_request_api_requests__rid__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account/password\n  method: post\n  operationId: change_password_api_account_password_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts\n  method: get\n  operationId: list_accounts_api_accounts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts\n  method: post\n  operationId: create_account_api_accounts_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/accounts/{email}/invite\n  method: post\n  operationId: resend_invite_api_accounts__email__invite_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /welcome\n  method: get\n  operationId: welcome_welcome_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /welcome\n  method: post\n  operationId: welcome_submit_welcome_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/accounts/{email}\n  method: patch\n  operationId: patch_account_api_accounts__email__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts/{email}\n  method: delete\n  operationId: delete_account_api_accounts__email__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /__studio-auth\n  method: get\n  operationId: studio_auth___studio_auth_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /sso/verify\n  method: get\n  operationId: sso_check_sso_verify_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sso/login\n  method: get\n  operationId: sso_login_form_sso_login_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sso/login\n  method: post\n  operationId: sso_login_submit_sso_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sso/logout\n  method: get\n  operationId: sso_logout_sso_logout_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /api/servers/{name}/migrate\n  method: get\n  operationId: migrate_status_api_servers__name__migrate_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/servers/{name}/migrate/prepare\n  method: post\n  operationId: migrate_prepare_api_servers__name__migrate_prepare_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/servers/{name}/migrate/cutover\n  method: post\n  operationId: migrate_cutover_api_servers__name__migrate_cutover_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/servers/{name}/migrate/rollback\n  method: post\n  operationId: migrate_rollback_api_servers__name__migrate_rollback_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/servers/{name}/migrate/cleanup\n  method: post\n  operationId: migrate_cleanup_api_servers__name__migrate_cleanup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/alerts/recipients\n  method: get\n  operationId:\
  \ list_recipients_api_alerts_recipients_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/alerts/recipients\n  method: post\n  operationId: add_recipient_api_alerts_recipients_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/alerts/recipients/{email}\n  method: delete\n  operationId: remove_recipient_api_alerts_recipients__email__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/alerts/test\n\
  \  method: post\n  operationId: test_alert_api_alerts_test_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /\n  method: get\n  operationId: index__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /healthz\n  method: get\n  operationId: healthz_healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ui/running\n  method: get\n  operationId: running_api_ui_running_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ui/session\n\
  \  method: get\n  operationId: session_api_ui_session_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ui/projects\n  method: get\n  operationId: projects_api_ui_projects_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ui/projects/{project}\n  method: get\n  operationId: project_api_ui_projects__project__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ui/projects/{project}/environments/{env}\n  method: get\n  operationId: environment_api_ui_projects__project__environments__env__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ui/projects/{project}/promote-plan\n\
  \  method: get\n  operationId: promote_plan_api_ui_projects__project__promote_plan_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ui/activity\n  method: get\n  operationId: activity_api_ui_activity_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ui/projects/{project}/environments/{env}/last-failure\n  method: get\n  operationId: last_failure_api_ui_projects__project__environments__env__last_failure_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ui/requests\n  method: get\n  operationId: requests__api_ui_requests_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/ui/access\n  method: get\n  operationId: access_api_ui_access_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ui/oncall\n  method: get\n  operationId: oncall_api_ui_oncall_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ui/catalogue\n  method: get\n  operationId: catalogue__api_ui_catalogue_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ui/ssh-key\n  method: post\n  operationId: set_ssh_key_api_ui_ssh_key_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n   \
  \   triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ui/ssh-key\n  method: delete\n  operationId: remove_ssh_key_api_ui_ssh_key_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ui/alert-recipients\n  method: put\n  operationId: set_recipients_api_ui_alert_recipients_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ui/updates\n  method: get\n  operationId: updates_api_ui_updates_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{project}/environments/{env}/supabase/update\n  method: post\n  operationId: update_env_api_projects__project__environments__env__supabase_update_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{project}/environments/{env}/supabase/rollback\n  method: post\n  operationId: rollback_env_api_projects__project__environments__env__supabase_rollback_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{project}/environments/{env}/restore-points\n\
  \  method: get\n  operationId: restore_points_api_projects__project__environments__env__restore_points_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects/{project}/environments/{env}/restore\n  method: post\n  operationId: restore_api_projects__project__environments__env__restore_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/hosting/me\n  method: get\n  operationId: me_api_hosting_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/hosting/sites\n  method: get\n  operationId: list_sites_api_hosting_sites_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/hosting/sites\n  method: post\n  operationId: create_site_api_hosting_sites_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/hosting/sites/{slug}\n  method: get\n  operationId: get_site_api_hosting_sites__slug__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/hosting/sites/{slug}\n  method: delete\n  operationId: delete_site_api_hosting_sites__slug__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n   \
  \ token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/hosting/sites/{slug}\n  method: patch\n  operationId: set_site_title_api_hosting_sites__slug__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/hosting/sites/{slug}/files\n  method: put\n  operationId: put_files_api_hosting_sites__slug__files_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/hosting/sites/{slug}/files\n  method: get\n\
  \  operationId: list_files_api_hosting_sites__slug__files_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/hosting/sites/{slug}/files/fetch\n  method: post\n  operationId: fetch_file_api_hosting_sites__slug__files_fetch_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/hosting/sites/{slug}/rename\n  method: post\n  operationId: rename_site_api_hosting_sites__slug__rename_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (98 KB total) ---\n# Full source: https://artifacts.apis.io/taivo-eu/agentic-access/taivo-eu-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/taivo-eu/agentic-access/taivo-eu-agentic-access.yml
summary_line: 303 operations · 170 acting · 5 human-in-the-loop
tags:
- Hosting
- Backups
- Supabase
- European hosting
---
