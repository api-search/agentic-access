---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 11
api_specs:
- filename: getyourjob-pro-api-keys-api-openapi.yml
  format: yaml
  label: GetYourJob API Keys API
  slug: getyourjob-pro-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getyourjob-pro/openapi/getyourjob-pro-api-keys-api-openapi.yml
- filename: getyourjob-pro-document-parsing-api-openapi.yml
  format: yaml
  label: GetYourJob Document Parsing API
  slug: getyourjob-pro-document-parsing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getyourjob-pro/openapi/getyourjob-pro-document-parsing-api-openapi.yml
- filename: getyourjob-pro-enrichment-api-openapi.yml
  format: yaml
  label: GetYourJob Enrichment API
  slug: getyourjob-pro-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getyourjob-pro/openapi/getyourjob-pro-enrichment-api-openapi.yml
- filename: getyourjob-pro-eval-api-openapi.yml
  format: yaml
  label: GetYourJob Eval API
  slug: getyourjob-pro-eval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getyourjob-pro/openapi/getyourjob-pro-eval-api-openapi.yml
- filename: getyourjob-pro-health-api-openapi.yml
  format: yaml
  label: GetYourJob Health API
  slug: getyourjob-pro-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getyourjob-pro/openapi/getyourjob-pro-health-api-openapi.yml
- filename: getyourjob-pro-index-api-openapi.yml
  format: yaml
  label: GetYourJob Index API
  slug: getyourjob-pro-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getyourjob-pro/openapi/getyourjob-pro-index-api-openapi.yml
- filename: getyourjob-pro-matching-api-openapi.yml
  format: yaml
  label: GetYourJob Matching API
  slug: getyourjob-pro-matching-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getyourjob-pro/openapi/getyourjob-pro-matching-api-openapi.yml
- filename: getyourjob-pro-matching-session-api-openapi.yml
  format: yaml
  label: GetYourJob Matching Session API
  slug: getyourjob-pro-matching-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getyourjob-pro/openapi/getyourjob-pro-matching-session-api-openapi.yml
- filename: getyourjob-pro-model-api-openapi.yml
  format: yaml
  label: GetYourJob Model API
  slug: getyourjob-pro-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getyourjob-pro/openapi/getyourjob-pro-model-api-openapi.yml
- filename: getyourjob-pro-root-api-openapi.yml
  format: yaml
  label: GetYourJob Root API
  slug: getyourjob-pro-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getyourjob-pro/openapi/getyourjob-pro-root-api-openapi.yml
- filename: getyourjob-pro-usage-api-openapi.yml
  format: yaml
  label: GetYourJob Usage API
  slug: getyourjob-pro-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getyourjob-pro/openapi/getyourjob-pro-usage-api-openapi.yml
- filename: getyourjob-pro-users-api-openapi.yml
  format: yaml
  label: GetYourJob Users API
  slug: getyourjob-pro-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getyourjob-pro/openapi/getyourjob-pro-users-api-openapi.yml
- filename: getyourjob-pro-webhooks-api-openapi.yml
  format: yaml
  label: GetYourJob Webhooks API
  slug: getyourjob-pro-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getyourjob-pro/openapi/getyourjob-pro-webhooks-api-openapi.yml
consequence_counts:
  read: 11
  safety-critical: 1
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: GetYourJob Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/v1/api-keys/{key_id}
operation_count: 25
overview: 'GetYourJob exposes 25 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read, 13 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GetYourJob
provider_slug: getyourjob-pro
slug: getyourjob-pro-agentic-access
source_filename: getyourjob-pro-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/getyourjob-pro-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 25\n  by_action_class:\n    acting: 14\n    connected: 11\n  by_consequence:\n    write: 13\n    read: 11\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/match-offers\n  method: post\n  operationId: match_candidate_v1_match_offers_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/match-candidates\n  method: post\n  operationId: match_candidates_to_offer_v1_match_candidates_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/health\n  method: get\n  operationId: health_check_v1_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/matching-session\n  method: post\n  operationId: get_session_page_v1_matching_session_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/v1/api-keys\n  method: get\n  operationId: list_api_keys_v1_v1_api_keys_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/v1/api-keys\n  method: post\n  operationId: create_api_key_v1_v1_api_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/v1/api-keys/{key_id}\n  method: delete\n  operationId: revoke_api_key_v1_v1_api_keys__key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/v1/usage\n  method: get\n  operationId: get_current_usage_v1_v1_usage_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/v1/usage/history\n  method: get\n  operationId: get_usage_history_v1_v1_usage_history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/v1/internal/users\n  method: post\n  operationId: create_or_sync_user_v1_v1_internal_users_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/v1/internal/users/{user_id}/usage\n  method: get\n  operationId: get_user_usage_v1_v1_internal_users__user_id__usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/v1/internal/users/{user_id}/pay-as-you-go\n  method: patch\n  operationId: toggle_pay_as_you_go_v1_v1_internal_users__user_id__pay_as_you_go_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/v1/internal/users/{user_id}/pay-as-you-go\n  method: get\n  operationId: get_pay_as_you_go_status_v1_v1_internal_users__user_id__pay_as_you_go_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/stripe\n  method: post\n  operationId: handle_stripe_webhook_v1_webhooks_stripe_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/internal/offers/index\n  method: post\n  operationId: index_offers_v1_internal_offers_index_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/internal/offers/index\n  method: delete\n  operationId: remove_offers_v1_internal_offers_index_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/internal/offers/index/info\n  method: get\n \
  \ operationId: index_info_v1_internal_offers_index_info_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/internal/offers/index/rebuild\n  method: post\n  operationId: rebuild_index_v1_internal_offers_index_rebuild_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/internal/model/train\n  method: post\n  operationId: trigger_training_v1_internal_model_train_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/internal/model/status\n  method: get\n  operationId: model_status_v1_internal_model_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/internal/eval/calibration\n  method: get\n  operationId: get_calibration_state_v1_internal_eval_calibration_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/internal/eval/latest\n  method: get\n  operationId: get_latest_eval_reports_v1_internal_eval_latest_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/enrich\n  method: post\n  operationId: enrich_candidate_v1_enrich_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n \
  \     max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/parse-document\n  method: post\n  operationId: parse_document_v1_parse_document_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /\n  method: get\n  operationId: root__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/getyourjob-pro/agentic-access/getyourjob-pro-agentic-access.yml
summary_line: 25 operations · 14 acting · 1 human-in-the-loop
tags:
- IT
- Employment
- Recruiting
- France
- Platform
---
