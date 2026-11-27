---
acting_count: 0
action_class_counts:
  connected: 12
api_specs:
- filename: merchantflow-ai-metrics-api-openapi.yml
  format: yaml
  label: MerchantFlow Metrics API
  slug: merchantflow-ai-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merchantflow-ai/openapi/merchantflow-ai-metrics-api-openapi.yml
- filename: merchantflow-ai-orders-api-openapi.yml
  format: yaml
  label: MerchantFlow Orders API
  slug: merchantflow-ai-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merchantflow-ai/openapi/merchantflow-ai-orders-api-openapi.yml
- filename: merchantflow-ai-products-api-openapi.yml
  format: yaml
  label: MerchantFlow Products API
  slug: merchantflow-ai-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merchantflow-ai/openapi/merchantflow-ai-products-api-openapi.yml
- filename: merchantflow-ai-profitability-api-openapi.yml
  format: yaml
  label: MerchantFlow Profitability API
  slug: merchantflow-ai-profitability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merchantflow-ai/openapi/merchantflow-ai-profitability-api-openapi.yml
- filename: merchantflow-ai-store-api-openapi.yml
  format: yaml
  label: MerchantFlow Store API
  slug: merchantflow-ai-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merchantflow-ai/openapi/merchantflow-ai-store-api-openapi.yml
consequence_counts:
  read: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MerchantFlow Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'MerchantFlow exposes 12 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MerchantFlow
provider_slug: merchantflow-ai
slug: merchantflow-ai-agentic-access
source_filename: merchantflow-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/merchantflow-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 12\n  by_consequence:\n    read: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - store:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stores\n  method: get\n  operationId: listStores\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - store:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metrics/mer\n\
  \  method: get\n  operationId: getMer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - metrics:mer:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metrics/revenue\n  method: get\n  operationId: getRevenueMetric\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - metrics:revenue:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metrics/ad-spend\n  method: get\n  operationId: getAdSpendMetric\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - metrics:ad_spend:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metrics/contribution-profit\n  method: get\n  operationId: getContributionProfit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - metrics:contribution_profit:read\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /orders\n  method: get\n  operationId: listOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - orders:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/{id}\n  method: get\n  operationId: getOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - orders:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products\n  method: get\n  operationId: listProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - products:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/{id}\n  method: get\n  operationId: getProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - products:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /profitability/summary\n  method: get\n  operationId: getProfitabilitySummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - profitability:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profitability/daily\n  method: get\n  operationId: listDailyProfitability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - profitability:read\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/merchantflow-ai/agentic-access/merchantflow-ai-agentic-access.yml
summary_line: 12 operations
tags:
- E-Commerce
- Analytics
- Software-as-a-Service
- Profitability
- Shopify
- WooCommerce
---
