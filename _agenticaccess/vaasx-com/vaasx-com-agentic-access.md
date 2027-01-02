---
acting_count: 49
action_class_counts:
  acting: 49
  connected: 39
api_specs:
- filename: vaasx-com-ac-api-openapi.yml
  format: yaml
  label: VAAS-X Ac API
  slug: vaasx-com-ac-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-ac-api-openapi.yml
- filename: vaasx-com-admin-api-openapi.yml
  format: yaml
  label: VAAS-X Admin API
  slug: vaasx-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-admin-api-openapi.yml
- filename: vaasx-com-agent-api-openapi.yml
  format: yaml
  label: VAAS-X Agent API
  slug: vaasx-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-agent-api-openapi.yml
- filename: vaasx-com-billing-api-openapi.yml
  format: yaml
  label: VAAS-X Billing API
  slug: vaasx-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-billing-api-openapi.yml
- filename: vaasx-com-devices-api-openapi.yml
  format: yaml
  label: VAAS-X Devices API
  slug: vaasx-com-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-devices-api-openapi.yml
- filename: vaasx-com-episode-api-openapi.yml
  format: yaml
  label: VAAS-X Episode API
  slug: vaasx-com-episode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-episode-api-openapi.yml
- filename: vaasx-com-episodes-api-openapi.yml
  format: yaml
  label: VAAS-X Episodes API
  slug: vaasx-com-episodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-episodes-api-openapi.yml
- filename: vaasx-com-free-signup-api-openapi.yml
  format: yaml
  label: VAAS-X Free Signup API
  slug: vaasx-com-free-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-free-signup-api-openapi.yml
- filename: vaasx-com-health-api-openapi.yml
  format: yaml
  label: VAAS-X Health API
  slug: vaasx-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-health-api-openapi.yml
- filename: vaasx-com-ingest-api-openapi.yml
  format: yaml
  label: VAAS-X Ingest API
  slug: vaasx-com-ingest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-ingest-api-openapi.yml
- filename: vaasx-com-internal-api-openapi.yml
  format: yaml
  label: VAAS-X Internal API
  slug: vaasx-com-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-internal-api-openapi.yml
- filename: vaasx-com-linked-api-openapi.yml
  format: yaml
  label: VAAS-X Linked API
  slug: vaasx-com-linked-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-linked-api-openapi.yml
- filename: vaasx-com-me-api-openapi.yml
  format: yaml
  label: VAAS-X Me API
  slug: vaasx-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-me-api-openapi.yml
- filename: vaasx-com-neighbours-api-openapi.yml
  format: yaml
  label: VAAS-X Neighbours API
  slug: vaasx-com-neighbours-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-neighbours-api-openapi.yml
- filename: vaasx-com-outcome-api-openapi.yml
  format: yaml
  label: VAAS-X Outcome API
  slug: vaasx-com-outcome-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-outcome-api-openapi.yml
- filename: vaasx-com-query-api-openapi.yml
  format: yaml
  label: VAAS-X Query API
  slug: vaasx-com-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-query-api-openapi.yml
- filename: vaasx-com-webhook-api-openapi.yml
  format: yaml
  label: VAAS-X Webhook API
  slug: vaasx-com-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-webhook-api-openapi.yml
