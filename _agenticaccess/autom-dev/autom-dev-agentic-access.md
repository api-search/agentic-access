---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 24
api_specs:
- filename: autom-dev-bing-api-openapi.yml
  format: yaml
  label: Autom Bing API
  slug: autom-dev-bing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autom-dev/openapi/autom-dev-bing-api-openapi.yml
- filename: autom-dev-brave-api-openapi.yml
  format: yaml
  label: Autom Brave API
  slug: autom-dev-brave-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autom-dev/openapi/autom-dev-brave-api-openapi.yml
- filename: autom-dev-duckduckgo-api-openapi.yml
  format: yaml
  label: Autom Duckduckgo API
  slug: autom-dev-duckduckgo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autom-dev/openapi/autom-dev-duckduckgo-api-openapi.yml
- filename: autom-dev-finder-api-openapi.yml
  format: yaml
  label: Autom Finder API
  slug: autom-dev-finder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autom-dev/openapi/autom-dev-finder-api-openapi.yml
- filename: autom-dev-google-api-openapi.yml
  format: yaml
  label: Autom Google API
  slug: autom-dev-google-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autom-dev/openapi/autom-dev-google-api-openapi.yml
- filename: autom-dev-jobs-api-openapi.yml
  format: yaml
  label: Autom Jobs API
  slug: autom-dev-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autom-dev/openapi/autom-dev-jobs-api-openapi.yml
- filename: autom-dev-search-api-openapi.yml
  format: yaml
  label: Autom Search API
  slug: autom-dev-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autom-dev/openapi/autom-dev-search-api-openapi.yml
- filename: autom-dev-stats-api-openapi.yml
  format: yaml
  label: Autom Stats API
  slug: autom-dev-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autom-dev/openapi/autom-dev-stats-api-openapi.yml
- filename: autom-dev-usage-api-openapi.yml
  format: yaml
  label: Autom Usage API
  slug: autom-dev-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autom-dev/openapi/autom-dev-usage-api-openapi.yml
- filename: autom-dev-yahoo-api-openapi.yml
  format: yaml
  label: Autom Yahoo API
  slug: autom-dev-yahoo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autom-dev/openapi/autom-dev-yahoo-api-openapi.yml
consequence_counts:
  read: 24
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Autom Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 41
overview: 'Autom exposes 41 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read and 17 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Autom
provider_slug: autom-dev
slug: autom-dev-agentic-access
source_filename: autom-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/autom-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 41\n  by_action_class:\n    acting: 17\n    connected: 24\n  by_consequence:\n    write: 17\n    read: 24\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/google/resolve\n  method: post\n  operationId: google-resolve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/search\n  method: get\n  operationId: get-search\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search\n  method: post\n  operationId: post-search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/duckduckgo/search\n  method: get\n  operationId: get-duckduckgo-search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/duckduckgo/search\n  method: post\n  operationId: post-duckduckgo-search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/yahoo/search\n  method: get\n  operationId: get-yahoo-search\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/yahoo/search\n  method: post\n  operationId: post-yahoo-search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/brave/videos\n  method: get\n  operationId: get-brave-videos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/brave/videos\n  method: post\n  operationId: post-brave-videos\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n     \
  \ - high-value\n    audit: required\n- path: /v1/brave/images\n  method: get\n  operationId: get-brave-images\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/brave/images\n  method: post\n  operationId: post-brave-images\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/google/search/ai\n  method: get\n  operationId: get-google-search-ai\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/google/search/ai\n  method: post\n  operationId: post-google-search-ai\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/stats\n  method: get\n  operationId: stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/google/jobs\n  method: get\n  operationId: get-google-jobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/google/jobs\n  method: post\n  operationId: post-google-jobs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/google/shopping\n  method: get\n  operationId: get-google-shopping\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/google/shopping\n  method: post\n  operationId: post-google-shopping\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/google/videos\n  method: get\n  operationId: get-google-videos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/google/videos\n \
  \ method: post\n  operationId: post-google-videos\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/google/search\n  method: get\n  operationId: get-google-search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/google/search\n  method: post\n  operationId: post-google-search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/google/search/light\n  method: get\n  operationId: get-google-search-light\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/google/search/light\n  method: post\n  operationId: post-google-search-light\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/google/news\n  method: get\n  operationId: get-google-news\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/google/news\n  method: post\n  operationId: post-google-news\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/google/maps\n  method: get\n  operationId: get-google-maps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/google/maps\n  method: post\n  operationId: post-google-maps\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/google/images\n  method: get\n  operationId: get-google-images\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/google/images\n  method: post\n  operationId: post-google-images\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/google/search/autocomplete\n  method: get\n  operationId: get-google-search-autocomplete\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/google/search/autocomplete\n  method: post\n  operationId: post-google-search-autocomplete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/brave/search\n  method: get\n  operationId: get-brave-search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/brave/search\n  method: post\n  operationId: post-brave-search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bing/search\n  method: get\n  operationId: get-bing-search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bing/search\n  method: post\n  operationId: post-bing-search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/finder/google-locations\n\
  \  method: get\n  operationId: finder-google-locations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/finder/google-languages\n  method: get\n  operationId: finder-google-languages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/finder/google-countries\n  method: get\n  operationId: finder-google-countries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{id}\n  method: get\n  operationId: jobs-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/autom-dev/agentic-access/autom-dev-agentic-access.yml
summary_line: 41 operations · 17 acting
tags:
- SERP
- Search
- Data
- Automation
---
