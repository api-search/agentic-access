---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 18
api_specs:
- filename: domscout-io-account-api-openapi.yml
  format: yaml
  label: domscout Account API
  slug: domscout-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domscout-io/openapi/domscout-io-account-api-openapi.yml
- filename: domscout-io-ai-api-openapi.yml
  format: yaml
  label: domscout AI API
  slug: domscout-io-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domscout-io/openapi/domscout-io-ai-api-openapi.yml
- filename: domscout-io-batch-api-openapi.yml
  format: yaml
  label: domscout Batch API
  slug: domscout-io-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domscout-io/openapi/domscout-io-batch-api-openapi.yml
- filename: domscout-io-capture-api-openapi.yml
  format: yaml
  label: domscout Capture API
  slug: domscout-io-capture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domscout-io/openapi/domscout-io-capture-api-openapi.yml
- filename: domscout-io-crawl-api-openapi.yml
  format: yaml
  label: domscout Crawl API
  slug: domscout-io-crawl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domscout-io/openapi/domscout-io-crawl-api-openapi.yml
- filename: domscout-io-crawl-schedules-api-openapi.yml
  format: yaml
  label: domscout Crawl schedules API
  slug: domscout-io-crawl-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domscout-io/openapi/domscout-io-crawl-schedules-api-openapi.yml
- filename: domscout-io-discovery-api-openapi.yml
  format: yaml
  label: domscout Discovery API
  slug: domscout-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domscout-io/openapi/domscout-io-discovery-api-openapi.yml
- filename: domscout-io-feedback-api-openapi.yml
  format: yaml
  label: domscout Feedback API
  slug: domscout-io-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domscout-io/openapi/domscout-io-feedback-api-openapi.yml
- filename: domscout-io-jobs-api-openapi.yml
  format: yaml
  label: domscout Jobs API
  slug: domscout-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domscout-io/openapi/domscout-io-jobs-api-openapi.yml
- filename: domscout-io-monitors-api-openapi.yml
  format: yaml
  label: domscout Monitors API
  slug: domscout-io-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domscout-io/openapi/domscout-io-monitors-api-openapi.yml
- filename: domscout-io-search-api-openapi.yml
  format: yaml
  label: domscout Search API
  slug: domscout-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domscout-io/openapi/domscout-io-search-api-openapi.yml
- filename: domscout-io-semantic-index-api-openapi.yml
  format: yaml
  label: domscout Semantic Index API
  slug: domscout-io-semantic-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domscout-io/openapi/domscout-io-semantic-index-api-openapi.yml
- filename: domscout-io-webhooks-api-openapi.yml
  format: yaml
  label: domscout Webhooks API
  slug: domscout-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domscout-io/openapi/domscout-io-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 18
  safety-critical: 1
  write: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: domscout Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /crawl/{jobId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /monitors/{monitorId}/test-webhook
operation_count: 39
overview: 'domscout exposes 39 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read, 19 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: domscout
provider_slug: domscout-io
slug: domscout-io-agentic-access
source_filename: domscout-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/domscout-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 39\n  by_action_class:\n    acting: 21\n    connected: 18\n  by_consequence:\n    write: 19\n    read: 18\n    safety-critical: 1\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /screenshot\n  method: post\n  operationId: submitScreenshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scrape\n  method: post\n  operationId: submitScrape\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /captures\n  method: get\n  operationId: listSavedCaptures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs\n  method: get\n  operationId: listJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /capture/{captureId}\n  method: get\n  operationId: getSavedCapture\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /job/{jobId}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /job/{jobId}\n  method: delete\n  operationId: cancelJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /job/{jobId}/metadata\n  method: get\n  operationId: getJobMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /batch\n  method: post\n  operationId: submitBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /batch/{jobId}\n  method: get\n  operationId: getBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /batch/{jobId}\n  method: delete\n  operationId: cancelBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /crawl\n  method: post\n  operationId: submitCrawl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /crawl/{jobId}\n  method: get\n  operationId: getCrawl\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /crawl/{jobId}\n  method: delete\n  operationId: cancelCrawl\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /map\n  method: post\n  operationId: mapSite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /extract\n  method: post\n  operationId: extractStructuredData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n \
  \   token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /search\n  method: post\n  operationId: searchWeb\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /index\n  method: post\n  operationId: indexContent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /semantic-search\n  method: post\n  operationId: searchSemanticIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/deliveries/{deliveryId}/replay\n  method: post\n  operationId:\
  \ replayWebhookDelivery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /credits\n  method: get\n  operationId: getCredits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feedback\n  method: post\n  operationId: submitFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitors\n  method: post\n  operationId: createMonitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitors\n  method: get\n  operationId: listMonitors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitors/{monitorId}\n  method: get\n  operationId: getMonitor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitors/{monitorId}\n  method: patch\n  operationId: updateMonitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitors/{monitorId}\n\
  \  method: delete\n  operationId: deleteMonitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitors/{monitorId}/rotate-secret\n  method: post\n  operationId: rotateMonitorWebhookSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitors/{monitorId}/test-webhook\n  method: post\n  operationId: testMonitorWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitors/{monitorId}/run\n  method: post\n  operationId: runMonitorNow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitors/{monitorId}/runs\n  method: get\n  operationId: listMonitorRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/deliveries\n  method: get\n  operationId: listWebhookDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/deliveries/{deliveryId}\n  method:\
  \ get\n  operationId: getWebhookDelivery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /screenshot/signed\n  method: get\n  operationId: getSignedScreenshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /crawl-schedules\n  method: post\n  operationId: createCrawlSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /crawl-schedules\n  method: get\n  operationId: listCrawlSchedules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /crawl-schedules/{scheduleId}\n\
  \  method: get\n  operationId: getCrawlSchedule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /crawl-schedules/{scheduleId}\n  method: patch\n  operationId: updateCrawlSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /crawl-schedules/{scheduleId}\n  method: delete\n  operationId: deleteCrawlSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/domscout-io/agentic-access/domscout-io-agentic-access.yml
summary_line: 39 operations · 21 acting · 1 human-in-the-loop
tags:
- Company
- Browser Automation
- Screenshots
- Web Scraping
- Markdown
- Crawling
- AI Agents
- MCP
- Web Monitoring
- Headless Chrome
---
