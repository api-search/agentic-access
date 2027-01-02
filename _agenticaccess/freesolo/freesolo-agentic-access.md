---
acting_count: 55
action_class_counts:
  acting: 55
  connected: 15
api_specs:
- filename: freesolo-auth-api-openapi.yml
  format: yaml
  label: Freesolo Auth API
  slug: freesolo-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freesolo/openapi/freesolo-auth-api-openapi.yml
- filename: freesolo-billing-api-openapi.yml
  format: yaml
  label: Freesolo Billing API
  slug: freesolo-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freesolo/openapi/freesolo-billing-api-openapi.yml
- filename: freesolo-evals-api-openapi.yml
  format: yaml
  label: Freesolo Evals API
  slug: freesolo-evals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freesolo/openapi/freesolo-evals-api-openapi.yml
- filename: freesolo-flash-api-openapi.yml
  format: yaml
  label: Freesolo Flash API
  slug: freesolo-flash-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freesolo/openapi/freesolo-flash-api-openapi.yml
- filename: freesolo-projects-api-openapi.yml
  format: yaml
  label: Freesolo Projects API
  slug: freesolo-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freesolo/openapi/freesolo-projects-api-openapi.yml
- filename: freesolo-recording-proxy-api-openapi.yml
  format: yaml
  label: Freesolo Recording Proxy API
  slug: freesolo-recording-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freesolo/openapi/freesolo-recording-proxy-api-openapi.yml
- filename: freesolo-runs-api-openapi.yml
  format: yaml
  label: Freesolo Runs API
  slug: freesolo-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freesolo/openapi/freesolo-runs-api-openapi.yml
- filename: freesolo-runs-internal-api-openapi.yml
  format: yaml
  label: Freesolo Runs Internal API
  slug: freesolo-runs-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freesolo/openapi/freesolo-runs-internal-api-openapi.yml
- filename: freesolo-serving-api-openapi.yml
  format: yaml
  label: Freesolo Serving API
  slug: freesolo-serving-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freesolo/openapi/freesolo-serving-api-openapi.yml
- filename: freesolo-system-api-openapi.yml
  format: yaml
  label: Freesolo System API
  slug: freesolo-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freesolo/openapi/freesolo-system-api-openapi.yml
- filename: freesolo-trace-scores-api-openapi.yml
  format: yaml
  label: Freesolo Trace Scores API
  slug: freesolo-trace-scores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freesolo/openapi/freesolo-trace-scores-api-openapi.yml
- filename: freesolo-traces-api-openapi.yml
  format: yaml
  label: Freesolo Traces API
  slug: freesolo-traces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freesolo/openapi/freesolo-traces-api-openapi.yml
- filename: freesolo-training-api-openapi.yml
  format: yaml
  label: Freesolo Training API
  slug: freesolo-training-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freesolo/openapi/freesolo-training-api-openapi.yml
- filename: freesolo-training-internal-api-openapi.yml
  format: yaml
  label: Freesolo Training Internal API
  slug: freesolo-training-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freesolo/openapi/freesolo-training-internal-api-openapi.yml
