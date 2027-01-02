---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 17
api_specs:
- filename: tradesapi-com-batch-jobs-api-openapi.yml
  format: yaml
  label: TradesAPI Batch Jobs API
  slug: tradesapi-com-batch-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradesapi-com/openapi/tradesapi-com-batch-jobs-api-openapi.yml
- filename: tradesapi-com-billing-api-openapi.yml
  format: yaml
  label: TradesAPI Billing API
  slug: tradesapi-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradesapi-com/openapi/tradesapi-com-billing-api-openapi.yml
- filename: tradesapi-com-export-api-openapi.yml
  format: yaml
  label: TradesAPI Export API
  slug: tradesapi-com-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradesapi-com/openapi/tradesapi-com-export-api-openapi.yml
- filename: tradesapi-com-health-api-openapi.yml
  format: yaml
  label: TradesAPI Health API
  slug: tradesapi-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradesapi-com/openapi/tradesapi-com-health-api-openapi.yml
- filename: tradesapi-com-monitoring-api-openapi.yml
  format: yaml
  label: TradesAPI Monitoring API
  slug: tradesapi-com-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradesapi-com/openapi/tradesapi-com-monitoring-api-openapi.yml
- filename: tradesapi-com-public-api-openapi.yml
  format: yaml
  label: TradesAPI Public API
  slug: tradesapi-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradesapi-com/openapi/tradesapi-com-public-api-openapi.yml
- filename: tradesapi-com-resolve-api-openapi.yml
  format: yaml
  label: TradesAPI Resolve API
  slug: tradesapi-com-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradesapi-com/openapi/tradesapi-com-resolve-api-openapi.yml
- filename: tradesapi-com-search-api-openapi.yml
  format: yaml
  label: TradesAPI Search API
  slug: tradesapi-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradesapi-com/openapi/tradesapi-com-search-api-openapi.yml
- filename: tradesapi-com-status-api-openapi.yml
  format: yaml
  label: TradesAPI Status API
  slug: tradesapi-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradesapi-com/openapi/tradesapi-com-status-api-openapi.yml
- filename: tradesapi-com-verify-api-openapi.yml
  format: yaml
  label: TradesAPI Verify API
  slug: tradesapi-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradesapi-com/openapi/tradesapi-com-verify-api-openapi.yml
- filename: tradesapi-com-webhooks-api-openapi.yml
  format: yaml
  label: TradesAPI Webhooks API
  slug: tradesapi-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradesapi-com/openapi/tradesapi-com-webhooks-api-openapi.yml
consequence_counts:
  read: 17
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TradesAPI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 34
overview: 'TradesAPI exposes 34 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read and 17 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TradesAPI
provider_slug: tradesapi-com
slug: tradesapi-com-agentic-access
source_filename: tradesapi-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/tradesapi-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 34\n  by_action_class:\n    connected: 17\n    acting: 17\n  by_consequence:\n    read: 17\n    write: 17\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: health_check_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status.json\n  method: get\n  operationId: status_json_status_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /verify\n\
  \  method: get\n  operationId: verify_license_verify_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /batch\n  method: post\n  operationId: batch_verify_batch_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /batch/jobs\n  method: post\n  operationId: submit_batch_job_batch_jobs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /batch/jobs/{job_id}\n  method: get\n  operationId: get_batch_job_batch_jobs__job_id__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /batch/jobs/{job_id}/items\n  method: get\n  operationId: get_batch_job_items_batch_jobs__job_id__items_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  operationId: search_by_name_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /resolve\n  method: post\n  operationId: resolve_name_resolve_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /states\n\
  \  method: get\n  operationId: list_states_states_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/balance\n  method: get\n  operationId: get_balance_billing_balance_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/api/export\n  method: get\n  operationId: export_audit_log_dashboard_api_export_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/subscriptions\n  method: post\n  operationId: create_subscription_webhooks_subscriptions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/subscriptions\n  method: get\n  operationId: list_subscriptions_webhooks_subscriptions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/subscriptions/{sub_id}\n  method: get\n  operationId: get_subscription_webhooks_subscriptions__sub_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/subscriptions/{sub_id}\n  method: patch\n  operationId: update_subscription_webhooks_subscriptions__sub_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /webhooks/subscriptions/{sub_id}\n  method: delete\n  operationId: delete_subscription_webhooks_subscriptions__sub_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/subscriptions/{sub_id}/rotate-secret\n  method: post\n  operationId: rotate_secret_webhooks_subscriptions__sub_id__rotate_secret_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/subscriptions/{sub_id}/test\n  method: post\n  operationId: test_subscription_webhooks_subscriptions__sub_id__test_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/deliveries\n  method: get\n  operationId: list_deliveries_webhooks_deliveries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/deliveries/{attempt_id}/replay\n  method: post\n  operationId: replay_delivery_webhooks_deliveries__attempt_id__replay_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/sink\n  method: post\n  operationId: mint_sink_webhooks_sink_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/sink/{token}\n  method: post\n  operationId: receive_webhooks_sink__token__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/sink/{token}\n  method: get\n  operationId: read_webhooks_sink__token__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/sink/{token}\n  method: delete\n  operationId: clear_webhooks_sink__token__delete\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitor\n  method: post\n  operationId: create_monitor_monitor_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitor\n  method: get\n  operationId: list_monitors_monitor_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitor/bulk\n  method: post\n  operationId: bulk_create_monitor_bulk_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitor/usage\n  method: get\n  operationId: get_usage_monitor_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitor/{monitor_id}/flip\n  method: post\n  operationId: flip_sandbox_monitor_monitor__monitor_id__flip_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitor/{monitor_id}\n  method: get\n  operationId: get_monitor_monitor__monitor_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitor/{monitor_id}\n  method: patch\n  operationId: update_monitor_monitor__monitor_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitor/{monitor_id}\n  method: delete\n  operationId: delete_monitor_monitor__monitor_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitor/{monitor_id}/events\n  method: get\n  operationId: list_monitor_events_monitor__monitor_id__events_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tradesapi-com/agentic-access/tradesapi-com-agentic-access.yml
summary_line: 34 operations · 17 acting
tags:
- License Verification
- B2B SaaS
- Monitoring
- Municipal Licensing
- Compliance
- MCP
---
