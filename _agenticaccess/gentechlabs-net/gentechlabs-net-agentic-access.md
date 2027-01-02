---
acting_count: 0
action_class_counts:
  connected: 17
api_specs:
- filename: gentechlabs-net-gentech-labs-x402-gateway-api-openapi.yml
  format: yaml
  label: GenTech Labs GenTech Labs X402 Gateway API
  slug: gentechlabs-net-gentech-labs-x402-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gentechlabs-net/openapi/gentechlabs-net-gentech-labs-x402-gateway-api-openapi.yml
- filename: gentechlabs-net-health-api-openapi.yml
  format: yaml
  label: GenTech Labs Health API
  slug: gentechlabs-net-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gentechlabs-net/openapi/gentechlabs-net-health-api-openapi.yml
- filename: gentechlabs-net-openapi-json-api-openapi.yml
  format: yaml
  label: GenTech Labs Openapi.json API
  slug: gentechlabs-net-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gentechlabs-net/openapi/gentechlabs-net-openapi-json-api-openapi.yml
- filename: gentechlabs-net-paid-api-openapi.yml
  format: yaml
  label: GenTech Labs Paid API
  slug: gentechlabs-net-paid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gentechlabs-net/openapi/gentechlabs-net-paid-api-openapi.yml
- filename: gentechlabs-net-status-api-openapi.yml
  format: yaml
  label: GenTech Labs Status API
  slug: gentechlabs-net-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gentechlabs-net/openapi/gentechlabs-net-status-api-openapi.yml
- filename: gentechlabs-net-well-known-api-openapi.yml
  format: yaml
  label: GenTech Labs .well Known API
  slug: gentechlabs-net-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gentechlabs-net/openapi/gentechlabs-net-well-known-api-openapi.yml
consequence_counts:
  read: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: GenTech Labs Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'GenTech Labs exposes 17 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GenTech Labs
provider_slug: gentechlabs-net
slug: gentechlabs-net-agentic-access
source_filename: gentechlabs-net-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-09'\nmethod: generated\nsource: openapi/gentechlabs-net-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 17\n  by_consequence:\n    read: 17\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/x402\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/x402-bazaar\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent-card.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/defender/classify/43114/0x8e53ad52980478794bb5b459b7cbdd836975e4cb\n  method: get\n  operationId: treasury_defender_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/defi/lp/0x7ebff188f2Eba16518C02864589b1403a5d1296a\n  method: get\n  operationId: defi_lp_analytics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/wallet/portfolio/0x7ebff188f2Eba16518C02864589b1403a5d1296a\n  method: get\n  operationId: wallet_analysis_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/search\n  method: get\n  operationId: agent_discovery_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/market/price/ETH\n  method: get\n  operationId: market_intelligence_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n   \
  \ subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/security/score/EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v\n  method: get\n  operationId: token_security_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/security/score/0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913\n  method: get\n  operationId: token_security_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lineage/guard\n  method: get\n  operationId: lineage_guard_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/nft/search\n  method: get\n  operationId: nft_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/gas/gas\n  method: get\n  operationId: gas_oracle_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/gentechlabs-net/agentic-access/gentechlabs-net-agentic-access.yml
summary_line: 17 operations
tags:
- Agent Economy
- Blockchain
- Payments
- USDC
- Identity
---
