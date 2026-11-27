---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 10
api_specs:
- filename: chocodata-amazon-api-openapi.yml
  format: yaml
  label: Chocodata Amazon API
  slug: chocodata-amazon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chocodata/openapi/chocodata-amazon-api-openapi.yml
- filename: chocodata-chocodata-api-openapi.yml
  format: yaml
  label: Chocodata Chocodata API
  slug: chocodata-chocodata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chocodata/openapi/chocodata-chocodata-api-openapi.yml
- filename: chocodata-reddit-api-openapi.yml
  format: yaml
  label: Chocodata Reddit API
  slug: chocodata-reddit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chocodata/openapi/chocodata-reddit-api-openapi.yml
- filename: chocodata-universal-api-openapi.yml
  format: yaml
  label: Chocodata Universal API
  slug: chocodata-universal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chocodata/openapi/chocodata-universal-api-openapi.yml
- filename: chocodata-youtube-api-openapi.yml
  format: yaml
  label: Chocodata Youtube API
  slug: chocodata-youtube-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chocodata/openapi/chocodata-youtube-api-openapi.yml
- filename: chocodata-app-store-api-openapi.yml
  format: yaml
  label: Chocodata App Store API
  slug: chocodata-app-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chocodata/openapi/chocodata-app-store-api-openapi.yml
- filename: chocodata-google-play-api-openapi.yml
  format: yaml
  label: Chocodata Google Play API
  slug: chocodata-google-play-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chocodata/openapi/chocodata-google-play-api-openapi.yml
consequence_counts:
  read: 10
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Chocodata Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Chocodata exposes 11 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Chocodata
provider_slug: chocodata
slug: chocodata-agentic-access
source_filename: chocodata-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/chocodata-amazon-api-openapi.yml, openapi/chocodata-app-store-api-openapi.yml,\n  openapi/chocodata-chocodata-api-openapi.yml, openapi/chocodata-google-play-api-openapi.yml,\n  openapi/chocodata-reddit-api-openapi.yml, openapi/chocodata-universal-api-openapi.yml, openapi/chocodata-youtube-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 10\n    acting: 1\n  by_consequence:\n    read: 10\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/amazon/product\n  method: get\n  operationId: getProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /api/v1/amazon/search\n  method: get\n  operationId: getSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/amazon/batch\n  method: post\n  operationId: createBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/appstore/product\n  method: get\n  operationId: getAppStoreProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/appstore/reviews\n  method: get\n  operationId: getAppStoreReviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/{site}/{resource}\n  method: get\n  operationId: scrape\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/googleplay/product\n  method: get\n  operationId: getGooglePlayProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reddit/post\n  method: get\n  operationId: getRedditPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/universal/get\n  method: get\n  operationId: universalGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/youtube/transcript\n  method:\
  \ get\n  operationId: getYouTubeTranscript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/youtube/comments\n  method: get\n  operationId: getYouTubeComments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/chocodata/agentic-access/chocodata-agentic-access.yml
summary_line: 11 operations · 1 acting
tags:
- Web Scraping
- Data Extraction
- SERP
- E-Commerce Data
- social-media-data
- Proxy
- MCP
- Agent-Native
- structured-json
---
