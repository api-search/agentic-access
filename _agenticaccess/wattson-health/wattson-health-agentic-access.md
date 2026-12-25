---
acting_count: 30
action_class_counts:
  acting: 30
  connected: 37
api_specs:
- filename: wattson-health-actions-api-openapi.yml
  format: yaml
  label: Wattson Health Actions API
  slug: wattson-health-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattson-health/openapi/wattson-health-actions-api-openapi.yml
- filename: wattson-health-automations-api-openapi.yml
  format: yaml
  label: Wattson Health Automations API
  slug: wattson-health-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattson-health/openapi/wattson-health-automations-api-openapi.yml
- filename: wattson-health-capabilities-api-openapi.yml
  format: yaml
  label: Wattson Health Capabilities API
  slug: wattson-health-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattson-health/openapi/wattson-health-capabilities-api-openapi.yml
- filename: wattson-health-communication-records-api-openapi.yml
  format: yaml
  label: Wattson Health Communication Records API
  slug: wattson-health-communication-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattson-health/openapi/wattson-health-communication-records-api-openapi.yml
- filename: wattson-health-configured-capabilities-api-openapi.yml
  format: yaml
  label: Wattson Health Configured Capabilities API
  slug: wattson-health-configured-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattson-health/openapi/wattson-health-configured-capabilities-api-openapi.yml
- filename: wattson-health-connections-api-openapi.yml
  format: yaml
  label: Wattson Health Connections API
  slug: wattson-health-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattson-health/openapi/wattson-health-connections-api-openapi.yml
- filename: wattson-health-organization-api-openapi.yml
  format: yaml
  label: Wattson Health Organization API
  slug: wattson-health-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattson-health/openapi/wattson-health-organization-api-openapi.yml
- filename: wattson-health-pipedream-api-openapi.yml
  format: yaml
  label: Wattson Health Pipedream API
  slug: wattson-health-pipedream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattson-health/openapi/wattson-health-pipedream-api-openapi.yml
- filename: wattson-health-recipes-api-openapi.yml
  format: yaml
  label: Wattson Health Recipes API
  slug: wattson-health-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattson-health/openapi/wattson-health-recipes-api-openapi.yml
- filename: wattson-health-run-groups-api-openapi.yml
  format: yaml
  label: Wattson Health Run Groups API
  slug: wattson-health-run-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattson-health/openapi/wattson-health-run-groups-api-openapi.yml
- filename: wattson-health-runs-api-openapi.yml
  format: yaml
  label: Wattson Health Runs API
  slug: wattson-health-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattson-health/openapi/wattson-health-runs-api-openapi.yml
