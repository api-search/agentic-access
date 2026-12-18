---
acting_count: 103
action_class_counts:
  acting: 103
  connected: 56
api_specs:
- filename: dreamscale-labs-checkpoints-api-openapi.yml
  format: yaml
  label: Dreamscale Labs Checkpoints API
  slug: dreamscale-labs-checkpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamscale-labs/openapi/dreamscale-labs-checkpoints-api-openapi.yml
- filename: dreamscale-labs-data-sharing-api-openapi.yml
  format: yaml
  label: Dreamscale Labs Data Sharing API
  slug: dreamscale-labs-data-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamscale-labs/openapi/dreamscale-labs-data-sharing-api-openapi.yml
- filename: dreamscale-labs-datasets-api-openapi.yml
  format: yaml
  label: Dreamscale Labs Datasets API
  slug: dreamscale-labs-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamscale-labs/openapi/dreamscale-labs-datasets-api-openapi.yml
- filename: dreamscale-labs-deployments-api-openapi.yml
  format: yaml
  label: Dreamscale Labs Deployments API
  slug: dreamscale-labs-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamscale-labs/openapi/dreamscale-labs-deployments-api-openapi.yml
- filename: dreamscale-labs-endpoints-api-openapi.yml
  format: yaml
  label: Dreamscale Labs Endpoints API
  slug: dreamscale-labs-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamscale-labs/openapi/dreamscale-labs-endpoints-api-openapi.yml
- filename: dreamscale-labs-health-api-openapi.yml
  format: yaml
  label: Dreamscale Labs Health API
  slug: dreamscale-labs-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamscale-labs/openapi/dreamscale-labs-health-api-openapi.yml
- filename: dreamscale-labs-healthz-api-openapi.yml
  format: yaml
  label: Dreamscale Labs Healthz API
  slug: dreamscale-labs-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamscale-labs/openapi/dreamscale-labs-healthz-api-openapi.yml
- filename: dreamscale-labs-integrations-api-openapi.yml
  format: yaml
  label: Dreamscale Labs Integrations API
  slug: dreamscale-labs-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamscale-labs/openapi/dreamscale-labs-integrations-api-openapi.yml
- filename: dreamscale-labs-internal-api-openapi.yml
  format: yaml
  label: Dreamscale Labs Internal API
  slug: dreamscale-labs-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamscale-labs/openapi/dreamscale-labs-internal-api-openapi.yml
- filename: dreamscale-labs-libero-inference-api-openapi.yml
  format: yaml
  label: Dreamscale Labs LIBERO inference API
  slug: dreamscale-labs-libero-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamscale-labs/openapi/dreamscale-labs-libero-inference-api-openapi.yml
- filename: dreamscale-labs-models-api-openapi.yml
  format: yaml
  label: Dreamscale Labs Models API
  slug: dreamscale-labs-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamscale-labs/openapi/dreamscale-labs-models-api-openapi.yml
- filename: dreamscale-labs-pools-api-openapi.yml
  format: yaml
  label: Dreamscale Labs Pools API
  slug: dreamscale-labs-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamscale-labs/openapi/dreamscale-labs-pools-api-openapi.yml
- filename: dreamscale-labs-regions-api-openapi.yml
  format: yaml
  label: Dreamscale Labs Regions API
  slug: dreamscale-labs-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamscale-labs/openapi/dreamscale-labs-regions-api-openapi.yml
- filename: dreamscale-labs-sessions-api-openapi.yml
  format: yaml
  label: Dreamscale Labs Sessions API
  slug: dreamscale-labs-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamscale-labs/openapi/dreamscale-labs-sessions-api-openapi.yml
- filename: dreamscale-labs-sim-runs-api-openapi.yml
  format: yaml
  label: Dreamscale Labs Sim Runs API
  slug: dreamscale-labs-sim-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamscale-labs/openapi/dreamscale-labs-sim-runs-api-openapi.yml
- filename: dreamscale-labs-sim-units-api-openapi.yml
  format: yaml
  label: Dreamscale Labs Sim Units API
  slug: dreamscale-labs-sim-units-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamscale-labs/openapi/dreamscale-labs-sim-units-api-openapi.yml
- filename: dreamscale-labs-status-api-openapi.yml
  format: yaml
  label: Dreamscale Labs Status API
  slug: dreamscale-labs-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamscale-labs/openapi/dreamscale-labs-status-api-openapi.yml
