---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 9
api_specs:
- filename: stashr-me-account-api-openapi.yml
  format: yaml
  label: Stashr Account API
  slug: stashr-me-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stashr-me/openapi/stashr-me-account-api-openapi.yml
- filename: stashr-me-bookmarks-api-openapi.yml
  format: yaml
  label: Stashr Bookmarks API
  slug: stashr-me-bookmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stashr-me/openapi/stashr-me-bookmarks-api-openapi.yml
- filename: stashr-me-collections-api-openapi.yml
  format: yaml
  label: Stashr Collections API
  slug: stashr-me-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stashr-me/openapi/stashr-me-collections-api-openapi.yml
- filename: stashr-me-meta-api-openapi.yml
  format: yaml
  label: Stashr Meta API
  slug: stashr-me-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stashr-me/openapi/stashr-me-meta-api-openapi.yml
- filename: stashr-me-search-api-openapi.yml
  format: yaml
  label: Stashr Search API
  slug: stashr-me-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stashr-me/openapi/stashr-me-search-api-openapi.yml
- filename: stashr-me-stats-api-openapi.yml
  format: yaml
  label: Stashr Stats API
  slug: stashr-me-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stashr-me/openapi/stashr-me-stats-api-openapi.yml
- filename: stashr-me-tags-api-openapi.yml
  format: yaml
  label: Stashr Tags API
  slug: stashr-me-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stashr-me/openapi/stashr-me-tags-api-openapi.yml
consequence_counts:
  read: 9
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Stashr Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'Stashr exposes 17 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Stashr
provider_slug: stashr-me
slug: stashr-me-agentic-access
source_filename: stashr-me-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/stashr-me-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 9\n    acting: 8\n  by_consequence:\n    read: 9\n    write: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /v1\n  method: get\n  operationId: getApiRoot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bookmarks\n  method: get\n  operationId: listBookmarks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bookmarks\n  method: post\n  operationId: saveBookmark\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookmarks/archive\n  method: post\n  operationId: archiveBookmarks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookmarks/batch-read\n  method: post\n  operationId: batchReadBookmarks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/bookmarks/restore\n  method: post\n  operationId: restoreBookmarks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookmarks/{bookmarkId}\n  method: get\n  operationId: getBookmark\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bookmarks/{bookmarkId}\n  method: patch\n  operationId: updateBookmark\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookmarks/{bookmarkId}/media\n  method: get\n  operationId:\
  \ getBookmarkMediaPreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/collections\n  method: get\n  operationId: listCollections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/collections\n  method: post\n  operationId: createCollection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{collectionId}\n  method: delete\n  operationId: deleteCollection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n   \
  \   human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{collectionId}\n  method: patch\n  operationId: updateCollection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search\n  method: post\n  operationId: searchBookmarks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stats\n  method: get\n  operationId: getLibraryStats\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tags\n  method: get\n  operationId: listTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/stashr-me/agentic-access/stashr-me-agentic-access.yml
summary_line: 17 operations · 8 acting
tags:
- Bookmark Manager
- Artificial Intelligence
- Social Media
- Browser Extension
---
