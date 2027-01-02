---
acting_count: 0
action_class_counts:
  connected: 23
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
  read: 23
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: searched
name: LivaGlow Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 23
overview: 'LivaGlow exposes 23 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: LivaGlow
provider_slug: livaglow-de
slug: livaglow-de-agentic-access
source_filename: livaglow-de-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: searched\nsource: derive-agentic-access.py heuristic over openapi/, corrected from https://livaglow.de/docs/api\n  and the live MCP tools/list (owner correction 2026-12-21)\ndescription: Recommended x-agentic-access execution contracts, classified heuristically\n  from the OpenAPI. A governance starting point for exposing this API to AI agents\n  — review and bind audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 23\n  by_consequence:\n    read: 23\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: getPageHome\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /custom\n  method: get\n  operationId: getPageCustom\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /faq\n  method: get\n  operationId: getPageFaq\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ratgeber\n  method: get\n  operationId: getPageRatgeber\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ratgeber/{slug}\n  method: get\n  operationId: getPageRatgeberBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasse/{slug}\n  method: get\n  operationId: getPageTasseBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mug/{slug}\n  method: get\n  operationId: getPageMugBySlug\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vorlagen\n  method: get\n  operationId: getPageVorlagen\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vorlagen/{slug}\n  method: get\n  operationId: getPageVorlagenBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /produktsicherheit\n  method: get\n  operationId: getPageProduktsicherheit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partnerprogramm\n  method: get\n  operationId: getPagePartnerprogramm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /partnerprogramm/{slug}\n  method: get\n  operationId: getPagePartnerprogrammBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /presse\n  method: get\n  operationId: getPagePresse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status\n  method: get\n  operationId: getPageStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /kleidung\n  method: get\n  operationId: getPageKleidung\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /kleidung/{slug}\n  method: get\n  operationId: getPageKleidungBySlug\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /personalisierte-geschenke\n  method: get\n  operationId: getPagePersonalisierte-geschenke\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: getLlmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sitemap.xml\n  method: get\n  operationId: getSitemap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feed/google.xml\n  method: get\n  operationId: getGoogleProductFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feed/products.tsv\n\
  \  method: get\n  operationId: getProductFeedTsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp\n  method: post\n  operationId: postMcpJsonRpc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    note: 'POST is MCP JSON-RPC transport only; tools/list (probed 2026-12-21) returns\n      11 tools all annotated readOnlyHint true; docs/api: \"All interfaces below are\n      public, read-only and need no authentication ... There is no order API\".'\n- path: /api/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/livaglow-de/agentic-access/livaglow-de-agentic-access.yml
summary_line: 23 operations
tags:
- E-Commerce
- Custom Print
- German
- Small Business
- Mug Design
---
