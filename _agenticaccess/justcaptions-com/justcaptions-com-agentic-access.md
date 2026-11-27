---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 8
api_specs:
- filename: justcaptions-com-billing-api-openapi.yml
  format: yaml
  label: Just Captions Billing API
  slug: justcaptions-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justcaptions-com/openapi/justcaptions-com-billing-api-openapi.yml
- filename: justcaptions-com-correct-api-openapi.yml
  format: yaml
  label: Just Captions Correct API
  slug: justcaptions-com-correct-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justcaptions-com/openapi/justcaptions-com-correct-api-openapi.yml
- filename: justcaptions-com-emoji-api-openapi.yml
  format: yaml
  label: Just Captions Emoji API
  slug: justcaptions-com-emoji-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justcaptions-com/openapi/justcaptions-com-emoji-api-openapi.yml
- filename: justcaptions-com-estimate-api-openapi.yml
  format: yaml
  label: Just Captions Estimate API
  slug: justcaptions-com-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justcaptions-com/openapi/justcaptions-com-estimate-api-openapi.yml
- filename: justcaptions-com-fonts-api-openapi.yml
  format: yaml
  label: Just Captions Fonts API
  slug: justcaptions-com-fonts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justcaptions-com/openapi/justcaptions-com-fonts-api-openapi.yml
- filename: justcaptions-com-health-api-openapi.yml
  format: yaml
  label: Just Captions Health API
  slug: justcaptions-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justcaptions-com/openapi/justcaptions-com-health-api-openapi.yml
- filename: justcaptions-com-keys-api-openapi.yml
  format: yaml
  label: Just Captions Keys API
  slug: justcaptions-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justcaptions-com/openapi/justcaptions-com-keys-api-openapi.yml
- filename: justcaptions-com-limits-api-openapi.yml
  format: yaml
  label: Just Captions Limits API
  slug: justcaptions-com-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justcaptions-com/openapi/justcaptions-com-limits-api-openapi.yml
- filename: justcaptions-com-pricing-api-openapi.yml
  format: yaml
  label: Just Captions Pricing API
  slug: justcaptions-com-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justcaptions-com/openapi/justcaptions-com-pricing-api-openapi.yml
- filename: justcaptions-com-signup-api-openapi.yml
  format: yaml
  label: Just Captions Signup API
  slug: justcaptions-com-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justcaptions-com/openapi/justcaptions-com-signup-api-openapi.yml
- filename: justcaptions-com-styles-api-openapi.yml
  format: yaml
  label: Just Captions Styles API
  slug: justcaptions-com-styles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justcaptions-com/openapi/justcaptions-com-styles-api-openapi.yml
- filename: justcaptions-com-transcribe-api-openapi.yml
  format: yaml
  label: Just Captions Transcribe API
  slug: justcaptions-com-transcribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justcaptions-com/openapi/justcaptions-com-transcribe-api-openapi.yml
- filename: justcaptions-com-translate-api-openapi.yml
  format: yaml
  label: Just Captions Translate API
  slug: justcaptions-com-translate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justcaptions-com/openapi/justcaptions-com-translate-api-openapi.yml
- filename: justcaptions-com-usage-api-openapi.yml
  format: yaml
  label: Just Captions Usage API
  slug: justcaptions-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justcaptions-com/openapi/justcaptions-com-usage-api-openapi.yml
consequence_counts:
  physical: 3
  read: 8
  safety-critical: 2
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Just Captions Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /keys/rotate
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /keys/{key_id}/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /billing/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /billing/topup
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /correct
operation_count: 20
overview: 'Just Captions exposes 20 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 7 write, 3 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Just Captions
provider_slug: justcaptions-com
slug: justcaptions-com-agentic-access
source_filename: justcaptions-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/justcaptions-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 8\n    acting: 12\n  by_consequence:\n    read: 8\n    write: 7\n    physical: 3\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /health\n  method: get\n  operationId: get_health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pricing\n  method: get\n  operationId: get_pricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /styles\n\
  \  method: get\n  operationId: get_styles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  operationId: get_usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transcribe\n  method: post\n  operationId: post_transcribe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /correct\n  method: post\n  operationId: post_correct\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /translate\n  method: post\n  operationId: post_translate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /emoji\n  method: post\n  operationId: post_emoji\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /signup\n  method: post\n  operationId: post_signup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /keys/rotate\n  method: post\n  operationId: post_keys_rotate\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /billing/checkout\n  method: post\n  operationId: post_billing_checkout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/portal\n  method: post\n  operationId:\
  \ post_billing_portal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /estimate\n  method: post\n  operationId: estimate_cost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /limits\n  method: post\n  operationId: set_monthly_limit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /keys\n  method: get\n  operationId: list_agent_keys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /keys\n  method: post\n  operationId: create_agent_key\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /keys/{key_id}/revoke\n  method: post\n  operationId: revoke_agent_key\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /fonts\n  method: get\n  operationId: get_fonts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /billing/topup\n  method: post\n  operationId: post_billing_topup\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/transactions\n  method: get\n  operationId: get_billing_transactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/justcaptions-com/agentic-access/justcaptions-com-agentic-access.yml
summary_line: 20 operations · 12 acting · 2 human-in-the-loop
tags:
- Video
- Artificial Intelligence
- Captioning
- Productivity
- Software-as-a-Service
- Company
---
