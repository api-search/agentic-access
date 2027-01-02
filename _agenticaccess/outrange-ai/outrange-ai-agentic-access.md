---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 5
api_specs:
- filename: outrange-ai-crawl-api-openapi.yml
  format: yaml
  label: Outrange Crawl API
  slug: outrange-ai-crawl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outrange-ai/openapi/outrange-ai-crawl-api-openapi.yml
- filename: outrange-ai-estimate-api-openapi.yml
  format: yaml
  label: Outrange Estimate API
  slug: outrange-ai-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outrange-ai/openapi/outrange-ai-estimate-api-openapi.yml
- filename: outrange-ai-map-api-openapi.yml
  format: yaml
  label: Outrange Map API
  slug: outrange-ai-map-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outrange-ai/openapi/outrange-ai-map-api-openapi.yml
- filename: outrange-ai-scrape-api-openapi.yml
  format: yaml
  label: Outrange Scrape API
  slug: outrange-ai-scrape-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outrange-ai/openapi/outrange-ai-scrape-api-openapi.yml
- filename: outrange-ai-search-api-openapi.yml
  format: yaml
  label: Outrange Search API
  slug: outrange-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outrange-ai/openapi/outrange-ai-search-api-openapi.yml
- filename: outrange-ai-usage-api-openapi.yml
  format: yaml
  label: Outrange Usage API
  slug: outrange-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outrange-ai/openapi/outrange-ai-usage-api-openapi.yml
consequence_counts:
  read: 5
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Outrange Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Outrange exposes 9 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Outrange
provider_slug: outrange-ai
slug: outrange-ai-agentic-access
source_filename: outrange-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/outrange-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 5\n    acting: 4\n  by_consequence:\n    read: 5\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /search\n  method: post\n  operationId: post_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scrape\n  method: post\n  operationId: post_scrape\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n \
  \     triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /crawl\n  method: post\n  operationId: post_crawl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /crawl/{id}\n  method: get\n  operationId: get_crawl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /crawl/{id}\n  method: delete\n  operationId: delete_crawl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /crawl/{id}/pages\n  method:\
  \ get\n  operationId: get_crawl_pages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /map\n  method: post\n  operationId: post_map\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /estimate\n  method: post\n  operationId: post_estimate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  operationId: get_usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/outrange-ai/agentic-access/outrange-ai-agentic-access.yml
summary_line: 9 operations · 4 acting
tags:
- Company
- Web Scraping
- Search
- SERP
- Crawling
- AI Agents
- Markdown
- Data Extraction
---
