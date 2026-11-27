---
acting_count: 61
action_class_counts:
  acting: 61
  connected: 80
api_specs:
- filename: foresea-ink-agent-api-openapi.yml
  format: yaml
  label: Foresea Agent API
  slug: foresea-ink-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foresea-ink/openapi/foresea-ink-agent-api-openapi.yml
- filename: foresea-ink-agents-api-openapi.yml
  format: yaml
  label: Foresea Agents API
  slug: foresea-ink-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foresea-ink/openapi/foresea-ink-agents-api-openapi.yml
- filename: foresea-ink-analytics-api-openapi.yml
  format: yaml
  label: Foresea Analytics API
  slug: foresea-ink-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foresea-ink/openapi/foresea-ink-analytics-api-openapi.yml
- filename: foresea-ink-auth-api-openapi.yml
  format: yaml
  label: Foresea Auth API
  slug: foresea-ink-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foresea-ink/openapi/foresea-ink-auth-api-openapi.yml
- filename: foresea-ink-autonomous-twin-api-openapi.yml
  format: yaml
  label: Foresea Autonomous Twin API
  slug: foresea-ink-autonomous-twin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foresea-ink/openapi/foresea-ink-autonomous-twin-api-openapi.yml
- filename: foresea-ink-feed-api-openapi.yml
  format: yaml
  label: Foresea Feed API
  slug: foresea-ink-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foresea-ink/openapi/foresea-ink-feed-api-openapi.yml
- filename: foresea-ink-inference-api-openapi.yml
  format: yaml
  label: Foresea Inference API
  slug: foresea-ink-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foresea-ink/openapi/foresea-ink-inference-api-openapi.yml
- filename: foresea-ink-kite-connect-api-openapi.yml
  format: yaml
  label: Foresea Kite Connect API
  slug: foresea-ink-kite-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foresea-ink/openapi/foresea-ink-kite-connect-api-openapi.yml
- filename: foresea-ink-kite-personal-api-openapi.yml
  format: yaml
  label: Foresea Kite Personal API
  slug: foresea-ink-kite-personal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foresea-ink/openapi/foresea-ink-kite-personal-api-openapi.yml
- filename: foresea-ink-knowledge-api-openapi.yml
  format: yaml
  label: Foresea Knowledge API
  slug: foresea-ink-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foresea-ink/openapi/foresea-ink-knowledge-api-openapi.yml
- filename: foresea-ink-markets-api-openapi.yml
  format: yaml
  label: Foresea Markets API
  slug: foresea-ink-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foresea-ink/openapi/foresea-ink-markets-api-openapi.yml
- filename: foresea-ink-model-providers-api-openapi.yml
  format: yaml
  label: Foresea Model Providers API
  slug: foresea-ink-model-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foresea-ink/openapi/foresea-ink-model-providers-api-openapi.yml
- filename: foresea-ink-predict-api-openapi.yml
  format: yaml
  label: Foresea Predict API
  slug: foresea-ink-predict-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foresea-ink/openapi/foresea-ink-predict-api-openapi.yml
- filename: foresea-ink-system-api-openapi.yml
  format: yaml
  label: Foresea System API
  slug: foresea-ink-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foresea-ink/openapi/foresea-ink-system-api-openapi.yml
- filename: foresea-ink-trading-api-openapi.yml
  format: yaml
  label: Foresea Trading API
  slug: foresea-ink-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foresea-ink/openapi/foresea-ink-trading-api-openapi.yml
- filename: foresea-ink-venue-apis-api-openapi.yml
  format: yaml
  label: Foresea Venue APIs API
  slug: foresea-ink-venue-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foresea-ink/openapi/foresea-ink-venue-apis-api-openapi.yml
- filename: foresea-ink-webhooks-api-openapi.yml
  format: yaml
  label: Foresea Webhooks API
  slug: foresea-ink-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foresea-ink/openapi/foresea-ink-webhooks-api-openapi.yml