consequence_counts:
  physical: 5
  read: 15
  safety-critical: 2
  write: 48
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Freesolo Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/training/internal/jobs/user-stopped
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/training/jobs/{job_id}/stop
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/billing/payment-method
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /api/billing/payment-method
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/flash/environments/hub/provision/internal
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/training/jobs/{job_id}/deploy
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/training/jobs/{job_id}/messages
operation_count: 70
overview: 'Freesolo exposes 70 API operations that an AI agent could call, of which 55 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read, 48 write, 5 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Freesolo
provider_slug: freesolo
slug: freesolo-agentic-access
source_filename: freesolo-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/freesolo-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 70\n  by_action_class:\n    connected: 15\n    acting: 55\n  by_consequence:\n    read: 15\n    write: 48\n    physical: 5\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /api/auth/verify\n  method: get\n  operationId: verify_auth_api_auth_verify_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/billing\n  method: get\n  operationId: get_billing_api_billing_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /api/billing/credits\n  method: get\n  operationId: get_credits_api_billing_credits_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/billing/setup-intent\n  method: post\n  operationId: post_setup_intent_api_billing_setup_intent_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/payment-method\n  method: post\n  operationId: post_payment_method_api_billing_payment_method_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/payment-method\n  method: delete\n  operationId: delete_payment_method_api_billing_payment_method_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/customer\n  method: delete\n  operationId: delete_billing_customer_api_billing_customer_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/topup\n  method:\
  \ post\n  operationId: post_topup_api_billing_topup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/auto-topup\n  method: put\n  operationId: put_auto_topup_api_billing_auto_topup_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/yc\n  method: post\n  operationId: post_yc_credit_api_billing_yc_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/promo-code\n  method: post\n  operationId: post_promo_code_api_billing_promo_code_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/webhook\n  method: post\n  operationId: post_webhook_api_billing_webhook_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/serving-usage/durable\n  method: post\n  operationId: post_durable_serving_usage_api_billing_serving_usage_durable_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/training-usage/precheck\n  method: post\n  operationId: post_training_usage_precheck_api_billing_training_usage_precheck_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/training-usage/internal\n  method: post\n  operationId: post_internal_training_usage_api_billing_training_usage_internal_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/evals/runs\n  method: post\n  operationId: upload_eval_run_api_evals_runs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/flash/projects/validate/internal\n  method: post\n  operationId: post_flash_project_validate_api_flash_projects_validate_internal_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/flash/environments/hub/provision/internal\n  method: post\n  operationId: post_environment_hub_provision_api_flash_environments_hub_provision_internal_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/flash/environments/internal\n  method: post\n  operationId: post_flash_environment_publish_api_flash_environments_internal_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/flash/environments/internal\n  method: delete\n  operationId: delete_flash_environment_mirror_api_flash_environments_internal_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/flash/environments/validate/internal\n  method: post\n  operationId: post_flash_environment_validate_api_flash_environments_validate_internal_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/flash/environments/use/internal\n  method: post\n  operationId: post_flash_environment_use_api_flash_environments_use_internal_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/flash/runs/internal\n  method: post\n  operationId: post_flash_training_run_api_flash_runs_internal_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/flash/runs/checkpoints/internal\n  method: post\n  operationId: post_flash_training_checkpoint_api_flash_runs_checkpoints_internal_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/flash/events/internal\n  method: post\n  operationId: post_flash_product_event_api_flash_events_internal_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects\n  method: get\n  operationId: get_projects_api_projects_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/projects\n  method: post\n  operationId: post_project_api_projects_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/projects/{project_id}\n  method: get\n  operationId: get_project_by_id_api_projects__project_id__get\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/runs\n  method: post\n  operationId: create_run_api_runs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/runs/{run_id}\n  method: patch\n  operationId: update_run_route_api_runs__run_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/runs/{run_id}/wandb\n  method: post\n  operationId: link_wandb_api_runs__run_id__wandb_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/runs/internal/checkpoints\n  method: post\n  operationId: record_checkpoints_api_runs_internal_checkpoints_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/runs/internal/checkpoints\n  method: get\n  operationId: get_checkpoints_api_runs_internal_checkpoints_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/serving/authorize\n  method: post\n  operationId: post_serving_authorize_api_serving_authorize_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/serving/teardown\n  method: post\n  operationId: post_serving_teardown_api_serving_teardown_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/traces/projects\n  method: get\n  operationId: list_projects_api_traces_projects_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/traces/export\n  method: get\n  operationId: export_traces_api_traces_export_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/training/researcher-models\n  method: get\n  operationId: list_researcher_models_api_training_researcher_models_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/training/jobs\n  method: post\n  operationId: enqueue_job_api_training_jobs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/training/jobs\n  method: get\n  operationId: list_jobs_api_training_jobs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/training/jobs/{job_id}/stop\n  method: post\n  operationId: stop_job_api_training_jobs__job_id__stop_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/training/jobs/{job_id}/resume\n  method: post\n  operationId: resume_job_api_training_jobs__job_id__resume_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/training/jobs/{job_id}/messages\n  method: post\n  operationId: send_job_message_api_training_jobs__job_id__messages_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/training/jobs/{job_id}/messages\n  method: get\n  operationId: list_job_messages_api_training_jobs__job_id__messages_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/training/jobs/{job_id}/asked\n  method: post\n  operationId: save_answered_question_api_training_jobs__job_id__asked_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/training/secrets\n  method: post\n  operationId: upsert_secrets_api_training_secrets_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/training/datasets/upload-url\n  method: post\n  operationId: mint_upload_url_api_training_datasets_upload_url_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/training/jobs/{job_id}\n  method: get\n  operationId: get_job_api_training_jobs__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/training/jobs/{job_id}/deploy\n  method: post\n  operationId: deploy_job_checkpoint_api_training_jobs__job_id__deploy_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/training/jobs/{job_id}/deploy\n  method: get\n  operationId: get_job_deployment_api_training_jobs__job_id__deploy_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/training/jobs/{job_id}/page\n  method: get\n  operationId: get_job_page_api_training_jobs__job_id__page_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/training/internal/jobs/claim\n  method: post\n  operationId: claim_jobs_api_training_internal_jobs_claim_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/training/internal/jobs/messages/ack\n  method: post\n  operationId: ack_job_messages_api_training_internal_jobs_messages_ack_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/training/internal/jobs/messages/reply\n  method: post\n  operationId: post_agent_reply_api_training_internal_jobs_messages_reply_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/training/internal/jobs/agent-state\n  method: post\n  operationId: save_agent_state_api_training_internal_jobs_agent_state_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/training/internal/jobs/dataset-download\n  method: post\n  operationId: create_dataset_download_url_api_training_internal_jobs_dataset_download_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/training/internal/jobs/traces-export\n  method: post\n  operationId: export_job_traces_api_training_internal_jobs_traces_export_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/training/internal/jobs/succeeded\n  method: post\n  operationId: mark_succeeded_api_training_internal_jobs_succeeded_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/training/internal/jobs/blocked\n\
  \  method: post\n  operationId: mark_blocked_api_training_internal_jobs_blocked_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/training/internal/jobs/user-stopped\n  method: post\n  operationId: mark_user_stopped_api_training_internal_jobs_user_stopped_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/training/internal/jobs/failed\n  method: post\n  operationId: mark_failed_api_training_internal_jobs_failed_post\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/training/internal/jobs/statuses\n  method: post\n  operationId: job_statuses_api_training_internal_jobs_statuses_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/training/internal/jobs/sync\n  method: post\n  operationId: sync_jobs_api_training_internal_jobs_sync_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n     \
  \ - high-value\n    audit: required\n- path: /api/training/internal/jobs/live-status\n  method: post\n  operationId: update_live_status_api_training_internal_jobs_live_status_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/training/internal/jobs/requeue-stale\n  method: post\n  operationId: requeue_stale_jobs_api_training_internal_jobs_requeue_stale_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/training/internal/jobs/requeue-interrupted\n  method: post\n  operationId: requeue_interrupted_jobs_api_training_internal_jobs_requeue_interrupted_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/training/internal/codex-logs\n  method: post\n  operationId: create_log_api_training_internal_codex_logs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chat/completions\n  method: post\n  operationId: chat_completions_v1_chat_completions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/traces/{trace_id}/scores\n  method: post\n  operationId: post_trace_scores_v1_traces__trace_id__scores_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /healthz\n  method: get\n  operationId: healthcheck_healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/freesolo/agentic-access/freesolo-agentic-access.yml
summary_line: 70 operations · 55 acting · 2 human-in-the-loop
tags:
- Company
- Machine Learning
- Platform
- Training
- Artificial Intelligence
---
