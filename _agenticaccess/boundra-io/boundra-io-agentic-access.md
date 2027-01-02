---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 4
api_specs:
- filename: boundra-io-evaluate-api-openapi.yml
  format: yaml
  label: Boundra Evaluate API
  slug: boundra-io-evaluate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boundra-io/openapi/boundra-io-evaluate-api-openapi.yml
- filename: boundra-io-evaluations-api-openapi.yml
  format: yaml
  label: Boundra Evaluations API
  slug: boundra-io-evaluations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boundra-io/openapi/boundra-io-evaluations-api-openapi.yml
- filename: boundra-io-revenue-api-openapi.yml
  format: yaml
  label: Boundra Revenue API
  slug: boundra-io-revenue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boundra-io/openapi/boundra-io-revenue-api-openapi.yml
- filename: boundra-io-verdict-key-api-openapi.yml
  format: yaml
  label: Boundra Verdict Key API
  slug: boundra-io-verdict-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boundra-io/openapi/boundra-io-verdict-key-api-openapi.yml
- filename: boundra-io-well-known-api-openapi.yml
  format: yaml
  label: Boundra .well Known API
  slug: boundra-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boundra-io/openapi/boundra-io-well-known-api-openapi.yml
consequence_counts:
  read: 4
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Boundra Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Boundra exposes 8 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Boundra
provider_slug: boundra-io
slug: boundra-io-agentic-access
source_filename: boundra-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/boundra-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 4\n    acting: 4\n  by_consequence:\n    read: 4\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /.well-known/402index-verify.txt\n  method: get\n  operationId: index402_verify__well_known_402index_verify_txt_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /evaluate/basic\n  method: post\n  operationId: eval_basic_evaluate_basic_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /evaluate/semantic\n  method: post\n  operationId: eval_semantic_evaluate_semantic_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /evaluations/{evaluation_id}/settle\n  method: post\n  operationId: settle_evaluation_evaluations__evaluation_id__settle_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /evaluations/{evaluation_id}/release\n  method:\
  \ post\n  operationId: release_evaluation_evaluations__evaluation_id__release_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /evaluations/{evaluation_id}\n  method: get\n  operationId: get_evaluation_evaluations__evaluation_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /revenue\n  method: get\n  operationId: revenue_revenue_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /verdict-key\n  method: get\n  operationId: verdict_key_verdict_key_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/boundra-io/agentic-access/boundra-io-agentic-access.yml
summary_line: 8 operations · 4 acting
tags:
- Company
- Payments
- AI Agents
- Agentic Payments
- x402
- MCP
- Policy
- Authorization
- Open Source
---
