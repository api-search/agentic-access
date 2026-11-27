---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 20
api_specs:
- filename: alpinedataworks-com-account-api-openapi.yml
  format: yaml
  label: AlpineDataWorks.AI Account API
  slug: alpinedataworks-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alpinedataworks-com/openapi/alpinedataworks-com-account-api-openapi.yml
- filename: alpinedataworks-com-billing-api-openapi.yml
  format: yaml
  label: AlpineDataWorks.AI Billing API
  slug: alpinedataworks-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alpinedataworks-com/openapi/alpinedataworks-com-billing-api-openapi.yml
- filename: alpinedataworks-com-catalog-api-openapi.yml
  format: yaml
  label: AlpineDataWorks.AI Catalog API
  slug: alpinedataworks-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alpinedataworks-com/openapi/alpinedataworks-com-catalog-api-openapi.yml
- filename: alpinedataworks-com-mcp-api-openapi.yml
  format: yaml
  label: AlpineDataWorks.AI MCP API
  slug: alpinedataworks-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alpinedataworks-com/openapi/alpinedataworks-com-mcp-api-openapi.yml
- filename: alpinedataworks-com-products-api-openapi.yml
  format: yaml
  label: AlpineDataWorks.AI Products API
  slug: alpinedataworks-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alpinedataworks-com/openapi/alpinedataworks-com-products-api-openapi.yml
- filename: alpinedataworks-com-public-api-openapi.yml
  format: yaml
  label: AlpineDataWorks.AI Public API
  slug: alpinedataworks-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alpinedataworks-com/openapi/alpinedataworks-com-public-api-openapi.yml
consequence_counts:
  physical: 2
  read: 20
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: AlpineDataWorks.AI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing/credits/checkout
operation_count: 23
overview: 'AlpineDataWorks.AI exposes 23 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read, 1 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AlpineDataWorks.AI
provider_slug: alpinedataworks-com
slug: alpinedataworks-com-agentic-access
source_filename: alpinedataworks-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/alpinedataworks-com-account-api-openapi.yml, openapi/alpinedataworks-com-billing-api-openapi.yml,\n  openapi/alpinedataworks-com-catalog-api-openapi.yml, openapi/alpinedataworks-com-mcp-api-openapi.yml,\n  openapi/alpinedataworks-com-products-api-openapi.yml, openapi/alpinedataworks-com-public-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 20\n    acting: 3\n  by_consequence:\n    read: 20\n    physical: 2\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/account/me\n  method: get\n  operationId: getAccountMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/usage\n  method: get\n  operationId: getAccountUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/credits\n  method: get\n  operationId: getAccountCredits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/status\n  method: get\n  operationId: getBillingStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/checkout\n  method: post\n  operationId: createBillingCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/credits/checkout\n  method: post\n  operationId: createCreditCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/portal\n  method: get\n  operationId: getBillingPortal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog\n  method: get\n  operationId: getCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/validation\n\
  \  method: get\n  operationId: getValidation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcpRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/geohealth/{zip}\n  method: get\n  operationId: getGeoHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/intelligence/bundle\n  method: post\n  operationId: getIntelligenceBundle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/products\n  method:\
  \ get\n  operationId: listProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/products/{id}\n  method: get\n  operationId: getProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/intelligence/{id}\n  method: get\n  operationId: getIntelligence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/products/batch\n  method: post\n  operationId: batchProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/products/{id}/drivers\n  method: get\n  operationId: getDrivers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/products/{id}/history\n  method: get\n  operationId: getHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources/health\n  method: get\n  operationId: getSourcesHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/schemas\n  method: get\n  operationId: getSchemas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/validate\n  method: post\n  operationId: validateIOM\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: getOpenAPI\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/alpinedataworks-com/agentic-access/alpinedataworks-com-agentic-access.yml
summary_line: 23 operations · 3 acting
tags:
- Data
- Artificial Intelligence
- Intelligence
- Analytics
- Open Data
---
