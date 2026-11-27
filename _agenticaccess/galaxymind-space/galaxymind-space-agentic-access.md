---
acting_count: 0
action_class_counts:
  connected: 10
api_specs:
- filename: galaxymind-space-market-api-openapi.yml
  format: yaml
  label: Galaxy Mind Market API
  slug: galaxymind-space-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/galaxymind-space/openapi/galaxymind-space-market-api-openapi.yml
- filename: galaxymind-space-treasuries-api-openapi.yml
  format: yaml
  label: Galaxy Mind Treasuries API
  slug: galaxymind-space-treasuries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/galaxymind-space/openapi/galaxymind-space-treasuries-api-openapi.yml
consequence_counts:
  read: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Galaxy Mind Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Galaxy Mind exposes 10 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Galaxy Mind
provider_slug: galaxymind-space
slug: galaxymind-space-agentic-access
source_filename: galaxymind-space-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-09'\nmethod: generated\nsource: openapi/galaxymind-space-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 10\n  by_consequence:\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /api/stack\n  method: get\n  operationId: getStackVerdict\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stack/history\n  method: get\n  operationId: getStackHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/treasuries/history\n  method: get\n  operationId:\
  \ getTreasuryHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pulse\n  method: get\n  operationId: getPulseArchive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/float-heartbeat\n  method: get\n  operationId: getFloatHeartbeat\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/heartbeat\n  method: get\n  operationId: getHeartbeat\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/market\n  method: get\n  operationId: getMarketSnapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/treasuries\n  method: get\n  operationId: getTreasuries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/history\n  method: get\n  operationId: getHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/galaxymind-space/agentic-access/galaxymind-space-agentic-access.yml
summary_line: 10 operations
tags:
- Bitcoin
- Treasury
- Directory
- Marketplace
- Open Source
---
