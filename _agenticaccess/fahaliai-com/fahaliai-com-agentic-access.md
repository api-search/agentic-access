---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 20
api_specs:
- filename: fahaliai-com-agent-api-openapi.yml
  format: yaml
  label: Fahali Enterprise Agent API
  slug: fahaliai-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fahaliai-com/openapi/fahaliai-com-agent-api-openapi.yml
- filename: fahaliai-com-alerts-api-openapi.yml
  format: yaml
  label: Fahali Enterprise Alerts API
  slug: fahaliai-com-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fahaliai-com/openapi/fahaliai-com-alerts-api-openapi.yml
- filename: fahaliai-com-billing-api-openapi.yml
  format: yaml
  label: Fahali Enterprise Billing API
  slug: fahaliai-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fahaliai-com/openapi/fahaliai-com-billing-api-openapi.yml
- filename: fahaliai-com-case-studies-api-openapi.yml
  format: yaml
  label: Fahali Enterprise Case Studies API
  slug: fahaliai-com-case-studies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fahaliai-com/openapi/fahaliai-com-case-studies-api-openapi.yml
- filename: fahaliai-com-engines-api-openapi.yml
  format: yaml
  label: Fahali Enterprise Engines API
  slug: fahaliai-com-engines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fahaliai-com/openapi/fahaliai-com-engines-api-openapi.yml
- filename: fahaliai-com-institutional-api-openapi.yml
  format: yaml
  label: Fahali Enterprise Institutional API
  slug: fahaliai-com-institutional-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fahaliai-com/openapi/fahaliai-com-institutional-api-openapi.yml
- filename: fahaliai-com-market-api-openapi.yml
  format: yaml
  label: Fahali Enterprise Market API
  slug: fahaliai-com-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fahaliai-com/openapi/fahaliai-com-market-api-openapi.yml
- filename: fahaliai-com-public-api-openapi.yml
  format: yaml
  label: Fahali Enterprise Public API
  slug: fahaliai-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fahaliai-com/openapi/fahaliai-com-public-api-openapi.yml
- filename: fahaliai-com-track-record-api-openapi.yml
  format: yaml
  label: Fahali Enterprise Track Record API
  slug: fahaliai-com-track-record-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fahaliai-com/openapi/fahaliai-com-track-record-api-openapi.yml
consequence_counts:
  physical: 1
  read: 20
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Fahali Enterprise Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/billing/checkout
operation_count: 21
overview: 'Fahali Enterprise exposes 21 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Fahali Enterprise
provider_slug: fahaliai-com
slug: fahaliai-com-agentic-access
source_filename: fahaliai-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-07'\nmethod: generated\nsource: openapi/fahaliai-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 20\n    acting: 1\n  by_consequence:\n    read: 20\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/market/movers\n  method: get\n  operationId: getMarketMovers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/stats\n  method: get\n  operationId: getPublicStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/institutional/signals\n\
  \  method: get\n  operationId: getInstitutionalSignals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/alerts\n  method: get\n  operationId: getAlerts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/engines/status\n  method: get\n  operationId: getEngineStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/case-studies\n  method: get\n  operationId: getCaseStudies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/track-record/scorecard\n  method: get\n  operationId: getScorecard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/billing/checkout\n  method: post\n  operationId: createCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/verdict\n  method: get\n  operationId: getMarketVerdict\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/portfolio-risk\n  method: get\n  operationId: getPortfolioRisk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/capital-flow\n  method: get\n  operationId: getCapitalFlow\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/microstructure-proxy\n  method: get\n  operationId: getMicrostructureProxy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/unusual-money-movement\n  method: get\n  operationId: getUnusualMoneyMovement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/contagion\n  method: get\n  operationId: getContagionMap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/daily-brief\n  method: get\n  operationId: getDailyBrief\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/market-briefing\n  method: get\n  operationId: getMarketBriefing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/track-record/lead-time\n  method: get\n  operationId: getLeadTime\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/engines/{key}/board\n  method: get\n  operationId: getEngineBoard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/engines/{key}/board/{symbol}\n  method: get\n  operationId: getEngineBoardSymbol\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/engines/fall-warning-8h\n\
  \  method: get\n  operationId: getFallWarnings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/engines/fall-warning-8h/{symbol}\n  method: get\n  operationId: getFallWarningsSymbol\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/fahaliai-com/agentic-access/fahaliai-com-agentic-access.yml
summary_line: 21 operations · 1 acting
tags:
- Company
- Risk Intelligence
- Family Offices
- Portfolio Management
- Market Data
---
