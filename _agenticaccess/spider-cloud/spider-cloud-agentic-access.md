---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 5
api_specs:
- filename: spider-cloud-links-api-openapi.yml
  format: yaml
  label: Spider Links API
  slug: spider-cloud-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spider-cloud/openapi/spider-cloud-links-api-openapi.yml
- filename: spider-cloud-scraping-api-openapi.yml
  format: yaml
  label: Spider Scraping API
  slug: spider-cloud-scraping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spider-cloud/openapi/spider-cloud-scraping-api-openapi.yml
- filename: spider-cloud-screenshot-api-openapi.yml
  format: yaml
  label: Spider Screenshot API
  slug: spider-cloud-screenshot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spider-cloud/openapi/spider-cloud-screenshot-api-openapi.yml
- filename: spider-cloud-search-api-openapi.yml
  format: yaml
  label: Spider Search API
  slug: spider-cloud-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spider-cloud/openapi/spider-cloud-search-api-openapi.yml
- filename: spider-cloud-transform-api-openapi.yml
  format: yaml
  label: Spider Transform API
  slug: spider-cloud-transform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spider-cloud/openapi/spider-cloud-transform-api-openapi.yml
- filename: spider-cloud-unblocker-api-openapi.yml
  format: yaml
  label: Spider Unblocker API
  slug: spider-cloud-unblocker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spider-cloud/openapi/spider-cloud-unblocker-api-openapi.yml
- filename: spider-cloud-account-api-openapi.yml
  format: yaml
  label: Spider Account API
  slug: spider-cloud-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spider-cloud/openapi/spider-cloud-account-api-openapi.yml
- filename: spider-cloud-ai-api-openapi.yml
  format: yaml
  label: Spider AI API
  slug: spider-cloud-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spider-cloud/openapi/spider-cloud-ai-api-openapi.yml
- filename: spider-cloud-core-api-openapi.yml
  format: yaml
  label: Spider Core API
  slug: spider-cloud-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spider-cloud/openapi/spider-cloud-core-api-openapi.yml
- filename: spider-cloud-crawling-api-openapi.yml
  format: yaml
  label: Spider Crawling API
  slug: spider-cloud-crawling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spider-cloud/openapi/spider-cloud-crawling-api-openapi.yml
- filename: spider-cloud-data-api-openapi.yml
  format: yaml
  label: Spider Data API
  slug: spider-cloud-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spider-cloud/openapi/spider-cloud-data-api-openapi.yml
- filename: spider-cloud-fetch-api-openapi.yml
  format: yaml
  label: Spider Fetch API
  slug: spider-cloud-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spider-cloud/openapi/spider-cloud-fetch-api-openapi.yml
- filename: spider-cloud-unlimited-api-openapi.yml
  format: yaml
  label: Spider Unlimited API
  slug: spider-cloud-unlimited-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spider-cloud/openapi/spider-cloud-unlimited-api-openapi.yml
consequence_counts:
  read: 5
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Spider Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Spider exposes 11 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Spider
provider_slug: spider-cloud
slug: spider-cloud-agentic-access
source_filename: spider-cloud-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-09-23'\nmethod: generated\nsource: openapi/spider-cloud-crawling-api-openapi.yml, openapi/spider-cloud-data-api-openapi.yml,\n  openapi/spider-cloud-fetch-api-openapi.yml, openapi/spider-cloud-links-api-openapi.yml, openapi/spider-cloud-scraping-api-openapi.yml,\n  openapi/spider-cloud-screenshot-api-openapi.yml, openapi/spider-cloud-search-api-openapi.yml,\n  openapi/spider-cloud-transform-api-openapi.yml, openapi/spider-cloud-unblocker-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    acting: 6\n    connected: 5\n  by_consequence:\n    write: 6\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /crawl\n  method: post\n  operationId: crawl\n  x-agentic-access:\n   \
  \ action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data/scraper-directory\n  method: get\n  operationId: listScraperDirectory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/crawl_logs\n  method: get\n  operationId: listCrawlLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/credits\n  method: get\n  operationId: getCredits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fetch/{domain}/{path}\n  method: post\n  operationId: fetchDomain\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /links\n  method: post\n  operationId: links\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scrape\n  method: post\n  operationId: scrape\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /screenshot\n  method: post\n  operationId: screenshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /search\n  method: post\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transform\n  method: post\n  operationId: transform\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /unblocker\n  method: post\n  operationId: unblocker\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n"
source_yaml_url: https://artifacts.apis.io/spider-cloud/agentic-access/spider-cloud-agentic-access.yml
summary_line: 11 operations · 6 acting
tags:
- Crawling
- Web Scraping
- Data Extraction
- URLs
- Artificial Intelligence
- Markdown
- MCP
- Rust
- Browser Automation
- Proxies
---
