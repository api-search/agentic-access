---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 2
api_specs:
- filename: sendguard-ai-agent-signup-api-openapi.yml
  format: yaml
  label: SendGuard Agent signup API
  slug: sendguard-ai-agent-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendguard-ai/openapi/sendguard-ai-agent-signup-api-openapi.yml
- filename: sendguard-ai-billing-api-openapi.yml
  format: yaml
  label: SendGuard Billing API
  slug: sendguard-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendguard-ai/openapi/sendguard-ai-billing-api-openapi.yml
- filename: sendguard-ai-preflight-api-openapi.yml
  format: yaml
  label: SendGuard Preflight API
  slug: sendguard-ai-preflight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendguard-ai/openapi/sendguard-ai-preflight-api-openapi.yml
- filename: sendguard-ai-verification-api-openapi.yml
  format: yaml
  label: SendGuard Verification API
  slug: sendguard-ai-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendguard-ai/openapi/sendguard-ai-verification-api-openapi.yml
consequence_counts:
  physical: 4
  read: 2
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SendGuard Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing/topups/auto-recharge
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing/topups/checkout-link
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing/topups/x402/{package_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/preflight/email
operation_count: 9
overview: 'SendGuard exposes 9 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read, 3 write, and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SendGuard
provider_slug: sendguard-ai
slug: sendguard-ai-agentic-access
source_filename: sendguard-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/sendguard-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    acting: 7\n    connected: 2\n  by_consequence:\n    physical: 4\n    write: 3\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/preflight/email\n  method: post\n  operationId: preflightEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/email/verify\n  method: post\n \
  \ operationId: verifyEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/signup\n  method: post\n  operationId: startAgentSignup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/token\n  method: post\n  operationId: pollAgentSignup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/billing/catalog\n  method: get\n  operationId: getPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/topups/checkout-link\n  method: post\n  operationId: createTopUpLink\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/topups/auto-recharge\n  method: post\n  operationId: runAutoRecharge\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/topups/x402/{package_id}\n  method: post\n  operationId: buyTopUpWithX402\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/sendguard-ai/agentic-access/sendguard-ai-agentic-access.yml
summary_line: 9 operations · 7 acting
tags:
- Company
- Artificial Intelligence
- Email
- Pre‑send
- Decisions
---
