---
acting_count: 7
action_class_counts:
  acting: 7
api_specs:
- filename: hybridapi-com-openapi.json
  format: json
  label: HybridAPI Google Maps API
  slug: hybridapi-com-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hybridapi-com/openapi/hybridapi-com-openapi.json
- filename: hybridapi-com-openapi.json
  format: json
  label: HybridAPI SEO API
  slug: hybridapi-com-seo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hybridapi-com/openapi/hybridapi-com-openapi.json
- filename: hybridapi-com-openapi.json
  format: json
  label: HybridAPI SERP API
  slug: hybridapi-com-serp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hybridapi-com/openapi/hybridapi-com-openapi.json
- filename: hybridapi-com-openapi.json
  format: json
  label: HybridAPI TikTok API
  slug: hybridapi-com-tiktok-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hybridapi-com/openapi/hybridapi-com-openapi.json
consequence_counts:
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: HybridAPI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'HybridAPI exposes 7 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: HybridAPI
provider_slug: hybridapi-com
slug: hybridapi-com-agentic-access
source_filename: hybridapi-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: generated\nsource: openapi/hybridapi-com-email-api-openapi.yml, openapi/hybridapi-com-maps-api-openapi.yml, openapi/hybridapi-com-seo-api-openapi.yml,\n  openapi/hybridapi-com-serp-api-openapi.yml, openapi/hybridapi-com-tiktok-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    acting: 7\n  by_consequence:\n    write: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/email/count\n  method: post\n  operationId: post_v1_email_count\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/maps/{mapid}\n  method: post\n  operationId: post_v1_maps_mapid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/seo/keywords\n  method: post\n  operationId: post_v1_seo_keywords\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/seo/keywords/{keywordid}\n  method: post\n  operationId: post_v1_seo_keywords_keywordid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/seo/{seoid}/keywords\n  method: post\n  operationId: post_v1_seo_seoid_keywords\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/serp/{serpid}\n  method: post\n  operationId: post_v1_serp_serpid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tiktok/user\n  method: post\n  operationId: post_v1_tiktok_user\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/hybridapi-com/agentic-access/hybridapi-com-agentic-access.yml
summary_line: 7 operations · 7 acting
tags:
- SEO
- SERP
- Web Scraping
- AI Models
- Marketing
---
