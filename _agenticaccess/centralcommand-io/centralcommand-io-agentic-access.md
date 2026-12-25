---
acting_count: 26
action_class_counts:
  acting: 26
api_specs:
- filename: centralcommand-io-ai-api-openapi.yml
  format: yaml
  label: Central Command AI API
  slug: centralcommand-io-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/centralcommand-io/openapi/centralcommand-io-ai-api-openapi.yml
- filename: centralcommand-io-execution-api-openapi.yml
  format: yaml
  label: Central Command Execution API
  slug: centralcommand-io-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/centralcommand-io/openapi/centralcommand-io-execution-api-openapi.yml
- filename: centralcommand-io-market-data-api-openapi.yml
  format: yaml
  label: Central Command Market Data API
  slug: centralcommand-io-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/centralcommand-io/openapi/centralcommand-io-market-data-api-openapi.yml
- filename: centralcommand-io-signals-api-openapi.yml
  format: yaml
  label: Central Command Signals API
  slug: centralcommand-io-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/centralcommand-io/openapi/centralcommand-io-signals-api-openapi.yml
- filename: centralcommand-io-strategy-api-openapi.yml
  format: yaml
  label: Central Command Strategy API
  slug: centralcommand-io-strategy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/centralcommand-io/openapi/centralcommand-io-strategy-api-openapi.yml
- filename: centralcommand-io-web3-api-openapi.yml
  format: yaml
  label: Central Command Web3 API
  slug: centralcommand-io-web3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/centralcommand-io/openapi/centralcommand-io-web3-api-openapi.yml
consequence_counts:
  physical: 2
  write: 24
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Central Command Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /trade-builder
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /twap-executor
operation_count: 26
overview: 'Central Command exposes 26 API operations that an AI agent could call, of which 26 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 write and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Central Command
provider_slug: centralcommand-io
slug: centralcommand-io-agentic-access
source_filename: centralcommand-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/centralcommand-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    acting: 26\n  by_consequence:\n    write: 24\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /indicator-generator\n  method: post\n  operationId: indicator-generator\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /squirrel-chat\n  method: post\n  operationId: squirrel-chat\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openclaw-chat\n  method: post\n  operationId: openclaw-chat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /trade-builder\n  method: post\n  operationId: trade-builder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /blofin-public\n\
  \  method: post\n  operationId: blofin-public\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /twap-executor\n  method: post\n  operationId: twap-executor\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /coinglass-data\n  method: post\n  operationId: coinglass-data\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /open-interest\n  method: post\n  operationId: open-interest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /market-news\n  method: post\n  operationId: market-news\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /etf-flows\n  method: post\n  operationId: etf-flows\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cme-gap\n  method: post\n  operationId: cme-gap\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fear-greed\n  method: post\n  operationId: fear-greed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /economic-calendar\n  method: post\n  operationId: economic-calendar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ma-fetch\n  method: post\n  operationId: ma-fetch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /asset-scanner\n  method: post\n  operationId: asset-scanner\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /funding-rates\n  method: post\n  operationId: funding-rates\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /traditional-markets\n  method: post\n  operationId: traditional-markets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /external-signal\n  method: post\n  operationId: external-signal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /central-signal\n  method: post\n  operationId: central-signal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /strategy-backtest\n  method: post\n  operationId: strategy-backtest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auto-fetch-market-data\n  method: post\n  operationId: auto-fetch-market-data\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /strategy-data-parser\n  method: post\n  operationId: strategy-data-parser\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data-tools\n  method: post\n  operationId: data-tools\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wallet-browser-proxy\n  method: post\n  operationId: wallet-browser-proxy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /solana-rpc\n\
  \  method: post\n  operationId: solana-rpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent-strategy\n  method: post\n  operationId: agent-strategy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/centralcommand-io/agentic-access/centralcommand-io-agentic-access.yml
summary_line: 26 operations · 26 acting
tags:
- Company
- Cryptocurrency
- Trading
- AI Agents
- MCP
- Market Data
- x402
---
