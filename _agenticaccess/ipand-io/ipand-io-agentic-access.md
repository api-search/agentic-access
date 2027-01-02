---
acting_count: 0
action_class_counts:
  connected: 20
api_specs:
- filename: ipand-io-ai-traffic-google-api-openapi.yml
  format: yaml
  label: iPand AI traffic (Google) API
  slug: ipand-io-ai-traffic-google-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipand-io/openapi/ipand-io-ai-traffic-google-api-openapi.yml
- filename: ipand-io-brands-api-openapi.yml
  format: yaml
  label: iPand Brands API
  slug: ipand-io-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipand-io/openapi/ipand-io-brands-api-openapi.yml
- filename: ipand-io-market-api-openapi.yml
  format: yaml
  label: iPand Market API
  slug: ipand-io-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipand-io/openapi/ipand-io-market-api-openapi.yml
- filename: ipand-io-perception-api-openapi.yml
  format: yaml
  label: iPand Perception API
  slug: ipand-io-perception-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipand-io/openapi/ipand-io-perception-api-openapi.yml
- filename: ipand-io-prompts-api-openapi.yml
  format: yaml
  label: iPand Prompts API
  slug: ipand-io-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipand-io/openapi/ipand-io-prompts-api-openapi.yml
- filename: ipand-io-recommendations-and-tasks-api-openapi.yml
  format: yaml
  label: iPand Recommendations and tasks API
  slug: ipand-io-recommendations-and-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipand-io/openapi/ipand-io-recommendations-and-tasks-api-openapi.yml
- filename: ipand-io-sources-api-openapi.yml
  format: yaml
  label: iPand Sources API
  slug: ipand-io-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipand-io/openapi/ipand-io-sources-api-openapi.yml
- filename: ipand-io-technical-api-openapi.yml
  format: yaml
  label: iPand Technical API
  slug: ipand-io-technical-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipand-io/openapi/ipand-io-technical-api-openapi.yml
- filename: ipand-io-visibility-api-openapi.yml
  format: yaml
  label: iPand Visibility API
  slug: ipand-io-visibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipand-io/openapi/ipand-io-visibility-api-openapi.yml
consequence_counts:
  read: 20
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: iPand Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 20
overview: 'iPand exposes 20 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: iPand
provider_slug: ipand-io
slug: ipand-io-agentic-access
source_filename: ipand-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/ipand-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 20\n  by_consequence:\n    read: 20\n  human_in_the_loop_required: 0\noperations:\n- path: /brands\n  method: get\n  operationId: listBrands\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brandId}/visibility\n  method: get\n  operationId: getVisibility\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brandId}/visibility/daily\n  method: get\n  operationId:\
  \ getVisibilityDaily\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brandId}/market\n  method: get\n  operationId: listMarketActors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brandId}/market/daily\n  method: get\n  operationId: getMarketDaily\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brandId}/prompts\n  method: get\n  operationId: listPrompts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brandId}/prompts/{promptId}\n  method: get\n  operationId: getPrompt\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brandId}/sources\n  method: get\n  operationId: listSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brandId}/perception\n  method: get\n  operationId: getPerception\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brandId}/perception/terms/{termId}\n  method: get\n  operationId: getPerceptionTerm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brandId}/recommendations\n  method: get\n  operationId: listRecommendations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /brands/{brandId}/tasks\n  method: get\n  operationId: listTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brandId}/technical/pages\n  method: get\n  operationId: listTechnicalPages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brandId}/technical/pages/{pageId}\n  method: get\n  operationId: getTechnicalPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brandId}/traffic/ai\n  method: get\n  operationId: getAiTrafficReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brandId}/traffic/ai/daily\n\
  \  method: get\n  operationId: getAiTrafficDaily\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brandId}/traffic/search-console\n  method: get\n  operationId: getSearchConsoleReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brandId}/traffic/opportunities\n  method: get\n  operationId: getTrafficOpportunities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brandId}/traffic/pages\n  method: get\n  operationId: getTrafficPages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{brandId}/traffic/indexing\n  method: get\n  operationId:\
  \ getIndexing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ipand-io/agentic-access/ipand-io-agentic-access.yml
summary_line: 20 operations
tags:
- Company
- AI Visibility
- Generative Engine Optimization
- SEO
- Brand Monitoring
- Analytics
- MCP
---
