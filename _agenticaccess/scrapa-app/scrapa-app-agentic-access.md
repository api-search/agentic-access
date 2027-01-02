---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 12
api_specs:
- filename: scrapa-app-batches-api-openapi.yml
  format: yaml
  label: Scrapa Batches API
  slug: scrapa-app-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapa-app/openapi/scrapa-app-batches-api-openapi.yml
- filename: scrapa-app-map-api-openapi.yml
  format: yaml
  label: Scrapa Map API
  slug: scrapa-app-map-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapa-app/openapi/scrapa-app-map-api-openapi.yml
- filename: scrapa-app-scrape-api-openapi.yml
  format: yaml
  label: Scrapa Scrape API
  slug: scrapa-app-scrape-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapa-app/openapi/scrapa-app-scrape-api-openapi.yml
- filename: scrapa-app-search-api-openapi.yml
  format: yaml
  label: Scrapa Search API
  slug: scrapa-app-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapa-app/openapi/scrapa-app-search-api-openapi.yml
- filename: scrapa-app-sessions-api-openapi.yml
  format: yaml
  label: Scrapa Sessions API
  slug: scrapa-app-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapa-app/openapi/scrapa-app-sessions-api-openapi.yml
- filename: scrapa-app-usage-api-openapi.yml
  format: yaml
  label: Scrapa Usage API
  slug: scrapa-app-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapa-app/openapi/scrapa-app-usage-api-openapi.yml
consequence_counts:
  read: 12
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Scrapa Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 21
overview: 'Scrapa exposes 21 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Scrapa
provider_slug: scrapa-app
slug: scrapa-app-agentic-access
source_filename: scrapa-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/scrapa-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    acting: 9\n    connected: 12\n  by_consequence:\n    write: 9\n    read: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /scrape\n  method: post\n  operationId: scrape_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scrape\n  method: get\n  operationId: scrape_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scrape/quote\n  method: post\n  operationId: quote_scrape_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scrape/quote\n  method: get\n  operationId: quote_scrape_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /map\n  method: post\n  operationId: map_site_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /map\n  method: get\n  operationId: map_site_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /map/quote\n  method: post\n  operationId: quote_map_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /map/quote\n  method: get\n  operationId: quote_map_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: post\n  operationId: search_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  operationId: search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /batches\n  method: post\n  operationId: create_batch_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /batches\n  method: get\n  operationId: list_batches_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /batches/quote\n  method: post\n  operationId: quote_batch_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /batches/{id}\n  method: get\n  operationId: get_batch_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /batches/{id}\n  method: delete\n  operationId: cancel_batch_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sessions\n  method: post\n  operationId: create_session_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sessions\n  method: get\n  operationId: list_sessions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /sessions/quote\n  method: post\n  operationId: quote_session_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sessions/{id}\n  method: get\n  operationId: get_session_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sessions/{id}\n  method: delete\n  operationId: close_session_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /usage\n  method: get\n  operationId:\
  \ get_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/scrapa-app/agentic-access/scrapa-app-agentic-access.yml
summary_line: 21 operations · 9 acting
tags:
- Web Scraping
- Automation
- Data Extraction
- Software-as-a-Service
---
