---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 15
api_specs:
- filename: firecrawl-account-api-openapi.yml
  format: yaml
  label: Firecrawl Account API
  slug: firecrawl-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firecrawl/openapi/firecrawl-account-api-openapi.yml
- filename: firecrawl-agent-api-openapi.yml
  format: yaml
  label: Firecrawl Agent API
  slug: firecrawl-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firecrawl/openapi/firecrawl-agent-api-openapi.yml
- filename: firecrawl-billing-api-openapi.yml
  format: yaml
  label: Firecrawl Billing API
  slug: firecrawl-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firecrawl/openapi/firecrawl-billing-api-openapi.yml
- filename: firecrawl-browser-api-openapi.yml
  format: yaml
  label: Firecrawl Browser API
  slug: firecrawl-browser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firecrawl/openapi/firecrawl-browser-api-openapi.yml
- filename: firecrawl-crawling-api-openapi.yml
  format: yaml
  label: Firecrawl Crawling API
  slug: firecrawl-crawling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firecrawl/openapi/firecrawl-crawling-api-openapi.yml
- filename: firecrawl-extraction-api-openapi.yml
  format: yaml
  label: Firecrawl Extraction API
  slug: firecrawl-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firecrawl/openapi/firecrawl-extraction-api-openapi.yml
- filename: firecrawl-mapping-api-openapi.yml
  format: yaml
  label: Firecrawl Mapping API
  slug: firecrawl-mapping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firecrawl/openapi/firecrawl-mapping-api-openapi.yml
- filename: firecrawl-miscellaneous-api-openapi.yml
  format: yaml
  label: Firecrawl Miscellaneous API
  slug: firecrawl-miscellaneous-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firecrawl/openapi/firecrawl-miscellaneous-api-openapi.yml
- filename: firecrawl-scraping-api-openapi.yml
  format: yaml
  label: Firecrawl Scraping API
  slug: firecrawl-scraping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firecrawl/openapi/firecrawl-scraping-api-openapi.yml
- filename: firecrawl-search-api-openapi.yml
  format: yaml
  label: Firecrawl Search API
  slug: firecrawl-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firecrawl/openapi/firecrawl-search-api-openapi.yml
- filename: firecrawl-developer-api-openapi.yml
  format: yaml
  label: Firecrawl Developer API
  slug: firecrawl-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firecrawl/openapi/firecrawl-developer-api-openapi.yml
- filename: firecrawl-feedback-api-openapi.yml
  format: yaml
  label: Firecrawl Feedback API
  slug: firecrawl-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firecrawl/openapi/firecrawl-feedback-api-openapi.yml
- filename: firecrawl-government-api-openapi.yml
  format: yaml
  label: Firecrawl Government API
  slug: firecrawl-government-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firecrawl/openapi/firecrawl-government-api-openapi.yml
- filename: firecrawl-interact-api-openapi.yml
  format: yaml
  label: Firecrawl Interact API
  slug: firecrawl-interact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firecrawl/openapi/firecrawl-interact-api-openapi.yml
- filename: firecrawl-llms-txt-api-openapi.yml
  format: yaml
  label: Firecrawl LLMs.txt API
  slug: firecrawl-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firecrawl/openapi/firecrawl-llms-txt-api-openapi.yml
- filename: firecrawl-monitoring-api-openapi.yml
  format: yaml
  label: Firecrawl Monitoring API
  slug: firecrawl-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firecrawl/openapi/firecrawl-monitoring-api-openapi.yml
- filename: firecrawl-research-api-openapi.yml
  format: yaml
  label: Firecrawl Research API
  slug: firecrawl-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firecrawl/openapi/firecrawl-research-api-openapi.yml
- filename: firecrawl-support-api-openapi.yml
  format: yaml
  label: Firecrawl Support API
  slug: firecrawl-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firecrawl/openapi/firecrawl-support-api-openapi.yml
- filename: firecrawl-threat-protection-api-openapi.yml
  format: yaml
  label: Firecrawl Threat Protection API
  slug: firecrawl-threat-protection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firecrawl/openapi/firecrawl-threat-protection-api-openapi.yml
consequence_counts:
  read: 15
  safety-critical: 1
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Firecrawl Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /scrape/{jobId}/interact
operation_count: 31
overview: 'Firecrawl exposes 31 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read, 15 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Firecrawl
provider_slug: firecrawl
slug: firecrawl-agentic-access
source_filename: firecrawl-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/firecrawl-account-api-openapi.yml, openapi/firecrawl-agent-api-openapi.yml,\n  openapi/firecrawl-billing-api-openapi.yml, openapi/firecrawl-browser-api-openapi.yml, openapi/firecrawl-crawling-api-openapi.yml,\n  openapi/firecrawl-extraction-api-openapi.yml, openapi/firecrawl-mapping-api-openapi.yml, openapi/firecrawl-miscellaneous-api-openapi.yml,\n  openapi/firecrawl-scraping-api-openapi.yml, openapi/firecrawl-search-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 31\n  by_action_class:\n    connected: 15\n    acting: 16\n  by_consequence:\n    read: 15\n    write: 15\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /team/activity\n  method:\
  \ get\n  operationId: getActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent\n  method: post\n  operationId: startAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/{jobId}\n  method: get\n  operationId: getAgentStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/{jobId}\n  method: delete\n  operationId: cancelAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /team/credit-usage\n  method: get\n  operationId: getCreditUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /team/credit-usage/historical\n  method: get\n  operationId: getHistoricalCreditUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /team/token-usage\n  method: get\n  operationId: getTokenUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /team/token-usage/historical\n  method: get\n  operationId: getHistoricalTokenUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /browser\n  method: post\n  operationId: createBrowserSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /browser\n  method: get\n  operationId: listBrowserSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /browser/{sessionId}/execute\n  method: post\n  operationId: executeBrowserCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /browser/{sessionId}\n  method: delete\n  operationId: deleteBrowserSession\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /crawl/{id}\n  method: get\n  operationId: getCrawlStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /crawl/{id}\n  method: delete\n  operationId: cancelCrawl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /crawl/{id}/errors\n  method: get\n  operationId: getCrawlErrors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /crawl\n  method: post\n  operationId: crawlUrls\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /crawl/params-preview\n  method: post\n  operationId: crawlParamsPreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /crawl/active\n  method: get\n  operationId: getActiveCrawls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /extract\n  method: post\n  operationId: extractData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /extract/{id}\n  method: get\n  operationId: getExtractStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /map\n  method: post\n  operationId: mapUrls\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /team/queue-status\n  method: get\n  operationId: getQueueStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scrape\n  method: post\n  operationId: scrapeAndExtractFromUrl\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scrape/{jobId}/interact\n  method: post\n  operationId: interactWithScrapeBrowserSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scrape/{jobId}/interact\n  method: delete\n  operationId: stopInteractiveScrapeBrowserSession\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n\
  \    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /parse\n  method: post\n  operationId: parseFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /batch/scrape\n  method: post\n  operationId: scrapeAndExtractFromUrls\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /batch/scrape/{id}\n  method: get\n  operationId: getBatchScrapeStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /batch/scrape/{id}\n  method: delete\n  operationId: cancelBatchScrape\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /batch/scrape/{id}/errors\n  method: get\n  operationId: getBatchScrapeErrors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: post\n  operationId: searchAndScrape\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/firecrawl/agentic-access/firecrawl-agentic-access.yml
summary_line: 31 operations · 16 acting · 1 human-in-the-loop
tags:
- Crawling
- Data Extraction
- Web Scraping
- URLs
- Artificial Intelligence
- Markdown
---