- filename: dreamscale-labs-trainings-api-openapi.yml
  format: yaml
  label: Dreamscale Labs Trainings API
  slug: dreamscale-labs-trainings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamscale-labs/openapi/dreamscale-labs-trainings-api-openapi.yml
- filename: dreamscale-labs-uploads-api-openapi.yml
  format: yaml
  label: Dreamscale Labs Uploads API
  slug: dreamscale-labs-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamscale-labs/openapi/dreamscale-labs-uploads-api-openapi.yml
consequence_counts:
  physical: 18
  read: 56
  safety-critical: 8
  write: 77
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 8
kind: agentic-access
layout: agentic-access
method: generated
name: Dreamscale Labs Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /internal/v1/admin/stop-hotload
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /internal/v1/data-sharing/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /internal/v1/deployments/{checkpoint_id}/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /internal/v1/trainings/{run_id}/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/data-sharing/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/deployments/{checkpoint_id}/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/inference/deployments/{deployment_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/trainings/{run_id}/stop
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /internal/v1/deployment-builds/{organization_id}/{checkpoint_id}/gpu
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /internal/v1/deployment-builds/{organization_id}/{checkpoint_id}/settled
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /internal/v1/deployments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /internal/v1/deployments/default
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /internal/v1/deployments/inspect
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /internal/v1/deployments/{checkpoint_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /internal/v1/deployments/{checkpoint_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /internal/v1/deployments/{checkpoint_id}/restart
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /internal/v1/trainings/{run_id}/deploy
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/deployments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v1/deployments/default
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/deployments/inspect
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/deployments/{checkpoint_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v1/deployments/{checkpoint_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/deployments/{checkpoint_id}/restart
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/inference/deployments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v1/inference/deployments/{deployment_id}
operation_count: 159
overview: 'Dreamscale Labs exposes 159 API operations that an AI agent could call, of which 103 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 56 read, 77 write, 18 physical, and 8 safety-critical.


  8 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Dreamscale Labs
provider_slug: dreamscale-labs
slug: dreamscale-labs-agentic-access
source_filename: dreamscale-labs-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: generated\nsource: openapi/dreamscale-labs-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 159\n  by_action_class:\n    acting: 103\n    connected: 56\n  by_consequence:\n    physical: 18\n    read: 56\n    safety-critical: 8\n    write: 77\n  human_in_the_loop_required: 8\noperations:\n- path: /v1/inference/deployments\n  method: post\n  operationId: create_v1_inference_deployments_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n  \
  \  audit: required\n- path: /v1/inference/deployments/{deployment_id}\n  method: get\n  operationId: get_v1_inference_deployments__deployment_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/inference/deployments/{deployment_id}\n  method: patch\n  operationId: scale_v1_inference_deployments__deployment_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/inference/deployments/{deployment_id}\n  method: delete\n  operationId: stop_v1_inference_deployments__deployment_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/health\n  method: get\n  operationId: health_v1_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /healthz\n  method: get\n  operationId: health_healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/v1/admin/checkpoints\n  method: get\n  operationId: checkpoints_internal_v1_admin_checkpoints_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/v1/admin/units-cutover\n  method: get\n  operationId: units_cutover_internal_v1_admin_units_cutover_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/v1/admin/pi05-batched-backfill\n  method: get\n  operationId: batched_backfill_internal_v1_admin_pi05_batched_backfill_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/v1/admin/pi05-batched-backfill\n  method: post\n  operationId: start_batched_backfill_internal_v1_admin_pi05_batched_backfill_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/v1/admin/archive-policy\n  method: post\n  operationId: set_policy_internal_v1_admin_archive_policy_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/v1/admin/restore-checkpoint\n  method: post\n  operationId: restore_internal_v1_admin_restore_checkpoint_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/v1/admin/hotload-checkpoint\n  method: post\n  operationId: hotload_internal_v1_admin_hotload_checkpoint_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /internal/v1/admin/stop-hotload\n  method: post\n  operationId: stop_internal_v1_admin_stop_hotload_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/checkpoints\n  method: post\n  operationId: create_checkpoint_v1_checkpoints_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/checkpoints\n  method: get\n  operationId: list_checkpoints_v1_checkpoints_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/endpoints\n  method: post\n  operationId: create_checkpoint_v1_endpoints_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/endpoints\n  method: get\n  operationId: list_checkpoints_v1_endpoints_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/deployments\n  method: post\n  operationId: create_checkpoint_v1_deployments_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/deployments\n  method: get\n  operationId: list_checkpoints_v1_deployments_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/checkpoints/{checkpoint_id}\n  method: get\n  operationId: get_checkpoint_v1_checkpoints__checkpoint_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/checkpoints/{checkpoint_id}\n  method: delete\n  operationId: delete_checkpoint_v1_checkpoints__checkpoint_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/endpoints/{checkpoint_id}\n  method: get\n  operationId: get_checkpoint_v1_endpoints__checkpoint_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/endpoints/{checkpoint_id}\n  method: delete\n  operationId: delete_checkpoint_v1_endpoints__checkpoint_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/deployments/{checkpoint_id}\n  method: get\n  operationId: get_checkpoint_v1_deployments__checkpoint_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/deployments/{checkpoint_id}\n\
  \  method: delete\n  operationId: delete_checkpoint_v1_deployments__checkpoint_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/deployments/{checkpoint_id}\n  method: patch\n  operationId: update_deployment_v1_deployments__checkpoint_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/checkpoints/default\n  method: put\n  operationId: set_default_checkpoint_v1_checkpoints_default_put\n \
  \ x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/endpoints/default\n  method: put\n  operationId: set_default_checkpoint_v1_endpoints_default_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/deployments/default\n  method: put\n  operationId: set_default_checkpoint_v1_deployments_default_put\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n   \
  \   human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/deployments/{checkpoint_id}/restart\n  method: post\n  operationId: restart_deployment_v1_deployments__checkpoint_id__restart_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/deployments/{checkpoint_id}/stop\n  method: post\n  operationId: stop_deployment_v1_deployments__checkpoint_id__stop_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop:\
  \ required\n    audit: required\n- path: /internal/v1/checkpoints\n  method: post\n  operationId: internal_create_checkpoint_internal_v1_checkpoints_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/v1/checkpoints\n  method: get\n  operationId: internal_list_checkpoints_internal_v1_checkpoints_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/v1/endpoints\n  method: post\n  operationId: internal_create_checkpoint_internal_v1_endpoints_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/v1/endpoints\n  method: get\n  operationId: internal_list_checkpoints_internal_v1_endpoints_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/v1/deployments\n  method: post\n  operationId: internal_create_checkpoint_internal_v1_deployments_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/v1/deployments\n  method: get\n  operationId: internal_list_checkpoints_internal_v1_deployments_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/v1/checkpoints/{checkpoint_id}\n  method: get\n  operationId: internal_get_checkpoint_internal_v1_checkpoints__checkpoint_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/v1/checkpoints/{checkpoint_id}\n  method: delete\n  operationId: internal_delete_checkpoint_internal_v1_checkpoints__checkpoint_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/v1/endpoints/{checkpoint_id}\n  method: get\n  operationId: internal_get_checkpoint_internal_v1_endpoints__checkpoint_id__get\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/v1/endpoints/{checkpoint_id}\n  method: delete\n  operationId: internal_delete_checkpoint_internal_v1_endpoints__checkpoint_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/v1/deployments/{checkpoint_id}\n  method: get\n  operationId: internal_get_checkpoint_internal_v1_deployments__checkpoint_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/v1/deployments/{checkpoint_id}\n  method: delete\n  operationId: internal_delete_checkpoint_internal_v1_deployments__checkpoint_id__delete\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/v1/deployments/{checkpoint_id}\n  method: patch\n  operationId: internal_update_deployment_internal_v1_deployments__checkpoint_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/v1/checkpoints/default\n  method: put\n  operationId: internal_set_default_checkpoint_internal_v1_checkpoints_default_put\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/v1/endpoints/default\n  method: put\n  operationId: internal_set_default_checkpoint_internal_v1_endpoints_default_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/v1/deployments/default\n  method: put\n  operationId: internal_set_default_checkpoint_internal_v1_deployments_default_put\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/v1/deployments/{checkpoint_id}/restart\n  method: post\n  operationId: internal_restart_deployment_internal_v1_deployments__checkpoint_id__restart_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/v1/deployments/{checkpoint_id}/stop\n  method: post\n  operationId: internal_stop_deployment_internal_v1_deployments__checkpoint_id__stop_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n  \
  \  escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/endpoints/inspect\n  method: post\n  operationId: inspect_endpoint_repo_v1_endpoints_inspect_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/deployments/inspect\n  method: post\n  operationId: inspect_endpoint_repo_v1_deployments_inspect_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/v1/endpoints/inspect\n  method: post\n  operationId: internal_inspect_endpoint_repo_internal_v1_endpoints_inspect_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/v1/deployments/inspect\n  method: post\n  operationId: internal_inspect_endpoint_repo_internal_v1_deployments_inspect_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/v1/deployments/{checkpoint_id}/sessions\n  method: get\n  operationId: internal_deployment_sessions_internal_v1_deployments__checkpoint_id__sessions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sessions\n  method: get\n  operationId: list_sessions_v1_sessions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sessions\n  method: post\n  operationId: create_session_v1_sessions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sessions/{session_id}\n  method: get\n  operationId: get_session_v1_sessions__session_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sessions/{session_id}\n  method: delete\n  operationId: delete_session_v1_sessions__session_id__delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sessions/{session_id}/heartbeat\n  method: post\n  operationId: heartbeat_v1_sessions__session_id__heartbeat_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sessions/{session_id}/detach\n  method: post\n  operationId: detach_session_v1_sessions__session_id__detach_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sessions/{session_id}/transport\n  method: post\n  operationId: report_transport_v1_sessions__session_id__transport_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sessions/{session_id}/latency\n  method: post\n  operationId: report_latency_v1_sessions__session_id__latency_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/v1/sessions\n  method: post\n  operationId: create_internal_session_internal_v1_sessions_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/v1/sessions/{session_id}\n  method: get\n  operationId: get_internal_session_internal_v1_sessions__session_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/v1/sessions/{session_id}\n  method: delete\n  operationId: delete_internal_session_internal_v1_sessions__session_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/v1/sessions/{session_id}/heartbeat\n\
  \  method: post\n  operationId: heartbeat_internal_session_internal_v1_sessions__session_id__heartbeat_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/v1/deployment-builds/{organization_id}/{checkpoint_id}/settled\n  method: post\n  operationId: build_settled_internal_v1_deployment_builds__organization_id___checkpoint_id__settled_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/v1/deployment-builds/{organization_id}/{checkpoint_id}/gpu\n\
  \  method: post\n  operationId: build_gpu_internal_v1_deployment_builds__organization_id___checkpoint_id__gpu_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/status\n  method: get\n  operationId: get_status_v1_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/models\n  method: get\n  operationId: list_models_v1_models_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/regions/probe-candidates\n  method: post\n  operationId: probe_candidates_v1_regions_probe_candidates_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/regions\n  method: get\n  operationId: list_regions_v1_regions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/regions/resolve\n  method: post\n  operationId: resolve_region_v1_regions_resolve_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/trainings/bases\n  method: get\n  operationId: training_bases_v1_trainings_bases_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trainings/estimate\n  method: post\n  operationId: estimate_training_v1_trainings_estimate_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trainings\n  method: get\n  operationId: list_trainings_v1_trainings_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trainings\n  method: post\n  operationId: create_training_v1_trainings_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/trainings/{run_id}\n\
  \  method: get\n  operationId: get_training_v1_trainings__run_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trainings/{run_id}\n  method: delete\n  operationId: delete_training_v1_trainings__run_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/trainings/{run_id}/cancel\n  method: post\n  operationId: cancel_training_v1_trainings__run_id__cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/trainings/{run_id}/stop\n  method: post\n  operationId: cancel_training_v1_trainings__run_id__stop_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/trainings/{run_id}/checkpoint\n  method: post\n  operationId: checkpoint_training_v1_trainings__run_id__checkpoint_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/trainings/{run_id}/resume\n  method: post\n  operationId: resume_training_v1_trainings__run_id__resume_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/trainings/{run_id}/deploy\n  method: post\n  operationId: deploy_training_v1_trainings__run_id__deploy_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/uploads\n  method: post\n  operationId: create_upload_v1_uploads_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /v1/uploads/{upload_id}/complete\n  method: post\n  operationId: complete_upload_v1_uploads__upload_id__complete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/datasets/recent\n  method: get\n  operationId: recent_datasets_v1_datasets_recent_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/v1/datasets/recent\n  method: get\n  operationId: internal_recent_datasets_internal_v1_datasets_recent_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/v1/trainings/bases\n\
  \  method: get\n  operationId: internal_training_bases_internal_v1_trainings_bases_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/v1/trainings/estimate\n  method: post\n  operationId: internal_estimate_training_internal_v1_trainings_estimate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (54 KB total) ---\n# Full source: https://artifacts.apis.io/dreamscale-labs/agentic-access/dreamscale-labs-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/dreamscale-labs/agentic-access/dreamscale-labs-agentic-access.yml
summary_line: 159 operations · 103 acting · 8 human-in-the-loop
tags:
- Company
- Robotics
- Physical AI
- Machine Learning
- Model Training
- Inference
- GPU Cloud
- Foundation Models
---
