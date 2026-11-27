---
acting_count: 0
action_class_counts:
  connected: 17
api_specs:
- filename: glowjakt-se-attributes-api-openapi.yml
  format: yaml
  label: Glowjakt Attributes API
  slug: glowjakt-se-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glowjakt-se/openapi/glowjakt-se-attributes-api-openapi.yml
- filename: glowjakt-se-brands-api-openapi.yml
  format: yaml
  label: Glowjakt Brands API
  slug: glowjakt-se-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glowjakt-se/openapi/glowjakt-se-brands-api-openapi.yml
- filename: glowjakt-se-categories-api-openapi.yml
  format: yaml
  label: Glowjakt Categories API
  slug: glowjakt-se-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glowjakt-se/openapi/glowjakt-se-categories-api-openapi.yml
- filename: glowjakt-se-guides-api-openapi.yml
  format: yaml
  label: Glowjakt Guides API
  slug: glowjakt-se-guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glowjakt-se/openapi/glowjakt-se-guides-api-openapi.yml
- filename: glowjakt-se-ingredients-api-openapi.yml
  format: yaml
  label: Glowjakt Ingredients API
  slug: glowjakt-se-ingredients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glowjakt-se/openapi/glowjakt-se-ingredients-api-openapi.yml
- filename: glowjakt-se-products-api-openapi.yml
  format: yaml
  label: Glowjakt Products API
  slug: glowjakt-se-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glowjakt-se/openapi/glowjakt-se-products-api-openapi.yml
- filename: glowjakt-se-stats-api-openapi.yml
  format: yaml
  label: Glowjakt Stats API
  slug: glowjakt-se-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glowjakt-se/openapi/glowjakt-se-stats-api-openapi.yml
- filename: glowjakt-se-themes-api-openapi.yml
  format: yaml
  label: Glowjakt Themes API
  slug: glowjakt-se-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glowjakt-se/openapi/glowjakt-se-themes-api-openapi.yml
consequence_counts:
  read: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Glowjakt Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'Glowjakt exposes 17 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Glowjakt
provider_slug: glowjakt-se
slug: glowjakt-se-agentic-access
source_filename: glowjakt-se-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/glowjakt-se-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 17\n  by_consequence:\n    read: 17\n  human_in_the_loop_required: 0\noperations:\n- path: /api/products\n  method: get\n  operationId: searchProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/products/deals\n  method: get\n  operationId: listDeals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/products/{slug}\n  method: get\n  operationId: getProduct\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/products/{slug}/offers\n  method: get\n  operationId: getProductOffers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/products/{slug}/price-history\n  method: get\n  operationId: getPriceHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/brands\n  method: get\n  operationId: listBrands\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/brands/{slug}\n  method: get\n  operationId: getBrand\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/brands/{slug}/market\n  method: get\n  operationId: getBrandMarket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/categories\n  method: get\n  operationId: listCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/guides\n  method: get\n  operationId: listGuides\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/guides/{slug}\n  method: get\n  operationId: getGuide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ingredients\n  method: get\n  operationId: listIngredientGroups\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ingredients/{slug}\n  method: get\n  operationId: getIngredientGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/attributes\n  method: get\n  operationId: getAttributes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/themes\n  method: get\n  operationId: listThemes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/themes/{slug}\n\
  \  method: get\n  operationId: getTheme\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/glowjakt-se/agentic-access/glowjakt-se-agentic-access.yml
summary_line: 17 operations
tags:
- Makeup
- Hair Care
- Beauty
- Cosmetics
---
