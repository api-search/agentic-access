---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 18
api_specs:
- filename: rbxinvest-com-articles-api-openapi.yml
  format: yaml
  label: RBX Invest Articles API
  slug: rbxinvest-com-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rbxinvest-com/openapi/rbxinvest-com-articles-api-openapi.yml
- filename: rbxinvest-com-creators-api-openapi.yml
  format: yaml
  label: RBX Invest Creators API
  slug: rbxinvest-com-creators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rbxinvest-com/openapi/rbxinvest-com-creators-api-openapi.yml
- filename: rbxinvest-com-discovery-api-openapi.yml
  format: yaml
  label: RBX Invest Discovery API
  slug: rbxinvest-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rbxinvest-com/openapi/rbxinvest-com-discovery-api-openapi.yml
- filename: rbxinvest-com-items-api-openapi.yml
  format: yaml
  label: RBX Invest Items API
  slug: rbxinvest-com-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rbxinvest-com/openapi/rbxinvest-com-items-api-openapi.yml
- filename: rbxinvest-com-mcp-api-openapi.yml
  format: yaml
  label: RBX Invest MCP API
  slug: rbxinvest-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rbxinvest-com/openapi/rbxinvest-com-mcp-api-openapi.yml
- filename: rbxinvest-com-pages-api-openapi.yml
  format: yaml
  label: RBX Invest Pages API
  slug: rbxinvest-com-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rbxinvest-com/openapi/rbxinvest-com-pages-api-openapi.yml
- filename: rbxinvest-com-players-api-openapi.yml
  format: yaml
  label: RBX Invest Players API
  slug: rbxinvest-com-players-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rbxinvest-com/openapi/rbxinvest-com-players-api-openapi.yml
consequence_counts:
  read: 18
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: RBX Invest Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 19
overview: 'RBX Invest exposes 19 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: RBX Invest
provider_slug: rbxinvest-com
slug: rbxinvest-com-agentic-access
source_filename: rbxinvest-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/rbxinvest-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 18\n    acting: 1\n  by_consequence:\n    read: 18\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /item/{assetId}.md\n  method: get\n  operationId: getItemMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /item/{assetId}.md\n  method: head\n  operationId: headItemMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /item/{assetId}\n\
  \  method: get\n  operationId: getItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /creator/{creatorId}.md\n  method: get\n  operationId: getCreatorMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /creator/{creatorId}.md\n  method: head\n  operationId: headCreatorMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /creator/{creatorId}\n  method: get\n  operationId: getCreator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /player/{userId}.md\n  method: get\n  operationId: getPlayerMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /player/{userId}.md\n  method: head\n  operationId: headPlayerMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /player/{userId}\n  method: get\n  operationId: getPlayer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /articles/{slug}.md\n  method: get\n  operationId: getArticleMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /articles/{slug}.md\n  method: head\n  operationId: headArticleMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /articles/{slug}\n \
  \ method: get\n  operationId: getArticle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{page}.md\n  method: get\n  operationId: getPageMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: getLlmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms-full.txt\n  method: get\n  operationId: getLlmsFullTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog.json\n  method: get\n  operationId: getCatalogJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /feed.xml\n  method: get\n  operationId: getFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/api-catalog\n  method: get\n  operationId: getApiCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/rbxinvest-com/agentic-access/rbxinvest-com-agentic-access.yml
summary_line: 19 operations · 1 acting
tags:
- Roblox
- Collectibles
- Portfolio
- Market Data
- Trading Tools
---
