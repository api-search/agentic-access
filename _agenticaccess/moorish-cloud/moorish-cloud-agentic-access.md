---
acting_count: 0
action_class_counts:
  connected: 11
api_specs:
- filename: moorish-cloud-articles-api-openapi.yml
  format: yaml
  label: The Moorish Times Articles API
  slug: moorish-cloud-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moorish-cloud/openapi/moorish-cloud-articles-api-openapi.yml
- filename: moorish-cloud-catalog-api-openapi.yml
  format: yaml
  label: The Moorish Times Catalog API
  slug: moorish-cloud-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moorish-cloud/openapi/moorish-cloud-catalog-api-openapi.yml
- filename: moorish-cloud-changes-api-openapi.yml
  format: yaml
  label: The Moorish Times Changes API
  slug: moorish-cloud-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moorish-cloud/openapi/moorish-cloud-changes-api-openapi.yml
- filename: moorish-cloud-full-api-openapi.yml
  format: yaml
  label: The Moorish Times Full API
  slug: moorish-cloud-full-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moorish-cloud/openapi/moorish-cloud-full-api-openapi.yml
- filename: moorish-cloud-health-api-openapi.yml
  format: yaml
  label: The Moorish Times Health API
  slug: moorish-cloud-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moorish-cloud/openapi/moorish-cloud-health-api-openapi.yml
- filename: moorish-cloud-home-api-openapi.yml
  format: yaml
  label: The Moorish Times Home API
  slug: moorish-cloud-home-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moorish-cloud/openapi/moorish-cloud-home-api-openapi.yml
- filename: moorish-cloud-item-api-openapi.yml
  format: yaml
  label: The Moorish Times Item API
  slug: moorish-cloud-item-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moorish-cloud/openapi/moorish-cloud-item-api-openapi.yml
- filename: moorish-cloud-listings-api-openapi.yml
  format: yaml
  label: The Moorish Times Listings API
  slug: moorish-cloud-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moorish-cloud/openapi/moorish-cloud-listings-api-openapi.yml
- filename: moorish-cloud-news-api-openapi.yml
  format: yaml
  label: The Moorish Times News API
  slug: moorish-cloud-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moorish-cloud/openapi/moorish-cloud-news-api-openapi.yml
- filename: moorish-cloud-search-api-openapi.yml
  format: yaml
  label: The Moorish Times Search API
  slug: moorish-cloud-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moorish-cloud/openapi/moorish-cloud-search-api-openapi.yml
consequence_counts:
  read: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: The Moorish Times Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'The Moorish Times exposes 11 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: The Moorish Times
provider_slug: moorish-cloud
slug: moorish-cloud-agentic-access
source_filename: moorish-cloud-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/moorish-cloud-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 11\n  by_consequence:\n    read: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog\n  method: get\n  operationId: getCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /home\n  method: get\n  operationId: getHome\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /articles\n  method: get\n  operationId: listArticles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /news\n  method: get\n  operationId: listNews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /item/{collection}/{slug}\n  method: get\n  operationId: getItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/item/{collection}/{slug}\n  method: get\n  operationId: getItemV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/full\n  method: get\n  operationId:\
  \ getFullArchive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/changes\n  method: get\n  operationId: listChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/listings\n  method: get\n  operationId: listListings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/search\n  method: get\n  operationId: searchByMeaning\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/moorish-cloud/agentic-access/moorish-cloud-agentic-access.yml
summary_line: 11 operations
tags:
- Company
- Media
- News
- Publishing
- Morocco
- Culture
- History
- MCP
- A2A
- Agents
---
