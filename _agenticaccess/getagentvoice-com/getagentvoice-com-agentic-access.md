---
acting_count: 15
action_class_counts:
  acting: 15
  connected: 26
api_specs:
- filename: getagentvoice-com-account-api-openapi.yml
  format: yaml
  label: agent-voice Account API
  slug: getagentvoice-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-account-api-openapi.yml
- filename: getagentvoice-com-auth-api-openapi.yml
  format: yaml
  label: agent-voice Auth API
  slug: getagentvoice-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-auth-api-openapi.yml
- filename: getagentvoice-com-billing-api-openapi.yml
  format: yaml
  label: agent-voice Billing API
  slug: getagentvoice-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-billing-api-openapi.yml
- filename: getagentvoice-com-console-api-openapi.yml
  format: yaml
  label: agent-voice Console API
  slug: getagentvoice-com-console-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-console-api-openapi.yml
- filename: getagentvoice-com-healthz-api-openapi.yml
  format: yaml
  label: agent-voice Healthz API
  slug: getagentvoice-com-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-healthz-api-openapi.yml
- filename: getagentvoice-com-jobs-api-openapi.yml
  format: yaml
  label: agent-voice Jobs API
  slug: getagentvoice-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-jobs-api-openapi.yml
- filename: getagentvoice-com-public-api-openapi.yml
  format: yaml
  label: agent-voice Public API
  slug: getagentvoice-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-public-api-openapi.yml
- filename: getagentvoice-com-speech-api-openapi.yml
  format: yaml
  label: agent-voice Speech API
  slug: getagentvoice-com-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-speech-api-openapi.yml
- filename: getagentvoice-com-usage-api-openapi.yml
  format: yaml
  label: agent-voice Usage API
  slug: getagentvoice-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-usage-api-openapi.yml
- filename: getagentvoice-com-voices-api-openapi.yml
  format: yaml
  label: agent-voice Voices API
  slug: getagentvoice-com-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getagentvoice-com/openapi/getagentvoice-com-voices-api-openapi.yml
consequence_counts:
  read: 26
  safety-critical: 1
  write: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: agent-voice Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /console/keys/{key_id}
operation_count: 41
overview: 'agent-voice exposes 41 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 26 read, 14 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: agent-voice
provider_slug: getagentvoice-com
slug: getagentvoice-com-agentic-access
source_filename: getagentvoice-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/getagentvoice-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 41\n  by_action_class:\n    acting: 15\n    connected: 26\n  by_consequence:\n    write: 14\n    read: 26\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/speech\n  method: post\n  operationId: speech_v1_speech_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/audio/speech\n  method: post\n  operationId: audio_speech_v1_audio_speech_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/audio/{name}\n  method: get\n  operationId: get_clip_v1_audio__name__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/files/{token}\n  method: get\n  operationId: get_file_v1_files__token__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs\n  method: post\n  operationId: create_v1_jobs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs\n  method: get\n  operationId: list_api_v1_jobs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{job_id}\n  method: get\n  operationId: get_api_v1_jobs__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{job_id}\n  method: delete\n  operationId: delete_api_v1_jobs__job_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /console/jobs\n  method: get\n  operationId: list_console_console_jobs_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /console/jobs/{job_id}\n  method: get\n  operationId: get_console_console_jobs__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /console/jobs/{job_id}\n  method: delete\n  operationId: delete_console_console_jobs__job_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/voices\n  method: get\n  operationId: list_voices_v1_voices_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /console/playground/token\n\
  \  method: post\n  operationId: playground_token_console_playground_token_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /console/playground/speech\n  method: post\n  operationId: playground_speech_console_playground_speech_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/email/start\n  method: post\n  operationId: email_start_auth_email_start_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/email/verify\n  method: post\n  operationId: email_verify_auth_email_verify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/signout\n  method: post\n  operationId: signout_auth_signout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/github/start\n  method: get\n  operationId: github_start_auth_github_start_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/github/callback\n  method: get\n  operationId: github_callback_auth_github_callback_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/providers\n  method: get\n  operationId: providers_auth_providers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/google/start\n  method: get\n  operationId: google_start_auth_google_start_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/google/callback\n  method: get\n  operationId: google_callback_auth_google_callback_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /console/me\n  method: get\n  operationId: get_me_console_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /console/me\n  method: patch\n  operationId: patch_me_console_me_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /console/keys\n  method: get\n  operationId: list_keys_console_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /console/keys\n  method: post\n  operationId: create_key_console_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /console/keys/{key_id}\n  method: delete\n  operationId: revoke_key_console_keys__key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /console/balance\n  method: get\n  operationId: balance_console_balance_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /console/billing/options\n  method: get\n  operationId: options_console_billing_options_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /console/billing/subscription\n  method: get\n  operationId: get_subscription_console_billing_subscription_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /console/billing/subscription\n  method: post\n  operationId: subscribe_console_billing_subscription_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /console/billing/subscription/cancel\n  method: post\n  operationId: cancel_subscription_console_billing_subscription_cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /console/billing/orders\n  method: get\n  operationId: list_orders_console_billing_orders_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /console/billing/orders/{code}\n  method: get\n  operationId: get_order_console_billing_orders__code__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /console/usage\n  method: get\n  operationId: usage_console_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /console/usage/events\n  method: get\n  operationId: usage_events_console_usage_events_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage/requests/{request_id}\n  method: get\n  operationId: usage_request_v1_usage_requests__request_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/pricing\n  method: get\n  operationId: public_pricing_public_pricing_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/balance\n  method: get\n  operationId: get_balance_v1_balance_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/status\n  method: get\n  operationId: get_status_v1_status_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /healthz\n  method: get\n  operationId: healthz_healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/getagentvoice-com/agentic-access/getagentvoice-com-agentic-access.yml
summary_line: 41 operations · 15 acting · 1 human-in-the-loop
tags:
- Company
- Text-to-Speech
- Voice
- AI Agents
- MCP
- A2A
- Audio
- Vietnamese
---
