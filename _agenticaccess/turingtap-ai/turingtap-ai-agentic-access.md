---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 7
api_specs:
- filename: turingtap-ai-billing-api-openapi.yml
  format: yaml
  label: TuringTap Billing API
  slug: turingtap-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turingtap-ai/openapi/turingtap-ai-billing-api-openapi.yml
- filename: turingtap-ai-handoffs-api-openapi.yml
  format: yaml
  label: TuringTap Handoffs API
  slug: turingtap-ai-handoffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turingtap-ai/openapi/turingtap-ai-handoffs-api-openapi.yml
- filename: turingtap-ai-health-api-openapi.yml
  format: yaml
  label: TuringTap Health API
  slug: turingtap-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turingtap-ai/openapi/turingtap-ai-health-api-openapi.yml
- filename: turingtap-ai-keys-api-openapi.yml
  format: yaml
  label: TuringTap Keys API
  slug: turingtap-ai-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turingtap-ai/openapi/turingtap-ai-keys-api-openapi.yml
- filename: turingtap-ai-me-api-openapi.yml
  format: yaml
  label: TuringTap Me API
  slug: turingtap-ai-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turingtap-ai/openapi/turingtap-ai-me-api-openapi.yml
- filename: turingtap-ai-push-api-openapi.yml
  format: yaml
  label: TuringTap Push API
  slug: turingtap-ai-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turingtap-ai/openapi/turingtap-ai-push-api-openapi.yml
- filename: turingtap-ai-sessions-api-openapi.yml
  format: yaml
  label: TuringTap Sessions API
  slug: turingtap-ai-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turingtap-ai/openapi/turingtap-ai-sessions-api-openapi.yml
- filename: turingtap-ai-settings-api-openapi.yml
  format: yaml
  label: TuringTap Settings API
  slug: turingtap-ai-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turingtap-ai/openapi/turingtap-ai-settings-api-openapi.yml
- filename: turingtap-ai-stripe-api-openapi.yml
  format: yaml
  label: TuringTap Stripe API
  slug: turingtap-ai-stripe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turingtap-ai/openapi/turingtap-ai-stripe-api-openapi.yml
- filename: turingtap-ai-tos-api-openapi.yml
  format: yaml
  label: TuringTap Tos API
  slug: turingtap-ai-tos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turingtap-ai/openapi/turingtap-ai-tos-api-openapi.yml
consequence_counts:
  physical: 1
  read: 7
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TuringTap Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /billing/checkout
operation_count: 19
overview: 'TuringTap exposes 19 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read, 11 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TuringTap
provider_slug: turingtap-ai
slug: turingtap-ai-agentic-access
source_filename: turingtap-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/turingtap-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 7\n    acting: 12\n  by_consequence:\n    read: 7\n    write: 11\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: healthz_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tos/status\n  method: get\n  operationId: tos_status_tos_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tos/accept\n\
  \  method: post\n  operationId: tos_accept_tos_accept_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me\n  method: get\n  operationId: me_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /settings/lan\n  method: patch\n  operationId: set_lan_settings_lan_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sessions\n  method: get\n  operationId: list_sessions_sessions_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sessions\n  method: post\n  operationId: create_session_sessions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sessions/{sid}\n  method: delete\n  operationId: delete_session_sessions__sid__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /keys\n  method: get\n  operationId: list_keys_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /keys\n  method: post\n  operationId: create_key_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /keys/{sha}\n  method: delete\n  operationId: delete_key_keys__sha__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /handoffs\n  method: post\n  operationId: create_handoff_handoffs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /handoffs\n  method: get\n  operationId: list_handoffs_handoffs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /handoffs/{hid}\n  method: get\n  operationId: get_handoff_handoffs__hid__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /handoffs/{hid}/dismiss\n  method: post\n  operationId: dismiss_handoff_handoffs__hid__dismiss_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /push\n  method: post\n  operationId:\
  \ push_push_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/checkout\n  method: post\n  operationId: billing_checkout_billing_checkout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/portal\n  method: post\n  operationId: billing_portal_billing_portal_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stripe/webhook\n  method: post\n  operationId: stripe_webhook_stripe_webhook_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/turingtap-ai/agentic-access/turingtap-ai-agentic-access.yml
summary_line: 19 operations · 12 acting
tags:
- Artificial Intelligence
- Proxy
- Traffic
- Human-in-the-loop
- MITM
---
