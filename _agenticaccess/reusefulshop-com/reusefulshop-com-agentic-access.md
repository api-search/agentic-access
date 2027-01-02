---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 8
api_specs:
- filename: reusefulshop-com-batch-api-openapi.yml
  format: yaml
  label: Reusefulshop Batch API
  slug: reusefulshop-com-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reusefulshop-com/openapi/reusefulshop-com-batch-api-openapi.yml
- filename: reusefulshop-com-deal-api-openapi.yml
  format: yaml
  label: Reusefulshop Deal API
  slug: reusefulshop-com-deal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reusefulshop-com/openapi/reusefulshop-com-deal-api-openapi.yml
- filename: reusefulshop-com-health-api-openapi.yml
  format: yaml
  label: Reusefulshop Health API
  slug: reusefulshop-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reusefulshop-com/openapi/reusefulshop-com-health-api-openapi.yml
- filename: reusefulshop-com-history-api-openapi.yml
  format: yaml
  label: Reusefulshop History API
  slug: reusefulshop-com-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reusefulshop-com/openapi/reusefulshop-com-history-api-openapi.yml
- filename: reusefulshop-com-profit-api-openapi.yml
  format: yaml
  label: Reusefulshop Profit API
  slug: reusefulshop-com-profit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reusefulshop-com/openapi/reusefulshop-com-profit-api-openapi.yml
- filename: reusefulshop-com-sold-api-openapi.yml
  format: yaml
  label: Reusefulshop Sold API
  slug: reusefulshop-com-sold-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reusefulshop-com/openapi/reusefulshop-com-sold-api-openapi.yml
- filename: reusefulshop-com-top-api-openapi.yml
  format: yaml
  label: Reusefulshop Top API
  slug: reusefulshop-com-top-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reusefulshop-com/openapi/reusefulshop-com-top-api-openapi.yml
- filename: reusefulshop-com-trends-api-openapi.yml
  format: yaml
  label: Reusefulshop Trends API
  slug: reusefulshop-com-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reusefulshop-com/openapi/reusefulshop-com-trends-api-openapi.yml
- filename: reusefulshop-com-worth-api-openapi.yml
  format: yaml
  label: Reusefulshop Worth API
  slug: reusefulshop-com-worth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reusefulshop-com/openapi/reusefulshop-com-worth-api-openapi.yml
consequence_counts:
  read: 8
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Reusefulshop Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Reusefulshop exposes 9 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Reusefulshop
provider_slug: reusefulshop-com
slug: reusefulshop-com-agentic-access
source_filename: reusefulshop-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/reusefulshop-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 8\n    acting: 1\n  by_consequence:\n    read: 8\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/worth\n  method: get\n  operationId: getWorth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/deal\n  method: get\n  operationId: checkDeal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/history\n  method: get\n  operationId: getHistory\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/sold\n  method: get\n  operationId: getSoldPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/batch\n  method: post\n  operationId: batchPrices\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/trends\n  method: get\n  operationId: getCategoryTrends\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/top\n  method: get\n  operationId: getTopItems\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/profit\n  method: get\n  operationId: getResaleProfit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/reusefulshop-com/agentic-access/reusefulshop-com-agentic-access.yml
summary_line: 9 operations · 1 acting
tags:
- Price Intelligence
- Second-hand Marketplace
- Valuation
- Developers
- AI Agents
- United Kingdom
---
