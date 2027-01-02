---
acting_count: 15
action_class_counts:
  acting: 15
  connected: 23
api_specs:
- filename: oroboros-design-com-agenten-api-openapi.yml
  format: yaml
  label: Oroboros Design Agenten API
  slug: oroboros-design-com-agenten-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oroboros-design-com/openapi/oroboros-design-com-agenten-api-openapi.yml
- filename: oroboros-design-com-trading-api-openapi.yml
  format: yaml
  label: Oroboros Design Trading API
  slug: oroboros-design-com-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oroboros-design-com/openapi/oroboros-design-com-trading-api-openapi.yml
consequence_counts:
  physical: 12
  read: 23
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Oroboros Design Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /agenten/signal/correlation-matrix
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /agenten/signal/funding-rates
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /agenten/signal/gas-window
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /agenten/signal/historical-gate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /agenten/signal/liquidations
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /agenten/signal/mcp
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /agenten/signal/orderflow-imbalance
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /agenten/signal/reconciliation
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /agenten/signal/regime
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /agenten/signal/registry-metrics
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /agenten/signal/sentiment-gate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /agenten/signal/slippage
operation_count: 38
overview: 'Oroboros Design exposes 38 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read, 3 write, and 12 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Oroboros Design
provider_slug: oroboros-design-com
slug: oroboros-design-com-agentic-access
source_filename: oroboros-design-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/oroboros-design-com-tradesignal-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 38\n  by_action_class:\n    connected: 23\n    acting: 15\n  by_consequence:\n    read: 23\n    physical: 12\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /agenten/signal\n  method: get\n  operationId: signalCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agenten/signal\n  method: post\n  operationId: getSignals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /agenten/signal/validate\n  method: get\n  operationId: validateCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agenten/signal/validate\n  method: post\n  operationId: validateSetup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agenten/signal/historical-gate\n  method: get\n  operationId: historicalGateCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agenten/signal/historical-gate\n  method: post\n  operationId: historicalGate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agenten/signal/validate-batch\n  method: get\n  operationId: validateBatchCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agenten/signal/validate-batch\n  method: post\n  operationId: validateBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agenten/signal/regime\n  method: get\n  operationId: regimeCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agenten/signal/regime\n  method: post\n  operationId: regime\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n \
  \     exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agenten/signal/liquidations\n  method: get\n  operationId: liquidationsCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agenten/signal/liquidations\n  method: post\n  operationId: liquidations\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agenten/signal/funding-rates\n  method: get\n  operationId: fundingRatesCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agenten/signal/funding-rates\n  method: post\n  operationId: fundingRates\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agenten/signal/orderflow-imbalance\n  method: get\n  operationId: orderflowImbalanceCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agenten/signal/orderflow-imbalance\n  method: post\n  operationId: orderflowImbalance\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agenten/signal/correlation-matrix\n  method: get\n  operationId: correlationMatrixCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agenten/signal/correlation-matrix\n  method: post\n  operationId: correlationMatrix\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agenten/signal/slippage\n  method: get\n  operationId: slippageCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /agenten/signal/slippage\n  method: post\n  operationId: slippage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agenten/signal/gas-window\n  method: get\n  operationId: gasWindowCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agenten/signal/gas-window\n  method: post\n  operationId: gasWindow\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agenten/signal/sentiment-gate\n  method: get\n  operationId: sentimentGateCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agenten/signal/sentiment-gate\n  method: post\n  operationId: sentimentGate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agenten/signal/reconciliation\n  method: get\n  operationId: reconciliationCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agenten/signal/reconciliation\n\
  \  method: post\n  operationId: reconciliation\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agenten/signal/registry-metrics\n  method: get\n  operationId: registryMetricsCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agenten/signal/registry-metrics\n  method: post\n  operationId: registryMetrics\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /agenten/signal/enterprise\n  method: get\n  operationId: enterpriseCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agenten/signal/enterprise\n  method: post\n  operationId: buyEnterprise\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agenten/signal/subscription\n  method: get\n  operationId: subscriptionCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agenten/signal/subscription\n  method: post\n  operationId: buySubscription\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agenten/signal/watch\n  method: get\n  operationId: watch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agenten/signal/pack\n  method: post\n  operationId: buySignalPack\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agenten/signal/mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n   \
  \   exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agenten/signal/sample\n  method: get\n  operationId: sampleSignals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agenten/signal/report\n  method: get\n  operationId: signalReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agenten/signal/stats\n  method: get\n  operationId: signalStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/oroboros-design-com/agentic-access/oroboros-design-com-agentic-access.yml
summary_line: 38 operations · 15 acting
tags:
- AI Agents
- A2A
- MCP
- x402
- Agentic Payments
- Cryptocurrency
- Trading Signals
- Prompt Injection
- Web Scraping
- Security
---
