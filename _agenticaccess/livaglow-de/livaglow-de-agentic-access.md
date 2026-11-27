---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 13
api_specs:
- filename: livaglow-de-content-api-openapi.yml
  format: yaml
  label: LivaGlow Content API
  slug: livaglow-de-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livaglow-de/openapi/livaglow-de-content-api-openapi.yml
- filename: livaglow-de-discovery-api-openapi.yml
  format: yaml
  label: LivaGlow Discovery API
  slug: livaglow-de-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livaglow-de/openapi/livaglow-de-discovery-api-openapi.yml
- filename: livaglow-de-feeds-api-openapi.yml
  format: yaml
  label: LivaGlow Feeds API
  slug: livaglow-de-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livaglow-de/openapi/livaglow-de-feeds-api-openapi.yml
- filename: livaglow-de-mcp-api-openapi.yml
  format: yaml
  label: LivaGlow MCP API
  slug: livaglow-de-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livaglow-de/openapi/livaglow-de-mcp-api-openapi.yml
- filename: livaglow-de-status-api-openapi.yml
  format: yaml
  label: LivaGlow Status API
  slug: livaglow-de-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livaglow-de/openapi/livaglow-de-status-api-openapi.yml
consequence_counts:
  read: 13
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: LivaGlow Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'LivaGlow exposes 14 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: LivaGlow
provider_slug: livaglow-de
slug: livaglow-de-agentic-access
source_filename: livaglow-de-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/livaglow-de-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 13\n    acting: 1\n  by_consequence:\n    read: 13\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /llms.txt\n  method: get\n  operationId: getLlmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sitemap.xml\n  method: get\n  operationId: getSitemap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feed/google.xml\n  method: get\n  operationId:\
  \ getGoogleProductFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feed/products.tsv\n  method: get\n  operationId: getProductFeedTsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: getPageHome\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /custom\n  method: get\n  operationId: getPageCustom\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /faq\n  method: get\n  operationId: getPageFaq\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /ratgeber\n  method: get\n  operationId: getPageRatgeber\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ratgeber/{slug}\n  method: get\n  operationId: getPageRatgeberBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasse/{slug}\n  method: get\n  operationId: getPageTasseBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mug/{slug}\n  method: get\n  operationId: getPageMugBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vorlagen\n  method: get\n  operationId: getPageVorlagen\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: postMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/livaglow-de/agentic-access/livaglow-de-agentic-access.yml
summary_line: 14 operations · 1 acting
tags:
- E-Commerce
- CustomPrint
- German
- Small Business
- MugDesign
---