consequence_counts:
  physical: 1
  read: 39
  safety-critical: 6
  write: 42
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 6
kind: agentic-access
layout: agentic-access
method: generated
name: VAAS-X Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /admin/keys/{api_key}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /admin/keys/{api_key}/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /admin/mcp/clients/{client_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /admin/shards/{device_id}/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /internal/portal/connections/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /me/reset-key
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /billing/checkout
operation_count: 88
overview: 'VAAS-X exposes 88 API operations that an AI agent could call, of which 49 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 39 read, 42 write, 1 physical, and 6 safety-critical.


  6 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: VAAS-X
provider_slug: vaasx-com
slug: vaasx-com-agentic-access
source_filename: vaasx-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/vaasx-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 88\n  by_action_class:\n    connected: 39\n    acting: 49\n  by_consequence:\n    read: 39\n    write: 42\n    physical: 1\n    safety-critical: 6\n  human_in_the_loop_required: 6\noperations:\n- path: /agent/model\n  method: get\n  operationId: agent_model_agent_model_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /health/capacity\n  method: get\n  operationId: health_capacity_health_capacity_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/switches\n  method: get\n  operationId: admin_switches_admin_switches_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/switches/signups\n  method: post\n  operationId: admin_switch_signups_admin_switches_signups_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/switches/app\n  method: post\n  operationId: admin_switch_app_admin_switches_app_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/switches/linked\n  method: post\n  operationId: admin_switch_linked_admin_switches_linked_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/switches/connector\n  method: post\n  operationId: admin_switch_connector_admin_switches_connector_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /admin/accounts/{customer_id}\n  method: get\n  operationId: admin_account_admin_accounts__customer_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/accounts/{customer_id}/pause\n  method: post\n  operationId: admin_pause_admin_accounts__customer_id__pause_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/accounts/{customer_id}/resume\n  method: post\n  operationId: admin_resume_admin_accounts__customer_id__resume_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/accounts/{customer_id}/plan\n  method: post\n  operationId: admin_plan_admin_accounts__customer_id__plan_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/accounts/{customer_id}/limits\n  method: post\n  operationId: admin_limits_admin_accounts__customer_id__limits_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/accounts/{customer_id}/meta\n  method: post\n  operationId:\
  \ admin_meta_admin_accounts__customer_id__meta_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/health\n  method: get\n  operationId: admin_health_admin_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/usage\n  method: get\n  operationId: admin_usage_admin_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/traffic\n  method: get\n  operationId: admin_traffic_admin_traffic_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /admin/errors\n  method: get\n  operationId: admin_errors_admin_errors_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/overview\n  method: get\n  operationId: admin_overview_admin_overview_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/audit\n  method: get\n  operationId: admin_audit_admin_audit_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /linked/accounts\n  method: get\n  operationId: linked_accounts_linked_accounts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /linked/{account_id}/query\n  method: get\n\
  \  operationId: linked_query_linked__account_id__query_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /linked/{account_id}/episode/{episode_id}\n  method: get\n  operationId: linked_episode_linked__account_id__episode__episode_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/dashboard\n  method: get\n  operationId: admin_dashboard_admin_dashboard_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method: get\n  operationId: me_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ingest\n  method: post\n  operationId: ingest_ingest_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /query\n  method: get\n  operationId: query_query_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /devices/{device_id}/fit\n  method: post\n  operationId: fit_my_device_model_devices__device_id__fit_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /devices/{device_id}/model\n  method: get\n  operationId: my_device_model_devices__device_id__model_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /devices/{device_id}/reindex\n  method: post\n  operationId: reindex_my_device_devices__device_id__reindex_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /neighbours\n  method: get\n  operationId: neighbours_neighbours_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /episode/{episode_id}\n  method: get\n  operationId: get_episode_episode__episode_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /episodes\n  method: get\n  operationId: list_episodes_episodes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outcome\n  method: post\n  operationId: outcome_outcome_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ac/ingest\n  method: post\n  operationId: ac_ingest_ac_ingest_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ac/query\n  method: post\n  operationId: ac_query_ac_query_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/devices\n  method: get\n  operationId: me_devices_me_devices_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /devices/{device_id}/fields\n  method: get\n  operationId: get_field_notes_devices__device_id__fields_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /devices/{device_id}/fields\n  method: put\n  operationId: put_field_notes_devices__device_id__fields_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /devices/{device_id}/fields\n  method: delete\n  operationId: delete_field_notes_devices__device_id__fields_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /devices/{device_id}\n  method: delete\n  operationId: delete_my_device_devices__device_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/checkout\n  method: post\n  operationId: billing_checkout_billing_checkout_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/portal\n  method: post\n  operationId: billing_portal_billing_portal_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/keys\n  method: get\n  operationId: admin_list_keys_admin_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/keys\n  method: post\n  operationId: admin_create_key_admin_keys_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/keys/{api_key}\n  method: delete\n  operationId: admin_revoke_key_admin_keys__api_key__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /admin/keys/{api_key}\n  method: patch\n  operationId: admin_update_tier_admin_keys__api_key__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/keys/{api_key}/deactivate\n  method: post\n  operationId: admin_deactivate_key_admin_keys__api_key__deactivate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/keys/{api_key}/reactivate\n  method: post\n  operationId: admin_reactivate_key_admin_keys__api_key__reactivate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/keys/{api_key}/reset\n  method: post\n  operationId: admin_reset_query_admin_keys__api_key__reset_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /admin/shards\n  method: get\n  operationId: admin_shards_admin_shards_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/shards/reconcile\n  method: post\n  operationId: admin_shards_reconcile_all_admin_shards_reconcile_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/shards/{device_id}/reconcile\n  method: post\n\
  \  operationId: admin_shard_reconcile_admin_shards__device_id__reconcile_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/shards/{device_id}/metrics\n  method: get\n  operationId: admin_shard_metrics_admin_shards__device_id__metrics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/shards/metrics/refresh\n  method: post\n  operationId: admin_shards_metrics_refresh_admin_shards_metrics_refresh_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /admin/shards/{device_id}/reconnect\n  method: post\n  operationId: admin_shard_reconnect_admin_shards__device_id__reconnect_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/shards/{device_id}/stop\n  method: post\n  operationId: admin_shard_stop_admin_shards__device_id__stop_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /admin/shards/{device_id}/start\n  method: post\n  operationId: admin_shard_start_admin_shards__device_id__start_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/shards/{device_id}\n  method: delete\n  operationId: admin_shard_delete_admin_shards__device_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/ac/devices\n  method: get\n  operationId: admin_ac_devices_admin_ac_devices_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/ac/{customer_id}/{device_id}\n  method: delete\n  operationId: admin_ac_delete_admin_ac__customer_id___device_id__delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/orphans\n  method: get\n  operationId: admin_orphans_admin_orphans_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/customers/{customer_id}/data\n  method: delete\n  operationId: admin_customer_purge_admin_customers__customer_id__data_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/reset-key\n  method: post\n  operationId: me_reset_key_me_reset_key_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /me/delete-account\n  method: post\n  operationId: me_delete_account_me_delete_account_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/alerts\n  method: get\n  operationId: admin_alerts_admin_alerts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/settings\n  method: get\n  operationId: admin_get_settings_admin_settings_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/settings\n  method: put\n  operationId: admin_update_settings_admin_settings_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/mcp/clients\n  method: get\n  operationId: admin_mcp_clients_admin_mcp_clients_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/mcp/clients/{client_id}\n  method: delete\n  operationId: admin_mcp_revoke_client_admin_mcp_clients__client_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /admin/mcp/clients/{client_id}/approve\n  method: post\n  operationId: admin_mcp_approve_client_admin_mcp_clients__client_id__approve_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/mcp/clients/{client_id}/convert-to-trusted\n  method: post\n  operationId: admin_mcp_convert_client_to_trusted_admin_mcp_clients__client_id__convert_to_trusted_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/mcp/orphaned-accounts\n  method: get\n  operationId: admin_mcp_orphaned_accounts_admin_mcp_orphaned_accounts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/fleetcog/mcp-review\n  method: get\n  operationId: admin_fleetcog_mcp_review_admin_fleetcog_mcp_review_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/fleetcog/mcp-sweep\n  method: post\n  operationId: admin_fleetcog_mcp_sweep_admin_fleetcog_mcp_sweep_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /admin/fleetcog/mcp-apply\n  method: post\n  operationId: admin_fleetcog_mcp_apply_admin_fleetcog_mcp_apply_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/mcp/activity\n  method: get\n  operationId: admin_mcp_activity_admin_mcp_activity_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/mcp/settings\n  method: get\n  operationId: admin_mcp_get_settings_admin_mcp_settings_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/mcp/settings\n  method: post\n  operationId: admin_mcp_update_settings_admin_mcp_settings_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/portal/requests\n  method: get\n  operationId: admin_portal_requests_admin_portal_requests_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/portal/requests/{request_id}/{decision}\n  method: post\n  operationId: admin_portal_decide_admin_portal_requests__request_id___decision__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/portal/links\n\
  \  method: get\n  operationId: admin_portal_links_admin_portal_links_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/portal/insights\n  method: get\n  operationId: admin_portal_insights_admin_portal_insights_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/portal/unlink\n  method: post\n  operationId: admin_portal_unlink_admin_portal_unlink_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/portal/connections\n  method: get\n  operationId: internal_portal_connections_internal_portal_connections_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/portal/connections/revoke\n  method: post\n  operationId: internal_portal_revoke_connection_internal_portal_connections_revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /free-signup\n  method: post\n  operationId: free_signup_free_signup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook\n  method: post\n  operationId:\
  \ webhook_webhook_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/vaasx-com/agentic-access/vaasx-com-agentic-access.yml
summary_line: 88 operations · 49 acting · 6 human-in-the-loop
tags:
- Artificial Intelligence
- Memory
- Devices
- Platform
- Persistent
---
