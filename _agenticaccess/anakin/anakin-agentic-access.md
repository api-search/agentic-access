---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 18
api_specs:
- filename: anakin-agentic-search-api-openapi.yml
  format: yaml
  label: Anakin Agentic Search API
  slug: anakin-agentic-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anakin/openapi/anakin-agentic-search-api-openapi.yml
- filename: anakin-ai-visibility-api-openapi.yml
  format: yaml
  label: Anakin AI Visibility API
  slug: anakin-ai-visibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anakin/openapi/anakin-ai-visibility-api-openapi.yml
- filename: anakin-browser-automation-api-openapi.yml
  format: yaml
  label: Anakin Browser Automation API
  slug: anakin-browser-automation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anakin/openapi/anakin-browser-automation-api-openapi.yml
- filename: anakin-browser-sessions-api-openapi.yml
  format: yaml
  label: Anakin Browser Sessions API
  slug: anakin-browser-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anakin/openapi/anakin-browser-sessions-api-openapi.yml
- filename: anakin-crawl-api-openapi.yml
  format: yaml
  label: Anakin Crawl API
  slug: anakin-crawl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anakin/openapi/anakin-crawl-api-openapi.yml
- filename: anakin-map-api-openapi.yml
  format: yaml
  label: Anakin Map API
  slug: anakin-map-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anakin/openapi/anakin-map-api-openapi.yml
- filename: anakin-monitoring-api-openapi.yml
  format: yaml
  label: Anakin Monitoring API
  slug: anakin-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anakin/openapi/anakin-monitoring-api-openapi.yml
- filename: anakin-scrape-api-openapi.yml
  format: yaml
  label: Anakin Scrape API
  slug: anakin-scrape-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anakin/openapi/anakin-scrape-api-openapi.yml
- filename: anakin-search-api-openapi.yml
  format: yaml
  label: Anakin Search API
  slug: anakin-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anakin/openapi/anakin-search-api-openapi.yml
- filename: anakin-wire-api-openapi.yml
  format: yaml
  label: Anakin Wire API
  slug: anakin-wire-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anakin/openapi/anakin-wire-api-openapi.yml
consequence_counts:
  physical: 3
  read: 18
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Anakin Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /wire/build-request
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /wire/login
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /wire/task
operation_count: 34
overview: 'Anakin exposes 34 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read, 13 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Anakin
provider_slug: anakin
slug: anakin-agentic-access
source_filename: anakin-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: generated\nsource: openapi/anakin-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 34\n  by_action_class:\n    acting: 16\n    connected: 18\n  by_consequence:\n    write: 13\n    read: 18\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /url-scraper\n  method: post\n  operationId: scrapeUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /url-scraper/scrape\n  method: post\n  operationId: scrapeUrlSync\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /url-scraper/{jobId}\n  method: get\n  operationId: getScrapeResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: post\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agentic-search\n  method: post\n  operationId: agenticSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /agentic-search/{jobId}\n  method: get\n  operationId: getAgenticSearchResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /map\n  method: post\n  operationId: mapUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /map/{jobId}\n  method: get\n  operationId: getMapResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /crawl\n  method: post\n  operationId: crawlSite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /crawl/{jobId}\n  method: get\n  operationId: getCrawlResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wire/resolve\n  method: get\n  operationId: wireDiscover\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wire/catalog\n  method: get\n  operationId: listWireCatalogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wire/catalog/{slug}\n  method: get\n  operationId: getWireCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wire/task\n\
  \  method: post\n  operationId: runWireAction\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wire/jobs/{jobId}\n  method: get\n  operationId: getWireJobStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wire/identities\n  method: get\n  operationId: listWireIdentities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wire/login\n  method: post\n  operationId: wireLogin\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wire/build-request\n  method: post\n  operationId: wireBuild\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitors\n  method: post\n  operationId: createMonitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitors\n  method: get\n  operationId:\
  \ listMonitors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitors/{id}\n  method: get\n  operationId: getMonitor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitors/{id}\n  method: delete\n  operationId: deleteMonitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitors/{id}/changes\n  method: get\n  operationId: getMonitorChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitors/{id}/pause\n  method: post\n  operationId:\
  \ pauseMonitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitors/{id}/resume\n  method: post\n  operationId: resumeMonitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitors/{id}/run\n  method: post\n  operationId: runMonitorNow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n-\
  \ path: /ai-visibility/sources\n  method: get\n  operationId: listAIVisibilitySources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai-visibility/search\n  method: post\n  operationId: aiVisibilitySearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ai-visibility/search/{search_id}\n  method: get\n  operationId: getAIVisibilitySearchResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sessions\n  method: get\n  operationId: listSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /sessions/{id}\n  method: delete\n  operationId: deleteSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ai/evaluate\n  method: post\n  operationId: startBrowserTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ai/jobs/{workflow_id}\n  method: get\n  operationId: getBrowserTaskResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wire/build-requests/{id}\n\
  \  method: get\n  operationId: getWireBuild\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/anakin/agentic-access/anakin-agentic-access.yml
summary_line: 34 operations · 16 acting
tags:
- Company
- Web Scraping
- Web Crawling
- Web Data
- AI Agents
- Search
- Browser Automation
- Y Combinator
---
