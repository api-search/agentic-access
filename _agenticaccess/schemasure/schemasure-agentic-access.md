---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 1
api_specs:
- filename: schemasure-health-api-openapi.yml
  format: yaml
  label: SchemaSure Health API
  slug: schemasure-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schemasure/openapi/schemasure-health-api-openapi.yml
- filename: schemasure-image-extraction-x402-v2-api-openapi.yml
  format: yaml
  label: SchemaSure Image extraction · x402 V2 API
  slug: schemasure-image-extraction-x402-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schemasure/openapi/schemasure-image-extraction-x402-v2-api-openapi.yml
- filename: schemasure-legacy-v1-evaluation-api-api-openapi.yml
  format: yaml
  label: SchemaSure Legacy V1 evaluation API
  slug: schemasure-legacy-v1-evaluation-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schemasure/openapi/schemasure-legacy-v1-evaluation-api-api-openapi.yml
- filename: schemasure-primary-x402-v2-api-api-openapi.yml
  format: yaml
  label: SchemaSure Primary x402 V2 API
  slug: schemasure-primary-x402-v2-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schemasure/openapi/schemasure-primary-x402-v2-api-api-openapi.yml
- filename: schemasure-business-time-api-openapi.yml
  format: yaml
  label: SchemaSure Business Time API
  slug: schemasure-business-time-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schemasure/openapi/schemasure-business-time-api-openapi.yml
- filename: schemasure-chain-api-openapi.yml
  format: yaml
  label: SchemaSure Chain API
  slug: schemasure-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schemasure/openapi/schemasure-chain-api-openapi.yml
- filename: schemasure-guard-api-openapi.yml
  format: yaml
  label: SchemaSure Guard API
  slug: schemasure-guard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schemasure/openapi/schemasure-guard-api-openapi.yml
consequence_counts:
  read: 1
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SchemaSure Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'SchemaSure exposes 7 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SchemaSure
provider_slug: schemasure
slug: schemasure-agentic-access
source_filename: schemasure-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-09'\nmethod: generated\nsource: openapi/schemasure-allowance-api-openapi.yml, openapi/schemasure-chainstate-api-openapi.yml,\n  openapi/schemasure-chrono-api-openapi.yml, openapi/schemasure-health-api-openapi.yml, openapi/schemasure-image-extraction-x402-v2-api-openapi.yml,\n  openapi/schemasure-legacy-v1-evaluation-api-api-openapi.yml, openapi/schemasure-primary-x402-v2-api-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    acting: 6\n    connected: 1\n  by_consequence:\n    write: 6\n    read: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/guard/allowance\n  method: post\n  operationId: allowanceguard_v1_guard_allowance\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chain/state\n  method: post\n  operationId: chainstate_v1_chain_state\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/business-time\n  method: post\n  operationId: chronosure_v1_business_time\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId:\
  \ health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/extract-image\n  method: post\n  operationId: extract_image_to_schema\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /extract\n  method: post\n  operationId: extract_to_schema_v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/extract\n  method: post\n  operationId: extract_to_schema\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/schemasure/agentic-access/schemasure-agentic-access.yml
summary_line: 7 operations · 6 acting
tags:
- Structured Data Extraction
- text-to-JSON
- JSON Schema
- Document Parsing
- Data Cleaning
- LLM Tooling
- AI Agents
- x402-micropayments
- Agent-Native
- A2A
- MCP
---
