---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 14
api_specs:
- filename: hashiq-io-called-it-api-openapi.yml
  format: yaml
  label: HashIQ Called It API
  slug: hashiq-io-called-it-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashiq-io/openapi/hashiq-io-called-it-api-openapi.yml
- filename: hashiq-io-explain-api-openapi.yml
  format: yaml
  label: HashIQ Explain API
  slug: hashiq-io-explain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashiq-io/openapi/hashiq-io-explain-api-openapi.yml
- filename: hashiq-io-lookup-api-openapi.yml
  format: yaml
  label: HashIQ Lookup API
  slug: hashiq-io-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashiq-io/openapi/hashiq-io-lookup-api-openapi.yml
- filename: hashiq-io-mcp-api-openapi.yml
  format: yaml
  label: HashIQ MCP API
  slug: hashiq-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashiq-io/openapi/hashiq-io-mcp-api-openapi.yml
- filename: hashiq-io-me-api-openapi.yml
  format: yaml
  label: HashIQ Me API
  slug: hashiq-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashiq-io/openapi/hashiq-io-me-api-openapi.yml
- filename: hashiq-io-products-api-openapi.yml
  format: yaml
  label: HashIQ Products API
  slug: hashiq-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashiq-io/openapi/hashiq-io-products-api-openapi.yml
- filename: hashiq-io-radar-api-openapi.yml
  format: yaml
  label: HashIQ Radar API
  slug: hashiq-io-radar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashiq-io/openapi/hashiq-io-radar-api-openapi.yml
- filename: hashiq-io-score-api-openapi.yml
  format: yaml
  label: HashIQ Score API
  slug: hashiq-io-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashiq-io/openapi/hashiq-io-score-api-openapi.yml
- filename: hashiq-io-shop-api-openapi.yml
  format: yaml
  label: HashIQ Shop API
  slug: hashiq-io-shop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashiq-io/openapi/hashiq-io-shop-api-openapi.yml
- filename: hashiq-io-top-api-openapi.yml
  format: yaml
  label: HashIQ Top API
  slug: hashiq-io-top-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashiq-io/openapi/hashiq-io-top-api-openapi.yml
- filename: hashiq-io-verdict-api-openapi.yml
  format: yaml
  label: HashIQ Verdict API
  slug: hashiq-io-verdict-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashiq-io/openapi/hashiq-io-verdict-api-openapi.yml
- filename: hashiq-io-watchlist-api-openapi.yml
  format: yaml
  label: HashIQ Watchlist API
  slug: hashiq-io-watchlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashiq-io/openapi/hashiq-io-watchlist-api-openapi.yml
consequence_counts:
  read: 14
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: HashIQ Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'HashIQ exposes 16 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: HashIQ
provider_slug: hashiq-io
slug: hashiq-io-agentic-access
source_filename: hashiq-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/hashiq-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 14\n    acting: 2\n  by_consequence:\n    read: 14\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - hashiq\n- path: /v1/radar\n  method: get\n  operationId: getRadar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - hashiq\n- path: /v1/verdict/{entity}\n\
  \  method: get\n  operationId: getVerdictEntity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - hashiq\n- path: /v1/lookup\n  method: get\n  operationId: getLookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - hashiq\n- path: /v1/products/{id}/videos\n  method: get\n  operationId: getProductsIdVideos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - hashiq\n- path: /v1/products/{id}/competitors\n  method: get\n  operationId: getProductsIdCompetitors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - hashiq\n- path: /v1/shop/products/{id}\n\
  \  method: get\n  operationId: getShopProductsId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - hashiq\n- path: /v1/score/{entity}\n  method: get\n  operationId: getScoreEntity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - hashiq\n- path: /v1/explain/{entity}\n  method: get\n  operationId: getExplainEntity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - hashiq\n- path: /v1/products\n  method: get\n  operationId: getProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - hashiq\n- path: /v1/top/{list}\n  method: get\n  operationId:\
  \ getTopList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - hashiq\n- path: /v1/called-it\n  method: get\n  operationId: getCalledIt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - hashiq\n- path: /v1/called-it/{id}/verify\n  method: get\n  operationId: getCalledItIdVerify\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - hashiq\n- path: /v1/watchlist\n  method: get\n  operationId: getWatchlist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - hashiq\n- path: /v1/watchlist\n  method: post\n  operationId: postWatchlist\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - hashiq\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - hashiq\n"
source_yaml_url: https://artifacts.apis.io/hashiq-io/agentic-access/hashiq-io-agentic-access.yml
summary_line: 16 operations · 2 acting
tags:
- Company
- TikTok Shop
- E-Commerce
- Affiliate Marketing
- Product Research
- Creator Economy
- Analytics
- MCP
---
