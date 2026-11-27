---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 6
api_specs:
- filename: praisecharts-catalog-api-openapi.yml
  format: yaml
  label: PraiseCharts Catalog API
  slug: praisecharts-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praisecharts/openapi/praisecharts-catalog-api-openapi.yml
- filename: praisecharts-download-api-openapi.yml
  format: yaml
  label: PraiseCharts Download API
  slug: praisecharts-download-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praisecharts/openapi/praisecharts-download-api-openapi.yml
- filename: praisecharts-library-api-openapi.yml
  format: yaml
  label: PraiseCharts Library API
  slug: praisecharts-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praisecharts/openapi/praisecharts-library-api-openapi.yml
- filename: praisecharts-oauth-api-openapi.yml
  format: yaml
  label: PraiseCharts OAuth API
  slug: praisecharts-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praisecharts/openapi/praisecharts-oauth-api-openapi.yml
- filename: praisecharts-user-api-openapi.yml
  format: yaml
  label: PraiseCharts User API
  slug: praisecharts-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/praisecharts/openapi/praisecharts-user-api-openapi.yml
consequence_counts:
  read: 6
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PraiseCharts Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'PraiseCharts exposes 8 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PraiseCharts
provider_slug: praisecharts
slug: praisecharts-agentic-access
source_filename: praisecharts-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-16'\nmethod: generated\nsource: openapi/praisecharts-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    acting: 2\n    connected: 6\n  by_consequence:\n    write: 2\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /oauth/request_token\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/authorize\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /oauth/access_token\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /library/search\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /library/import-arrangement/{catalog_item_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/search\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /download\n  method: get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/praisecharts/agentic-access/praisecharts-agentic-access.yml
summary_line: 8 operations · 2 acting
tags:
- Music
- Christian
- Worship
- Sheet Music
- E-Commerce
---
