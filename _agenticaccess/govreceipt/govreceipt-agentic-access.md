---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 4
api_specs:
- filename: govreceipt-answers-api-openapi.yml
  format: yaml
  label: GovReceipt Answers API
  slug: govreceipt-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govreceipt/openapi/govreceipt-answers-api-openapi.yml
- filename: govreceipt-catalog-api-openapi.yml
  format: yaml
  label: GovReceipt Catalog API
  slug: govreceipt-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govreceipt/openapi/govreceipt-catalog-api-openapi.yml
- filename: govreceipt-interest-api-openapi.yml
  format: yaml
  label: GovReceipt Interest API
  slug: govreceipt-interest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govreceipt/openapi/govreceipt-interest-api-openapi.yml
- filename: govreceipt-sample-api-openapi.yml
  format: yaml
  label: GovReceipt Sample API
  slug: govreceipt-sample-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govreceipt/openapi/govreceipt-sample-api-openapi.yml
- filename: govreceipt-status-api-openapi.yml
  format: yaml
  label: GovReceipt Status API
  slug: govreceipt-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govreceipt/openapi/govreceipt-status-api-openapi.yml
consequence_counts:
  physical: 1
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: GovReceipt Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/interest
operation_count: 5
overview: 'GovReceipt exposes 5 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GovReceipt
provider_slug: govreceipt
slug: govreceipt-agentic-access
source_filename: govreceipt-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: generated\nsource: openapi/govreceipt-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 4\n    acting: 1\n  by_consequence:\n    read: 4\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/catalog\n  method: get\n  operationId: listVotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sample\n  method: get\n  operationId: readSample\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/status\n  method: get\n  operationId: getStatus\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/interest\n  method: post\n  operationId: recordPurchaseInterest\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/answers/{organization}/{id}\n  method: get\n  operationId: readVote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/govreceipt/agentic-access/govreceipt-agentic-access.yml
summary_line: 5 operations · 1 acting
tags:
- Company
- Governance
- DAO
- ENS
- Web3
- x402
- Agents
---
