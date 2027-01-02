---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 4
api_specs:
- filename: jetforge-io-health-api-openapi.yml
  format: yaml
  label: JetForge Health API
  slug: jetforge-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jetforge-io/openapi/jetforge-io-health-api-openapi.yml
- filename: jetforge-io-markets-api-openapi.yml
  format: yaml
  label: JetForge Markets API
  slug: jetforge-io-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jetforge-io/openapi/jetforge-io-markets-api-openapi.yml
- filename: jetforge-io-quote-api-openapi.yml
  format: yaml
  label: JetForge Quote API
  slug: jetforge-io-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jetforge-io/openapi/jetforge-io-quote-api-openapi.yml
- filename: jetforge-io-trade-api-openapi.yml
  format: yaml
  label: JetForge Trade API
  slug: jetforge-io-trade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jetforge-io/openapi/jetforge-io-trade-api-openapi.yml
- filename: jetforge-io-wallet-api-openapi.yml
  format: yaml
  label: JetForge Wallet API
  slug: jetforge-io-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jetforge-io/openapi/jetforge-io-wallet-api-openapi.yml
consequence_counts:
  physical: 1
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: JetForge Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /trade/prepare
operation_count: 5
overview: 'JetForge exposes 5 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: JetForge
provider_slug: jetforge-io
slug: jetforge-io-agentic-access
source_filename: jetforge-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/jetforge-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 4\n    acting: 1\n  by_consequence:\n    read: 4\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /markets\n  method: get\n  operationId: listMarkets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quote\n  method: get\n  operationId: getQuote\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trade/prepare\n  method: post\n  operationId: prepareTrade\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wallet/{address}\n  method: get\n  operationId: getWallet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/jetforge-io/agentic-access/jetforge-io-agentic-access.yml
summary_line: 5 operations · 1 acting
tags:
- Company
- Solana
- Blockchain
- Cryptocurrency
- Token Launchpad
- Decentralized Finance
- Market Data
- Trading
- MCP
---
