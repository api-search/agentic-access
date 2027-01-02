---
acting_count: 24
action_class_counts:
  acting: 24
  connected: 24
api_specs:
- filename: fast-af-ai-api-openapi.yml
  format: yaml
  label: Fast AF AI API
  slug: fast-af-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fast-af/openapi/fast-af-ai-api-openapi.yml
- filename: fast-af-ecommerce-api-openapi.yml
  format: yaml
  label: Fast AF Ecommerce API
  slug: fast-af-ecommerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fast-af/openapi/fast-af-ecommerce-api-openapi.yml
- filename: fast-af-extraction-api-openapi.yml
  format: yaml
  label: Fast AF Extraction API
  slug: fast-af-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fast-af/openapi/fast-af-extraction-api-openapi.yml
- filename: fast-af-jobs-api-openapi.yml
  format: yaml
  label: Fast AF Jobs API
  slug: fast-af-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fast-af/openapi/fast-af-jobs-api-openapi.yml
- filename: fast-af-maps-api-openapi.yml
  format: yaml
  label: Fast AF Maps API
  slug: fast-af-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fast-af/openapi/fast-af-maps-api-openapi.yml
- filename: fast-af-news-api-openapi.yml
  format: yaml
  label: Fast AF News API
  slug: fast-af-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fast-af/openapi/fast-af-news-api-openapi.yml
- filename: fast-af-real-estate-api-openapi.yml
  format: yaml
  label: Fast AF Real Estate API
  slug: fast-af-real-estate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fast-af/openapi/fast-af-real-estate-api-openapi.yml
- filename: fast-af-research-api-openapi.yml
  format: yaml
  label: Fast AF Research API
  slug: fast-af-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fast-af/openapi/fast-af-research-api-openapi.yml
- filename: fast-af-screenshots-api-openapi.yml
  format: yaml
  label: Fast AF Screenshots API
  slug: fast-af-screenshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fast-af/openapi/fast-af-screenshots-api-openapi.yml
- filename: fast-af-search-api-openapi.yml
  format: yaml
  label: Fast AF Search API
  slug: fast-af-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fast-af/openapi/fast-af-search-api-openapi.yml
- filename: fast-af-social-api-openapi.yml
  format: yaml
  label: Fast AF Social API
  slug: fast-af-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fast-af/openapi/fast-af-social-api-openapi.yml
- filename: fast-af-video-api-openapi.yml
  format: yaml
  label: Fast AF Video API
  slug: fast-af-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fast-af/openapi/fast-af-video-api-openapi.yml
- filename: fast-af-web-scraping-api-openapi.yml
  format: yaml
  label: Fast AF Web Scraping API
  slug: fast-af-web-scraping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fast-af/openapi/fast-af-web-scraping-api-openapi.yml
- filename: fast-af-x402-api-openapi.yml
  format: yaml
  label: Fast AF X402 API
  slug: fast-af-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fast-af/openapi/fast-af-x402-api-openapi.yml
consequence_counts:
  read: 24
  write: 24
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Fast AF Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 48
overview: 'Fast AF exposes 48 API operations that an AI agent could call, of which 24 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read and 24 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Fast AF
provider_slug: fast-af
slug: fast-af-agentic-access
source_filename: fast-af-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: generated\nsource: openapi/fast-af-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 48\n  by_action_class:\n    connected: 24\n    acting: 24\n  by_consequence:\n    read: 24\n    write: 24\n  human_in_the_loop_required: 0\noperations:\n- path: /x402/v1/serp\n  method: get\n  operationId: google_search_serp_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/serp\n  method: post\n  operationId: google_search_serp_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n   \
  \   human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/v1/maps\n  method: get\n  operationId: x402GetMaps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/maps\n  method: post\n  operationId: x402PostMaps\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/v1/amazon\n  method: get\n  operationId: x402GetAmazon\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/amazon\n  method: post\n  operationId: x402PostAmazon\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/v1/linkedin\n  method: get\n  operationId: x402GetLinkedin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/linkedin\n  method: post\n  operationId: x402PostLinkedin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/v1/youtube\n  method: get\n  operationId: x402GetYoutube\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /x402/v1/youtube\n  method: post\n  operationId: x402PostYoutube\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/v1/scrape\n  method: get\n  operationId: scrape_webpage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/scrape\n  method: post\n  operationId: scrape_webpage_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/v1/news\n  method: get\n  operationId: x402GetNews\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/news\n  method: post\n  operationId: x402PostNews\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/v1/shopping\n  method: get\n  operationId: x402GetShopping\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/shopping\n  method: post\n  operationId: x402PostShopping\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /x402/v1/scholar\n  method: get\n  operationId: x402GetScholar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/scholar\n  method: post\n  operationId: x402PostScholar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/v1/jobs\n  method: get\n  operationId: x402GetJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/jobs\n  method: post\n  operationId: x402PostJobs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/v1/ai\n  method: get\n  operationId: x402GetAi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/ai\n  method: post\n  operationId: x402PostAi\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/v1/linkedin_jobs\n  method: get\n  operationId: x402GetLinkedin_jobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/linkedin_jobs\n  method:\
  \ post\n  operationId: x402PostLinkedin_jobs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/v1/patents\n  method: get\n  operationId: x402GetPatents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/patents\n  method: post\n  operationId: x402PostPatents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/v1/flights\n  method: get\n  operationId: x402GetFlights\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/flights\n  method: post\n  operationId: x402PostFlights\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/v1/bing\n  method: get\n  operationId: x402GetBing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/bing\n  method: post\n  operationId: x402PostBing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n   \
  \ audit: required\n- path: /x402/v1/images\n  method: get\n  operationId: x402GetImages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/images\n  method: post\n  operationId: x402PostImages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/v1/reddit\n  method: get\n  operationId: x402GetReddit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/reddit\n  method: post\n  operationId: x402PostReddit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n \
  \     max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/v1/walmart\n  method: get\n  operationId: x402GetWalmart\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/walmart\n  method: post\n  operationId: x402PostWalmart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/v1/zillow\n  method: get\n  operationId: x402GetZillow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/zillow\n  method: post\n  operationId: x402PostZillow\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/v1/ebay\n  method: get\n  operationId: x402GetEbay\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/ebay\n  method: post\n  operationId: x402PostEbay\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/v1/x\n  method: get\n  operationId: x402GetX\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /x402/v1/x\n  method: post\n  operationId: x402PostX\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/v1/screenshot\n  method: get\n  operationId: x402GetScreenshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/screenshot\n  method: post\n  operationId: x402PostScreenshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/v1/extract\n  method: post\n\
  \  operationId: x402PostExtract\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/v1/demo/search\n  method: get\n  operationId: x402GetDemoSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/v1/demo/search\n  method: post\n  operationId: x402PostDemoSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/v1/scrape/jobs/{job_id}\n  method: get\n  operationId: x402PollScrapeJob\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/fast-af/agentic-access/fast-af-agentic-access.yml
summary_line: 48 operations · 24 acting
tags:
- Company
- Networking
- Real-Time
- Edge Computing
---
