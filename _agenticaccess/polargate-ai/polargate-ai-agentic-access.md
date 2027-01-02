---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 9
api_specs:
- filename: polargate-ai-cases-json-api-openapi.yml
  format: yaml
  label: Polargate Cases.json API
  slug: polargate-ai-cases-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polargate-ai/openapi/polargate-ai-cases-json-api-openapi.yml
- filename: polargate-ai-index-json-api-openapi.yml
  format: yaml
  label: Polargate Index.json API
  slug: polargate-ai-index-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polargate-ai/openapi/polargate-ai-index-json-api-openapi.yml
- filename: polargate-ai-industries-json-api-openapi.yml
  format: yaml
  label: Polargate Industries.json API
  slug: polargate-ai-industries-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polargate-ai/openapi/polargate-ai-industries-json-api-openapi.yml
- filename: polargate-ai-insights-json-api-openapi.yml
  format: yaml
  label: Polargate Insights.json API
  slug: polargate-ai-insights-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polargate-ai/openapi/polargate-ai-insights-json-api-openapi.yml
- filename: polargate-ai-locations-json-api-openapi.yml
  format: yaml
  label: Polargate Locations.json API
  slug: polargate-ai-locations-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polargate-ai/openapi/polargate-ai-locations-json-api-openapi.yml
- filename: polargate-ai-mcp-api-openapi.yml
  format: yaml
  label: Polargate MCP API
  slug: polargate-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polargate-ai/openapi/polargate-ai-mcp-api-openapi.yml
- filename: polargate-ai-pages-json-api-openapi.yml
  format: yaml
  label: Polargate Pages.json API
  slug: polargate-ai-pages-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polargate-ai/openapi/polargate-ai-pages-json-api-openapi.yml
- filename: polargate-ai-pricing-json-api-openapi.yml
  format: yaml
  label: Polargate Pricing.json API
  slug: polargate-ai-pricing-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polargate-ai/openapi/polargate-ai-pricing-json-api-openapi.yml
- filename: polargate-ai-products-json-api-openapi.yml
  format: yaml
  label: Polargate Products.json API
  slug: polargate-ai-products-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polargate-ai/openapi/polargate-ai-products-json-api-openapi.yml
- filename: polargate-ai-services-json-api-openapi.yml
  format: yaml
  label: Polargate Services.json API
  slug: polargate-ai-services-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polargate-ai/openapi/polargate-ai-services-json-api-openapi.yml
consequence_counts:
  read: 9
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Polargate Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Polargate exposes 10 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Polargate
provider_slug: polargate-ai
slug: polargate-ai-agentic-access
source_filename: polargate-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/polargate-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 9\n    acting: 1\n  by_consequence:\n    read: 9\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/index.json\n  method: get\n  operationId: getIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/services.json\n  method: get\n  operationId: getServices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pricing.json\n  method:\
  \ get\n  operationId: getPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cases.json\n  method: get\n  operationId: getCases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/industries.json\n  method: get\n  operationId: getIndustries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/insights.json\n  method: get\n  operationId: getInsights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/locations.json\n  method: get\n  operationId: getLocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pages.json\n  method: get\n  operationId: getPages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products.json\n  method: get\n  operationId: getProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/polargate-ai/agentic-access/polargate-ai-agentic-access.yml
summary_line: 10 operations · 1 acting
tags:
- Company
- Software
- Engineering
- Artificial Intelligence
- Automation
---
