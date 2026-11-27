---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 27
api_specs:
- filename: north7-ai-account-api-openapi.yml
  format: yaml
  label: NORTH7 GmbH Account API
  slug: north7-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/north7-ai/openapi/north7-ai-account-api-openapi.yml
- filename: north7-ai-admin-api-openapi.yml
  format: yaml
  label: NORTH7 GmbH Admin API
  slug: north7-ai-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/north7-ai/openapi/north7-ai-admin-api-openapi.yml
- filename: north7-ai-agent-native-api-openapi.yml
  format: yaml
  label: NORTH7 GmbH Agent Native API
  slug: north7-ai-agent-native-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/north7-ai/openapi/north7-ai-agent-native-api-openapi.yml
- filename: north7-ai-analysis-api-openapi.yml
  format: yaml
  label: NORTH7 GmbH Analysis API
  slug: north7-ai-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/north7-ai/openapi/north7-ai-analysis-api-openapi.yml
- filename: north7-ai-checkout-api-openapi.yml
  format: yaml
  label: NORTH7 GmbH Checkout API
  slug: north7-ai-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/north7-ai/openapi/north7-ai-checkout-api-openapi.yml
- filename: north7-ai-free-api-openapi.yml
  format: yaml
  label: NORTH7 GmbH Free API
  slug: north7-ai-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/north7-ai/openapi/north7-ai-free-api-openapi.yml
- filename: north7-ai-intelligence-api-openapi.yml
  format: yaml
  label: NORTH7 GmbH Intelligence API
  slug: north7-ai-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/north7-ai/openapi/north7-ai-intelligence-api-openapi.yml
- filename: north7-ai-market-api-openapi.yml
  format: yaml
  label: NORTH7 GmbH Market API
  slug: north7-ai-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/north7-ai/openapi/north7-ai-market-api-openapi.yml
- filename: north7-ai-portfolio-api-openapi.yml
  format: yaml
  label: NORTH7 GmbH Portfolio API
  slug: north7-ai-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/north7-ai/openapi/north7-ai-portfolio-api-openapi.yml
- filename: north7-ai-signals-api-openapi.yml
  format: yaml
  label: NORTH7 GmbH Signals API
  slug: north7-ai-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/north7-ai/openapi/north7-ai-signals-api-openapi.yml
- filename: north7-ai-supply-chain-api-openapi.yml
  format: yaml
  label: NORTH7 GmbH Supply Chain API
  slug: north7-ai-supply-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/north7-ai/openapi/north7-ai-supply-chain-api-openapi.yml
consequence_counts:
  physical: 2
  read: 27
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: NORTH7 GmbH Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/checkout/capture
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/checkout/create
operation_count: 32
overview: 'NORTH7 GmbH exposes 32 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 27 read, 3 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: NORTH7 GmbH
provider_slug: north7-ai
slug: north7-ai-agentic-access
source_filename: north7-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/north7-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 32\n  by_action_class:\n    connected: 27\n    acting: 5\n  by_consequence:\n    read: 27\n    write: 3\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/risk\n  method: get\n  operationId: getRiskIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/regime\n  method: get\n  operationId: getMarketRegime\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health\n  method: get\n\
  \  operationId: getHealthStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/latest\n  method: get\n  operationId: getTradingSignals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/alpha\n  method: get\n  operationId: getAlphaSignals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/prices\n  method: get\n  operationId: getAssetPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/prices/history\n  method: get\n  operationId: getPriceHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/analysis/{ticker}\n  method: get\n  operationId: getStockAnalysis\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/portfolio/model\n  method: get\n  operationId: getModelPortfolio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/intelligence/briefing\n  method: get\n  operationId: getIntelligenceBriefing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sector-radar\n  method: get\n  operationId: getSectorRadar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/commodities\n  method: get\n  operationId:\
  \ getCommoditySignals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/commodities/{symbol}\n  method: get\n  operationId: getCommodityDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/relationships\n  method: get\n  operationId: getRelationships\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/feedback\n  method: post\n  operationId: postFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/supply-chain/risk\n  method:\
  \ get\n  operationId: getSupplyChainRisk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events\n  method: get\n  operationId: getEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent-context\n  method: get\n  operationId: getAgentContext\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/impact\n  method: get\n  operationId: getImpact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/supply-chain/alerts\n  method: get\n  operationId: getSupplyChainAlerts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/freight-rates\n  method: get\n  operationId: getFreightRates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/intraday\n  method: get\n  operationId: getIntradayScanner\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account\n  method: get\n  operationId: getAccountInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/checkout/create\n  method: post\n  operationId: createCheckoutOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/checkout/capture\n  method: post\n  operationId: captureCheckoutOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/checkout/tiers\n  method: get\n  operationId: getCheckoutTiers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/checkout/free\n  method: post\n  operationId: getFreeApiKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/keys\n  method:\
  \ post\n  operationId: adminCreateKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/keys\n  method: get\n  operationId: adminListKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/credits\n  method: post\n  operationId: adminAddCredits\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/usage\n  method: get\n  operationId: adminUsageLog\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/\n  method: get\n  operationId: getApiOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/north7-ai/agentic-access/north7-ai-agentic-access.yml
summary_line: 32 operations · 5 acting
tags:
- Artificial Intelligence
- Finance
- Market Intelligence
- Data Aggregation
- Automation
---
