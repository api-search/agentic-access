---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 8
api_specs:
- filename: simcloud-co-za-airtime-api-openapi.yml
  format: yaml
  label: SIMcloud Airtime API
  slug: simcloud-co-za-airtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simcloud-co-za/openapi/simcloud-co-za-airtime-api-openapi.yml
- filename: simcloud-co-za-balance-api-openapi.yml
  format: yaml
  label: SIMcloud Balance API
  slug: simcloud-co-za-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simcloud-co-za/openapi/simcloud-co-za-balance-api-openapi.yml
- filename: simcloud-co-za-data-api-openapi.yml
  format: yaml
  label: SIMcloud Data API
  slug: simcloud-co-za-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simcloud-co-za/openapi/simcloud-co-za-data-api-openapi.yml
- filename: simcloud-co-za-electricity-api-openapi.yml
  format: yaml
  label: SIMcloud Electricity API
  slug: simcloud-co-za-electricity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simcloud-co-za/openapi/simcloud-co-za-electricity-api-openapi.yml
- filename: simcloud-co-za-network-lookup-api-openapi.yml
  format: yaml
  label: SIMcloud Network Lookup API
  slug: simcloud-co-za-network-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simcloud-co-za/openapi/simcloud-co-za-network-lookup-api-openapi.yml
- filename: simcloud-co-za-registration-api-openapi.yml
  format: yaml
  label: SIMcloud Registration API
  slug: simcloud-co-za-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simcloud-co-za/openapi/simcloud-co-za-registration-api-openapi.yml
- filename: simcloud-co-za-sms-api-openapi.yml
  format: yaml
  label: SIMcloud SMS API
  slug: simcloud-co-za-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simcloud-co-za/openapi/simcloud-co-za-sms-api-openapi.yml
- filename: simcloud-co-za-transaction-history-api-openapi.yml
  format: yaml
  label: SIMcloud Transaction History API
  slug: simcloud-co-za-transaction-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simcloud-co-za/openapi/simcloud-co-za-transaction-history-api-openapi.yml
- filename: simcloud-co-za-vas-api-openapi.yml
  format: yaml
  label: SIMcloud VAS API
  slug: simcloud-co-za-vas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simcloud-co-za/openapi/simcloud-co-za-vas-api-openapi.yml
consequence_counts:
  physical: 5
  read: 8
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SIMcloud Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/airtime.php
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/data.php
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/electricity.php
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/sms.php
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/vas.php
operation_count: 14
overview: 'SIMcloud exposes 14 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 1 write, and 5 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SIMcloud
provider_slug: simcloud-co-za
slug: simcloud-co-za-agentic-access
source_filename: simcloud-co-za-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/simcloud-co-za-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    acting: 6\n    connected: 8\n  by_consequence:\n    write: 1\n    physical: 5\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /api/register.php\n  method: post\n  operationId: registerSimcloudUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/sms.php\n  method: post\n  operationId: sendSms\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/sms.php\n  method: get\n  operationId: getSmsStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/airtime.php\n  method: post\n  operationId: createAirtimeOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/airtime.php\n  method: get\n  operationId: getAirtimeOrder\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/data.php\n  method: post\n  operationId: createDataOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/data.php\n  method: get\n  operationId: getDataOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/vas.php\n  method: get\n  operationId: getVas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/vas.php\n  method: post\n  operationId:\
  \ createVasOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/electricity.php\n  method: post\n  operationId: createElectricityOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/electricity.php\n  method: get\n  operationId: getElectricityOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/transactions.php\n  method: get\n  operationId: getTransactionHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/balance.php\n  method: get\n  operationId: getWalletBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/network.php\n  method: get\n  operationId: lookupNetwork\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/simcloud-co-za/agentic-access/simcloud-co-za-agentic-access.yml
summary_line: 14 operations · 6 acting
tags:
- Telecommunications
- South Africa
- Bulk Recharge
- Payments
---
