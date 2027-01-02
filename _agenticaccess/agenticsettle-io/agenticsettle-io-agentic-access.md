---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 4
api_specs:
- filename: agenticsettle-io-bonus-api-openapi.yml
  format: yaml
  label: AgenticSettle Bonus API
  slug: agenticsettle-io-bonus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenticsettle-io/openapi/agenticsettle-io-bonus-api-openapi.yml
- filename: agenticsettle-io-healthz-api-openapi.yml
  format: yaml
  label: AgenticSettle Healthz API
  slug: agenticsettle-io-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenticsettle-io/openapi/agenticsettle-io-healthz-api-openapi.yml
- filename: agenticsettle-io-history-api-openapi.yml
  format: yaml
  label: AgenticSettle History API
  slug: agenticsettle-io-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenticsettle-io/openapi/agenticsettle-io-history-api-openapi.yml
- filename: agenticsettle-io-public-api-openapi.yml
  format: yaml
  label: AgenticSettle Public API
  slug: agenticsettle-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenticsettle-io/openapi/agenticsettle-io-public-api-openapi.yml
- filename: agenticsettle-io-signup-api-openapi.yml
  format: yaml
  label: AgenticSettle Signup API
  slug: agenticsettle-io-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenticsettle-io/openapi/agenticsettle-io-signup-api-openapi.yml
- filename: agenticsettle-io-verifications-api-openapi.yml
  format: yaml
  label: AgenticSettle Verifications API
  slug: agenticsettle-io-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenticsettle-io/openapi/agenticsettle-io-verifications-api-openapi.yml
- filename: agenticsettle-io-verify-api-openapi.yml
  format: yaml
  label: AgenticSettle Verify API
  slug: agenticsettle-io-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenticsettle-io/openapi/agenticsettle-io-verify-api-openapi.yml
consequence_counts:
  read: 4
  safety-critical: 1
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: AgenticSettle Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v2/history/share
operation_count: 10
overview: 'AgenticSettle exposes 10 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read, 5 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AgenticSettle
provider_slug: agenticsettle-io
slug: agenticsettle-io-agentic-access
source_filename: agenticsettle-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/agenticsettle-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    acting: 6\n    connected: 4\n  by_consequence:\n    write: 5\n    read: 4\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v2/bonus\n  method: post\n  operationId: redeem_verify_bonus_v2_bonus_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/verify\n  method: post\n  operationId: verify_only_v2_verify_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/verifications/{verification_id}\n  method: get\n  operationId: get_verification_v2_verifications__verification_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/signup\n  method: post\n  operationId: signup_v2_signup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/history/share\n  method: post\n  operationId: start_v2_history_share_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/history/share\n  method: delete\n  operationId: stop_v2_history_share_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /public/v1/verify\n  method: post\n  operationId: public_verify_public_v1_verify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /public/v1/verify/{evidence_hash}\n  method: get\n  operationId: public_verify_by_evidence_hash_public_v1_verify__evidence_hash__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/v1/histories/{share_id}\n  method: get\n  operationId: public_history_public_v1_histories__share_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /healthz\n  method: get\n  operationId: healthz_healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/agenticsettle-io/agentic-access/agenticsettle-io-agentic-access.yml
summary_line: 10 operations · 6 acting · 1 human-in-the-loop
tags:
- Company
- AI Agents
- Verification
- Agentic Payments
- MCP
- LLM Evaluation
- Fact Checking
- x402
---