consequence_counts:
  physical: 5
  read: 80
  safety-critical: 1
  write: 55
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Foresea Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /twin/mandates/{mandate_id}/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /trading/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /trading/orders/{audit_order_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /trading/orders/{audit_order_id}/reconcile
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /trading/runs
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /trading/runs/{run_id}/reconcile
operation_count: 141
overview: 'Foresea exposes 141 API operations that an AI agent could call, of which 61 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 80 read, 55 write, 5 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Foresea
provider_slug: foresea-ink
slug: foresea-ink-agentic-access
source_filename: foresea-ink-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/foresea-ink-agent-api-openapi.yml, openapi/foresea-ink-agents-api-openapi.yml,\n  openapi/foresea-ink-analytics-api-openapi.yml, openapi/foresea-ink-auth-api-openapi.yml, openapi/foresea-ink-autonomous-twin-api-openapi.yml,\n  openapi/foresea-ink-feed-api-openapi.yml, openapi/foresea-ink-inference-api-openapi.yml, openapi/foresea-ink-kite-connect-api-openapi.yml,\n  openapi/foresea-ink-kite-personal-api-openapi.yml, openapi/foresea-ink-knowledge-api-openapi.yml,\n  openapi/foresea-ink-markets-api-openapi.yml, openapi/foresea-ink-model-providers-api-openapi.yml,\n  openapi/foresea-ink-predict-api-openapi.yml, openapi/foresea-ink-system-api-openapi.yml, openapi/foresea-ink-trading-api-openapi.yml,\n  openapi/foresea-ink-venue-apis-api-openapi.yml, openapi/foresea-ink-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting\
  \ point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 141\n  by_action_class:\n    acting: 61\n    connected: 80\n  by_consequence:\n    write: 55\n    read: 80\n    safety-critical: 1\n    physical: 5\n  human_in_the_loop_required: 1\noperations:\n- path: /agent/debate\n  method: post\n  operationId: agent_debate_agent_debate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pr-agent\n  method: get\n  operationId: pr_agent_packet_pr_agent_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent-profiles\n  method: get\n  operationId: list_agent_profiles_agent_profiles_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent-profiles/copy\n  method: post\n  operationId: copy_agent_profile_agent_profiles_copy_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent-profiles/{profile_id}\n  method: delete\n  operationId: delete_agent_profile_agent_profiles__profile_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/runs\n  method: get\n  operationId: list_agent_runs_agent_runs_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/runs/{run_id}\n  method: get\n  operationId: read_agent_run_agent_runs__run_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/analyze\n  method: post\n  operationId: agent_analyze_agent_analyze_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/analyze/stream\n  method: post\n  operationId: agent_analyze_stream_agent_analyze_stream_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/scan\n  method: get\n  operationId: agent_scan_agent_scan_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/export.parquet\n  method: get\n  operationId: analytics_export_parquet_analytics_export_parquet_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/google\n  method: post\n  operationId: auth_google_auth_google_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n-\
  \ path: /auth/github\n  method: post\n  operationId: auth_github_auth_github_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/register\n  method: post\n  operationId: auth_register_auth_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/login\n  method: post\n  operationId: auth_login_auth_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/me\n  method: get\n  operationId: auth_me_auth_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /personal-ledger\n  method: get\n  operationId: list_personal_ledger_personal_ledger_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /personal-ledger/{entry_id}\n  method: put\n  operationId: save_personal_ledger_entry_personal_ledger__entry_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /personal-ledger/{entry_id}\n  method: delete\n  operationId:\
  \ delete_personal_ledger_entry_personal_ledger__entry_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /personal-ledger/{entry_id}/verdict\n  method: patch\n  operationId: judge_personal_ledger_entry_personal_ledger__entry_id__verdict_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /favorites\n  method: get\n  operationId: list_favorites_favorites_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /favorites/{key}\n  method: put\n  operationId: save_favorite_favorites__key__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /favorites/{key}\n  method: delete\n  operationId: remove_favorite_favorites__key__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /favorites/prices\n  method: get\n  operationId: favorite_prices_favorites_prices_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /twin/mandates\n\
  \  method: post\n  operationId: create_route_twin_mandates_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /twin/mandates/{mandate_id}\n  method: get\n  operationId: read_route_twin_mandates__mandate_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /twin/mandates/{mandate_id}/revisions\n  method: post\n  operationId: revise_route_twin_mandates__mandate_id__revisions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /twin/mandates/{mandate_id}/approve\n  method: post\n  operationId: approve_route_twin_mandates__mandate_id__approve_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /twin/mandates/{mandate_id}/revoke\n  method: post\n  operationId: revoke_route_twin_mandates__mandate_id__revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /twin/status\n  method: get\n  operationId: status_route_twin_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /twin/portfolio\n  method: get\n  operationId: portfolio_route_twin_portfolio_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /twin/decisions\n  method: get\n  operationId: decisions_route_twin_decisions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /twin/commands\n  method: get\n  operationId: commands_route_twin_commands_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /twin/readiness\n  method: get\n  operationId: readiness_route_twin_readiness_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /twin/pause\n  method: post\n  operationId: pause_route_twin_pause_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /twin/commands/{command_id}/cancel\n  method: post\n  operationId: cancel_route_twin_commands__command_id__cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /twin/accounts/{scope_id}/opening\n  method: get\n  operationId: review_route_twin_accounts__scope_id__opening_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /twin/accounts/{scope_id}/opening\n  method: post\n  operationId: confirm_route_twin_accounts__scope_id__opening_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /feed/latest\n  method: get\n  operationId: feed_latest_route_feed_latest_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feed/stream\n  method: get\n  operationId: feed_stream_feed_stream_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /predict\n  method: post\n  operationId: predict_predict_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /predict/device/prepare\n  method: post\n  operationId: predict_device_prepare_predict_device_prepare_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /predict/device/finish\n  method: post\n  operationId: predict_device_finish_predict_device_finish_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /predict/stream\n  method: post\n  operationId: predict_stream_predict_stream_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /predict/ensemble\n  method: post\n  operationId: predict_ensemble_predict_ensemble_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /predict/batch\n  method: post\n  operationId: predict_batch_predict_batch_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integrations/kite/quotes\n  method: get\n  operationId: kite_market_quotes_integrations_kite_quotes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integrations/kite/history\n  method: get\n  operationId: kite_market_history_integrations_kite_history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integrations/kite\n  method: get\n  operationId: kite_connection_status_integrations_kite_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integrations/kite\n  method: put\n  operationId: kite_connect_integrations_kite_put\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integrations/kite\n  method: delete\n  operationId: kite_disconnect_integrations_kite_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integrations/kite/{resource}\n  method: get\n  operationId: kite_account_resource_integrations_kite__resource__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rag/ingest\n  method: post\n  operationId: rag_ingest_rag_ingest_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rag/search\n  method: get\n  operationId: rag_search_rag_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rag/documents\n  method: get\n  operationId: rag_documents_rag_documents_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rag/documents\n  method: delete\n  operationId: rag_delete_rag_documents_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /markets/polymarket\n  method: get\n  operationId: market_polymarket_markets_polymarket_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /markets/kalshi\n  method: get\n  operationId: market_kalshi_markets_kalshi_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market/batch\n  method: get\n  operationId: market_batch_market_batch_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /radar\n  method: get\n  operationId: radar_radar_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /radar/delta\n  method: get\n  operationId: radar_delta_radar_delta_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /radar/stream\n  method: get\n  operationId: radar_stream_radar_stream_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market/exchange-status\n  method: get\n  operationId: market_exchange_status_market_exchange_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market/orderbook\n  method: get\n  operationId: market_orderbook_route_market_orderbook_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market/trades\n  method:\
  \ get\n  operationId: market_trades_route_market_trades_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market/leaderboard\n  method: get\n  operationId: market_leaderboard_route_market_leaderboard_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market/tags\n  method: get\n  operationId: market_tags_route_market_tags_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market/price-history\n  method: get\n  operationId: market_price_history_route_market_price_history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /markets/index-forecast\n  method: get\n\
  \  operationId: markets_index_forecast_markets_index_forecast_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /markets/commodity-pairs\n  method: get\n  operationId: markets_commodity_pairs_markets_commodity_pairs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market/weather-radar\n  method: get\n  operationId: market_weather_radar_market_weather_radar_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/arbitrage/cross-venue\n  method: get\n  operationId: arbitrage_cross_venue_route_v1_arbitrage_cross_venue_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/market/whale-flow\n  method: get\n  operationId: market_whale_flow_route_v1_market_whale_flow_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market/quote\n  method: get\n  operationId: market_quote_market_quote_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market/forecast\n  method: post\n  operationId: market_forecast_market_forecast_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /market/forecast/stream\n  method: post\n  operationId: market_forecast_stream_market_forecast_stream_post\n  x-agentic-access:\n   \
  \ action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /markets/search\n  method: get\n  operationId: markets_search_markets_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/user/model-providers\n  method: get\n  operationId: list_user_model_providers_api_user_model_providers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/user/model-providers/{provider_id}\n  method: put\n  operationId: save_user_model_provider_api_user_model_providers__provider_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/user/model-providers/{provider_id}\n  method: delete\n  operationId: delete_user_model_provider_api_user_model_providers__provider_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/user/model-providers/{provider_id}/test\n  method: post\n  operationId: test_user_model_provider_api_user_model_providers__provider_id__test_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /v1/batch/forecast\n  method: post\n  operationId: batch_forecast_route_v1_batch_forecast_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /track-record/digest\n  method: get\n  operationId: track_record_digest_track_record_digest_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /benchmark/score\n  method: post\n  operationId: benchmark_score_benchmark_score_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /track-record\n  method: get\n  operationId: track_record_track_record_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /edge-board\n  method: get\n  operationId: edge_board_edge_board_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fund/board\n  method: get\n  operationId: fund_board_fund_board_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent-trading/board\n  method: get\n  operationId: agent_trading_board_agent_trading_board_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent-trading/audits\n\
  \  method: get\n  operationId: agent_trading_audits_agent_trading_audits_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market/history\n  method: get\n  operationId: market_history_market_history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market/explain-shift\n  method: post\n  operationId: explain_shift_market_explain_shift_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /live-prices\n  method: get\n  operationId: live_prices_live_prices_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /crypto-5m/equity\n  method: get\n  operationId: crypto_5m_equity_crypto_5m_equity_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /crypto-5m/kalshi-edge\n  method: get\n  operationId: crypto_5m_kalshi_edge_crypto_5m_kalshi_edge_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /track-record/pending-markets\n  method: get\n  operationId: pending_markets_track_record_pending_markets_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /track-record/mark-enrolled\n  method: post\n  operationId: mark_enrolled_track_record_mark_enrolled_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ready\n  method: get\n  operationId: ready_ready_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/visit\n  method: post\n  operationId: record_visit_analytics_visit_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /analytics/event\n  method: post\n  operationId: record_analytics_event_analytics_event_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analytics/summary\n  method: get\n  operationId: analytics_summary_analytics_summary_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/events/summary\n  method: get\n  operationId: analytics_events_summary_analytics_events_summary_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/events/recent\n  method: get\n  operationId: recent_analytics_events_analytics_events_recent_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/users\n  method: get\n  operationId: list_registered_users_analytics_users_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/export\n  method: get\n  operationId: export_analytics_csv_analytics_export_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/dashboard\n  method: get\n  operationId: analytics_dashboard_analytics_dashboard_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /forecasts/share\n  method: post\n  operationId: share_forecast_forecasts_share_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /feedback\n  method: post\n  operationId: submit_feedback_feedback_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stream/radar\n  method: get\n  operationId: stream_radar_stream_radar_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (42 KB total) ---\n# Full source: https://artifacts.apis.io/foresea-ink/agentic-access/foresea-ink-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/foresea-ink/agentic-access/foresea-ink-agentic-access.yml
summary_line: 141 operations · 61 acting · 1 human-in-the-loop
tags:
- Prediction-Market
- Intelligence
- Forecasting
- Data Analytics
- Business
---
