---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 8
api_specs:
- filename: walletlink-social-account-api-openapi.yml
  format: yaml
  label: Starl3xx Labs LLC Account API
  slug: walletlink-social-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walletlink-social/openapi/walletlink-social-account-api-openapi.yml
- filename: walletlink-social-jobs-api-openapi.yml
  format: yaml
  label: Starl3xx Labs LLC Jobs API
  slug: walletlink-social-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walletlink-social/openapi/walletlink-social-jobs-api-openapi.yml
- filename: walletlink-social-lookups-api-openapi.yml
  format: yaml
  label: Starl3xx Labs LLC Lookups API
  slug: walletlink-social-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walletlink-social/openapi/walletlink-social-lookups-api-openapi.yml
- filename: walletlink-social-reverse-lookups-api-openapi.yml
  format: yaml
  label: Starl3xx Labs LLC Reverse lookups API
  slug: walletlink-social-reverse-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/walletlink-social/openapi/walletlink-social-reverse-lookups-api-openapi.yml
consequence_counts:
  read: 8
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Starl3xx Labs LLC Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Starl3xx Labs LLC exposes 9 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Starl3xx Labs LLC
provider_slug: walletlink-social
slug: walletlink-social-agentic-access
source_filename: walletlink-social-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/walletlink-social-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 8\n    acting: 1\n  by_consequence:\n    read: 8\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /wallet/{address}\n  method: get\n  operationId: getWallet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /batch\n  method: post\n  operationId: lookupBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs\n  method: post\n  operationId:\
  \ submitJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs/{id}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /estimate\n  method: post\n  operationId: estimateList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reverse/twitter/{handle}\n  method: get\n  operationId: reverseTwitter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reverse/farcaster/{username}\n  method: get\n  operationId:\
  \ reverseFarcaster\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/walletlink-social/agentic-access/walletlink-social-agentic-access.yml
summary_line: 9 operations · 1 acting
tags:
- Company
- Cryptocurrency
- Identity
- Social
- EVM
---
