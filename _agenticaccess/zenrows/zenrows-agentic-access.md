---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 1
api_specs:
- filename: zenrows-universal-scraper-api-openapi.yml
  format: yaml
  label: ZenRows Universal Scraper API
  slug: zenrows-universal-scraper-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenrows/openapi/zenrows-universal-scraper-api-openapi.yml
- filename: zenrows-account-api-openapi.yml
  format: yaml
  label: ZenRows Account API
  slug: zenrows-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenrows/openapi/zenrows-account-api-openapi.yml
- filename: zenrows-batch-api-openapi.yml
  format: yaml
  label: ZenRows Batch API
  slug: zenrows-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenrows/openapi/zenrows-batch-api-openapi.yml
- filename: zenrows-crawl-api-openapi.yml
  format: yaml
  label: ZenRows Crawl API
  slug: zenrows-crawl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenrows/openapi/zenrows-crawl-api-openapi.yml
- filename: zenrows-extract-api-openapi.yml
  format: yaml
  label: ZenRows Extract API
  slug: zenrows-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenrows/openapi/zenrows-extract-api-openapi.yml
- filename: zenrows-fetch-api-openapi.yml
  format: yaml
  label: ZenRows Fetch API
  slug: zenrows-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenrows/openapi/zenrows-fetch-api-openapi.yml
- filename: zenrows-onboarding-api-openapi.yml
  format: yaml
  label: ZenRows Onboarding API
  slug: zenrows-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenrows/openapi/zenrows-onboarding-api-openapi.yml
consequence_counts:
  read: 1
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ZenRows Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 2
overview: 'ZenRows exposes 2 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ZenRows
provider_slug: zenrows
slug: zenrows-agentic-access
source_filename: zenrows-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/zenrows-universal-scraper-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 2\n  by_action_class:\n    connected: 1\n    acting: 1\n  by_consequence:\n    read: 1\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: scrapeUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: post\n  operationId: scrapeUrlPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/zenrows/agentic-access/zenrows-agentic-access.yml
summary_line: 2 operations · 1 acting
tags:
- Web Scraping
- Data Extraction
- Anti-Bot
- Proxies
- Residential Proxies
- Browser Automation
- Screenshots
- CAPTCHA
- Artificial Intelligence
- MCP
- Spain
---
