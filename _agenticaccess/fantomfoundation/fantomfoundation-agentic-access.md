---
acting_count: 0
action_class_counts:
  connected: 17
api_specs:
- filename: fantomfoundation-account-api-openapi.yml
  format: yaml
  label: Fantomfoundation Account API
  slug: fantomfoundation-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fantomfoundation/openapi/fantomfoundation-account-api-openapi.yml
- filename: fantomfoundation-block-api-openapi.yml
  format: yaml
  label: Fantomfoundation Block API
  slug: fantomfoundation-block-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fantomfoundation/openapi/fantomfoundation-block-api-openapi.yml
- filename: fantomfoundation-delegator-api-openapi.yml
  format: yaml
  label: Fantomfoundation Delegator API
  slug: fantomfoundation-delegator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fantomfoundation/openapi/fantomfoundation-delegator-api-openapi.yml
- filename: fantomfoundation-epoch-api-openapi.yml
  format: yaml
  label: Fantomfoundation Epoch API
  slug: fantomfoundation-epoch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fantomfoundation/openapi/fantomfoundation-epoch-api-openapi.yml
- filename: fantomfoundation-latest-data-api-openapi.yml
  format: yaml
  label: Fantomfoundation latest data API
  slug: fantomfoundation-latest-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fantomfoundation/openapi/fantomfoundation-latest-data-api-openapi.yml
- filename: fantomfoundation-staker-api-openapi.yml
  format: yaml
  label: Fantomfoundation Staker API
  slug: fantomfoundation-staker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fantomfoundation/openapi/fantomfoundation-staker-api-openapi.yml
- filename: fantomfoundation-transaction-api-openapi.yml
  format: yaml
  label: Fantomfoundation Transaction API
  slug: fantomfoundation-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fantomfoundation/openapi/fantomfoundation-transaction-api-openapi.yml
consequence_counts:
  read: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Fantomfoundation Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'Fantomfoundation exposes 17 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Fantomfoundation
provider_slug: fantomfoundation
slug: fantomfoundation-agentic-access
source_filename: fantomfoundation-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: generated\nsource: openapi/fantom-foundation-explorer-api.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 17\n  by_consequence:\n    read: 17\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/get-blocks\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/get-transaction\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/get-block\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/get-account\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/get-transactions\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/get-latest-data\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/epoch/latest\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/delegator/address/{address}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/delegator/staker/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/staker/id/{id}/downtime\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/staker/id/{id}/origination-score\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/staker/id/{id}/poi\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/staker/id/{id}/validation-score\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/staker/id/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/staker/address/{address}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/staker/\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/staker/id/{id}/reward-weights\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/fantomfoundation/agentic-access/fantomfoundation-agentic-access.yml
summary_line: 17 operations
tags:
- Blockchain
- DeFi
- Cryptocurrency
- Open Source
- Ecosystem
---
