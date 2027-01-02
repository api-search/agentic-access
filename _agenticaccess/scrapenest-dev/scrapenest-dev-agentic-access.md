---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 8
api_specs:
- filename: scrapenest-dev-account-api-openapi.yml
  format: yaml
  label: ScrapeNest Account API
  slug: scrapenest-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapenest-dev/openapi/scrapenest-dev-account-api-openapi.yml
- filename: scrapenest-dev-audio-api-openapi.yml
  format: yaml
  label: ScrapeNest Audio API
  slug: scrapenest-dev-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapenest-dev/openapi/scrapenest-dev-audio-api-openapi.yml
- filename: scrapenest-dev-gas-prices-api-openapi.yml
  format: yaml
  label: ScrapeNest Gas prices API
  slug: scrapenest-dev-gas-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapenest-dev/openapi/scrapenest-dev-gas-prices-api-openapi.yml
- filename: scrapenest-dev-google-maps-api-openapi.yml
  format: yaml
  label: ScrapeNest Google Maps API
  slug: scrapenest-dev-google-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapenest-dev/openapi/scrapenest-dev-google-maps-api-openapi.yml
- filename: scrapenest-dev-runs-api-openapi.yml
  format: yaml
  label: ScrapeNest Runs API
  slug: scrapenest-dev-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapenest-dev/openapi/scrapenest-dev-runs-api-openapi.yml
- filename: scrapenest-dev-scrape-api-openapi.yml
  format: yaml
  label: ScrapeNest Scrape API
  slug: scrapenest-dev-scrape-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapenest-dev/openapi/scrapenest-dev-scrape-api-openapi.yml
- filename: scrapenest-dev-search-api-openapi.yml
  format: yaml
  label: ScrapeNest Search API
  slug: scrapenest-dev-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapenest-dev/openapi/scrapenest-dev-search-api-openapi.yml
- filename: scrapenest-dev-translate-api-openapi.yml
  format: yaml
  label: ScrapeNest Translate API
  slug: scrapenest-dev-translate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapenest-dev/openapi/scrapenest-dev-translate-api-openapi.yml
consequence_counts:
  read: 8
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ScrapeNest Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'ScrapeNest exposes 16 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ScrapeNest
provider_slug: scrapenest-dev
slug: scrapenest-dev-agentic-access
source_filename: scrapenest-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/scrapenest-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 8\n    acting: 8\n  by_consequence:\n    read: 8\n    write: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/me\n  method: get\n  operationId: me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/scrape/url\n  method: post\n  operationId: scrapeUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n  \
  \    triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/scrape/batch\n  method: post\n  operationId: scrapeBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/scrape/google-maps/reviews\n  method: post\n  operationId: mapsReviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/scrape/google-maps/reviews/async\n  method: post\n  operationId: mapsReviewsAsync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/scrape/gas-prices\n  method: post\n  operationId: gasPrices\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/scrape/runs/{run_id}\n  method: get\n  operationId: getRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/scrape/runs/{run_id}/cancel\n  method: post\n  operationId: cancelRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/scrape/screenshot\n  method: post\n  operationId: screenshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n  \
  \    - high-value\n    audit: required\n- path: /v1/scrape/pdf\n  method: post\n  operationId: pdf\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/audio/transcript\n  method: post\n  operationId: audioTranscript\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/audio/transcript/async\n  method: post\n  operationId: audioTranscriptAsync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/search\n  method: post\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/deep\n  method: post\n  operationId: searchDeep\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/answer\n  method: post\n  operationId: searchAnswer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/translate\n  method: post\n  operationId: translate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/scrapenest-dev/agentic-access/scrapenest-dev-agentic-access.yml
summary_line: 16 operations · 8 acting
tags:
- Web Scraping
- SERP
- AI Agents
- Maps Reviews
- Audio Transcripts
- Translation
---