consequence_counts:
  physical: 1
  read: 37
  safety-critical: 1
  write: 28
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Wattson Health Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/public/v1/automations/{automation_id}/disable/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/public/v1/configured-capabilities/{configured_capability_id}/deploy/
operation_count: 67
overview: 'Wattson Health exposes 67 API operations that an AI agent could call, of which 30 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 37 read, 28 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Wattson Health
provider_slug: wattson-health
slug: wattson-health-agentic-access
source_filename: wattson-health-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/wattson-health-tremi-automation-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 67\n  by_action_class:\n    connected: 37\n    acting: 30\n  by_consequence:\n    read: 37\n    write: 28\n    safety-critical: 1\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/public/v1/actions/{action_id}/\n  method: get\n  operationId: actions_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/actions/{action_id}/rerun/\n  method: post\n  operationId: actions_rerun_create\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/actions/{action_id}/resume/\n  method: post\n  operationId: actions_resume_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/actions/{action_id}/skip/\n  method: get\n  operationId: actions_skip_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/actions/{action_id}/skip/\n  method: post\n  operationId: actions_skip_create\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/automations/\n  method: get\n  operationId: automations_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/automations/\n  method: post\n  operationId: automations_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/automations/{automation_id}/\n  method: get\n  operationId: automations_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/automations/{automation_id}/\n  method: patch\n  operationId: automations_partial_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/automations/{automation_id}/activation-preflight/\n  method: get\n  operationId: automations_activation_preflight_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/automations/{automation_id}/bulk-runs/\n  method: post\n  operationId: automations_bulk_runs_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/automations/{automation_id}/bulk-runs/validate/\n  method: post\n  operationId: automations_bulk_runs_validate_create\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/automations/{automation_id}/configuration/\n  method: get\n  operationId: automations_configuration_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/automations/{automation_id}/configuration/\n  method: put\n  operationId: automations_configuration_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n   \
  \ escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/automations/{automation_id}/configuration/preflight/\n  method: post\n  operationId: automations_configuration_preflight_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/automations/{automation_id}/configuration/publish/\n  method: post\n  operationId: automations_configuration_publish_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/automations/{automation_id}/configuration/versions/{version}/\n\
  \  method: get\n  operationId: automations_configuration_versions_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/automations/{automation_id}/disable/\n  method: post\n  operationId: automations_disable_create\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/public/v1/automations/{automation_id}/enable/\n  method: post\n  operationId: automations_enable_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/automations/{automation_id}/metadata/\n  method: patch\n  operationId: automations_metadata_partial_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/automations/{automation_id}/runs/\n  method: post\n  operationId: automations_runs_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/automations/setup-options/\n  method: post\n  operationId: automations_setup_options_create\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/automations/validate/\n  method: post\n  operationId: automations_validate_create\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/capabilities/apps/\n  method: get\n  operationId: capabilities_apps_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/capabilities/components/\n  method: get\n  operationId: capabilities_components_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/capabilities/components/{component_key}/configuration/\n  method: get\n  operationId: capabilities_components_configuration_retrieve\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/capabilities/components/{component_key}/configuration-bundle/\n  method: get\n  operationId: capabilities_components_configuration_bundle_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/capabilities/components/{component_key}/properties/{property_key}/options/\n  method: get\n  operationId: capabilities_components_properties_options_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/capabilities/providers/\n  method: get\n  operationId: capabilities_providers_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/communication-records/{communication_record_id}/\n  method: get\n  operationId: communication_records_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/configured-capabilities/\n  method: get\n  operationId: configured_capabilities_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/configured-capabilities/\n  method: post\n  operationId: configured_capabilities_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/configured-capabilities/{configured_capability_id}/\n\
  \  method: get\n  operationId: configured_capabilities_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/configured-capabilities/{configured_capability_id}/\n  method: patch\n  operationId: configured_capabilities_partial_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/configured-capabilities/{configured_capability_id}/deploy/\n  method: post\n  operationId: configured_capabilities_deploy_create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/connections/\n  method: get\n  operationId: connections_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/connections/\n  method: post\n  operationId: connections_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/connections/{connection_id}/\n  method: get\n  operationId: connections_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/connections/{connection_id}/secret/\n\
  \  method: put\n  operationId: connections_secret_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/connections/{connection_id}/validate/\n  method: post\n  operationId: connections_validate_create\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/organization/\n  method: get\n  operationId: organization_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/pipedream/accounts/sync/\n  method: post\n  operationId: pipedream_accounts_sync_create\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/pipedream/apps/catalog/\n  method: get\n  operationId: pipedream_apps_catalog_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/pipedream/connect-sessions/{session_id}/\n  method: get\n  operationId: pipedream_connect_sessions_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/pipedream/connect-token/\n  method: post\n  operationId: pipedream_connect_token_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/recipes/\n  method: get\n  operationId: strategy_recipe_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/recipes/{recipe_key}/\n  method: get\n  operationId: strategy_recipe_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/recipes/{recipe_key}/\n  method: post\n  operationId: recipes_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/public/v1/recipes/{recipe_key}/prepare/\n  method: post\n  operationId: recipes_prepare_create\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/recipes/{recipe_key}/slot-options/\n  method: post\n  operationId: recipes_slot_options_create\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/run-groups/\n  method: get\n  operationId: run_groups_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/run-groups/{group_id}/\n  method: get\n  operationId: run_groups_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/public/v1/run-groups/{group_id}/cancel/\n  method: post\n  operationId: run_groups_cancel_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/run-groups/{group_id}/metadata/\n  method: patch\n  operationId: run_groups_metadata_partial_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/run-groups/{group_id}/pause/\n  method: post\n  operationId: run_groups_pause_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/run-groups/{group_id}/resume/\n  method: post\n  operationId: run_groups_resume_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/run-groups/{group_id}/rows/\n  method: get\n  operationId: run_groups_rows_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/runs/\n  method: get\n  operationId: runs_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/public/v1/runs/{run_id}/\n  method: get\n  operationId: runs_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/runs/{run_id}/acknowledge/\n  method: post\n  operationId: runs_acknowledge_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/runs/{run_id}/actions/\n  method: get\n  operationId: runs_actions_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/runs/{run_id}/analysis/\n  method: get\n  operationId: runs_analysis_retrieve\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/runs/{run_id}/analysis/\n  method: patch\n  operationId: runs_analysis_partial_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/runs/{run_id}/cancel/\n  method: post\n  operationId: runs_cancel_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/runs/{run_id}/dispatches/\n  method: get\n  operationId: runs_dispatches_list\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/runs/{run_id}/metadata/\n  method: patch\n  operationId: runs_metadata_partial_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/v1/runs/{run_id}/resume-review/\n  method: post\n  operationId: runs_resume_review_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/wattson-health/agentic-access/wattson-health-agentic-access.yml
summary_line: 67 operations · 30 acting · 1 human-in-the-loop
tags:
- Company
- Healthcare
- Patient Engagement
- Pharmacy
- Automation
- AI Voice
- SMS
- Y Combinator
---
