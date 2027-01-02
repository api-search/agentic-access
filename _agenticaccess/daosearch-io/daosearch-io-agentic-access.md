---
acting_count: 0
action_class_counts:
  connected: 21
api_specs:
- filename: daosearch-io-booklists-api-openapi.yml
  format: yaml
  label: DaoSearch Booklists API
  slug: daosearch-io-booklists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daosearch-io/openapi/daosearch-io-booklists-api-openapi.yml
- filename: daosearch-io-books-api-openapi.yml
  format: yaml
  label: DaoSearch Books API
  slug: daosearch-io-books-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daosearch-io/openapi/daosearch-io-books-api-openapi.yml
- filename: daosearch-io-genres-api-openapi.yml
  format: yaml
  label: DaoSearch Genres API
  slug: daosearch-io-genres-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daosearch-io/openapi/daosearch-io-genres-api-openapi.yml
- filename: daosearch-io-limits-api-openapi.yml
  format: yaml
  label: DaoSearch Limits API
  slug: daosearch-io-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daosearch-io/openapi/daosearch-io-limits-api-openapi.yml
- filename: daosearch-io-me-api-openapi.yml
  format: yaml
  label: DaoSearch Me API
  slug: daosearch-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daosearch-io/openapi/daosearch-io-me-api-openapi.yml
- filename: daosearch-io-rankings-api-openapi.yml
  format: yaml
  label: DaoSearch Rankings API
  slug: daosearch-io-rankings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daosearch-io/openapi/daosearch-io-rankings-api-openapi.yml
- filename: daosearch-io-search-api-openapi.yml
  format: yaml
  label: DaoSearch Search API
  slug: daosearch-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daosearch-io/openapi/daosearch-io-search-api-openapi.yml
- filename: daosearch-io-sources-api-openapi.yml
  format: yaml
  label: DaoSearch Sources API
  slug: daosearch-io-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daosearch-io/openapi/daosearch-io-sources-api-openapi.yml
- filename: daosearch-io-tags-api-openapi.yml
  format: yaml
  label: DaoSearch Tags API
  slug: daosearch-io-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daosearch-io/openapi/daosearch-io-tags-api-openapi.yml
consequence_counts:
  read: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: DaoSearch Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 21
overview: 'DaoSearch exposes 21 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: DaoSearch
provider_slug: daosearch-io
slug: daosearch-io-agentic-access
source_filename: daosearch-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/daosearch-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 21\n  by_consequence:\n    read: 21\n  human_in_the_loop_required: 0\noperations:\n- path: /sources\n  method: get\n  operationId: list_sources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/{source}/{source_book_id}\n  method: get\n  operationId: get_book\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books\n  method: get\n  operationId: get_books\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/{source}/{source_book_id}/comments\n  method: get\n  operationId: get_book_comments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/{source}/{source_book_id}/history\n  method: get\n  operationId: get_book_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/{source}/{source_book_id}/rank-history\n  method: get\n  operationId: get_book_rank_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{source}/booklists/{list_id}/history\n  method: get\n  operationId: get_booklist_history\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/{source}/{source_book_id}/details\n  method: get\n  operationId: get_book_details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/{source}/{source_book_id}/editions\n  method: get\n  operationId: get_book_editions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/{source}/{source_book_id}/similar\n  method: get\n  operationId: get_book_similar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/{source}/{source_book_id}/novels-like\n  method: get\n  operationId: get_book_novels_like\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{source}/rankings\n  method: get\n  operationId: list_rankings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{source}/rankings/{board}\n  method: get\n  operationId: get_ranking\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{source}/booklists\n  method: get\n  operationId: list_booklists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{source}/booklists/{list_id}\n  method: get\n  operationId: get_booklist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n\
  \  method: get\n  operationId: search_books\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{source}/genres\n  method: get\n  operationId: list_genres\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{source}/tags\n  method: get\n  operationId: list_tags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{source}/books\n  method: get\n  operationId: list_catalogue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /limits/me\n  method: get\n  operationId: get_my_limits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /me/history\n  method: get\n  operationId: get_my_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/daosearch-io/agentic-access/daosearch-io-agentic-access.yml
summary_line: 21 operations
tags:
- Company
- Books
- Web Novels
- Chinese Literature
- Search
- Rankings
- Catalog
- MCP
- Read Only
- Publishing
---
