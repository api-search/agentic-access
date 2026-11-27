---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 30
api_specs:
- filename: contextdev-brand-intelligence-api-openapi.yml
  format: yaml
  label: Context.dev Brand Intelligence API
  slug: contextdev-brand-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextdev/openapi/contextdev-brand-intelligence-api-openapi.yml
- filename: contextdev-monitors-api-openapi.yml
  format: yaml
  label: Context.dev Monitors API
  slug: contextdev-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextdev/openapi/contextdev-monitors-api-openapi.yml
- filename: contextdev-parsing-api-openapi.yml
  format: yaml
  label: Context.dev Parsing API
  slug: contextdev-parsing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextdev/openapi/contextdev-parsing-api-openapi.yml
- filename: contextdev-people-api-openapi.yml
  format: yaml
  label: Context.dev People API
  slug: contextdev-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextdev/openapi/contextdev-people-api-openapi.yml
- filename: contextdev-utility-api-openapi.yml
  format: yaml
  label: Context.dev Utility API
  slug: contextdev-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextdev/openapi/contextdev-utility-api-openapi.yml
- filename: contextdev-web-extraction-api-openapi.yml
  format: yaml
  label: Context.dev Web Extraction API
  slug: contextdev-web-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextdev/openapi/contextdev-web-extraction-api-openapi.yml
- filename: contextdev-web-scraping-api-openapi.yml
  format: yaml
  label: Context.dev Web Scraping API
  slug: contextdev-web-scraping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextdev/openapi/contextdev-web-scraping-api-openapi.yml
- filename: contextdev-agent-feedback-api-openapi.yml
  format: yaml
  label: Context.dev Agent Feedback API
  slug: contextdev-agent-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextdev/openapi/contextdev-agent-feedback-api-openapi.yml
- filename: contextdev-answers-api-openapi.yml
  format: yaml
  label: Context.dev Answers API
  slug: contextdev-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextdev/openapi/contextdev-answers-api-openapi.yml
- filename: contextdev-batches-api-openapi.yml
  format: yaml
  label: Context.dev Batches API
  slug: contextdev-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextdev/openapi/contextdev-batches-api-openapi.yml
- filename: contextdev-browser-profiles-api-openapi.yml
  format: yaml
  label: Context.dev Browser Profiles API
  slug: contextdev-browser-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextdev/openapi/contextdev-browser-profiles-api-openapi.yml
- filename: contextdev-logs-api-openapi.yml
  format: yaml
  label: Context.dev Logs API
  slug: contextdev-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextdev/openapi/contextdev-logs-api-openapi.yml
- filename: contextdev-news-api-openapi.yml
  format: yaml
  label: Context.dev News API
  slug: contextdev-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextdev/openapi/contextdev-news-api-openapi.yml
- filename: contextdev-usage-api-openapi.yml
  format: yaml
  label: Context.dev Usage API
  slug: contextdev-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextdev/openapi/contextdev-usage-api-openapi.yml
- filename: contextdev-webhooks-api-openapi.yml
  format: yaml
  label: Context.dev Webhooks API
  slug: contextdev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contextdev/openapi/contextdev-webhooks-api-openapi.yml
consequence_counts:
  read: 30
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Context.dev Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 47
overview: 'Context.dev exposes 47 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 30 read and 17 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Context.dev
provider_slug: contextdev
slug: contextdev-agentic-access
source_filename: contextdev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/contextdev-agent-feedback-api-openapi.yml, openapi/contextdev-answers-api-openapi.yml,\n  openapi/contextdev-batches-api-openapi.yml, openapi/contextdev-brand-intelligence-api-openapi.yml,\n  openapi/contextdev-browser-profiles-api-openapi.yml, openapi/contextdev-logs-api-openapi.yml,\n  openapi/contextdev-monitors-api-openapi.yml, openapi/contextdev-news-api-openapi.yml, openapi/contextdev-parsing-api-openapi.yml,\n  openapi/contextdev-people-api-openapi.yml, openapi/contextdev-usage-api-openapi.yml, openapi/contextdev-utility-api-openapi.yml,\n  openapi/contextdev-web-extraction-api-openapi.yml, openapi/contextdev-web-scraping-api-openapi.yml,\n  openapi/contextdev-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\n\
  summary:\n  operations: 47\n  by_action_class:\n    acting: 17\n    connected: 30\n  by_consequence:\n    write: 17\n    read: 30\n  human_in_the_loop_required: 0\noperations:\n- path: /feedback\n  method: post\n  operationId: submitFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /web/answers\n  method: post\n  operationId: postWebAnswers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /batch/submit\n  method: post\n  operationId: submitBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /batch/list\n  method: get\n  operationId: listBatches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /batch/{batch_id}\n  method: get\n  operationId: getBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /batch/{batch_id}\n  method: delete\n  operationId: deleteBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /batch/{batch_id}/results\n\
  \  method: get\n  operationId: getBatchResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /batch/{batch_id}/cancel\n  method: post\n  operationId: cancelBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brand/retrieve\n  method: post\n  operationId: postBrandRetrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brand/search\n  method: get\n  operationId: getBrandSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /org/browser/profiles\n\
  \  method: get\n  operationId: listProfiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /org/logs\n  method: get\n  operationId: listLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /org/logs/{request_id}\n  method: get\n  operationId: getLog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitors\n  method: post\n  operationId: createMonitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitors\n  method: get\n  operationId:\
  \ listMonitors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitors/{monitor_id}\n  method: get\n  operationId: getMonitor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitors/{monitor_id}\n  method: patch\n  operationId: updateMonitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitors/{monitor_id}\n  method: delete\n  operationId: deleteMonitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitors/{monitor_id}/runs\n  method: get\n  operationId: listMonitorRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitors/{monitor_id}/runs/{run_id}\n  method: get\n  operationId: getMonitorRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitors/{monitor_id}/changes\n  method: get\n  operationId: listMonitorChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitors/runs\n  method: get\n  operationId: listAccountRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /monitors/credit-usage\n  method: get\n  operationId: listMonitorCreditUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitors/limits\n  method: get\n  operationId: getMonitorLimits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitors/changes\n  method: get\n  operationId: listChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitors/changes/{change_id}\n  method: get\n  operationId: getChange\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitors/{monitor_id}/run\n  method: post\n  operationId: runMonitorNow\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitors/{monitor_id}/webhook/rotate-secret\n  method: post\n  operationId: rotateMonitorWebhookSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /news/search\n  method: post\n  operationId: postNewsSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /parse\n  method: post\n  operationId: postParse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /people/enrich\n  method: post\n  operationId: postPeopleEnrich\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /org/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /org/usage/history\n  method: get\n  operationId: getUsageHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /utility/prefetch\n\
  \  method: post\n  operationId: postUtilityPrefetch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /web/extract\n  method: post\n  operationId: postWebExtract\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /web/styleguide\n  method: get\n  operationId: getWebStyleguide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /web/fonts\n  method: get\n  operationId: getWebFonts\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /web/naics\n  method: get\n  operationId: getWebNaics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /web/sic\n  method: get\n  operationId: getWebSic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /web/scrape\n  method: post\n  operationId: scrapeWeb\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /web/urls\n  method: get\n  operationId: getWebUrls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /web/crawl\n  method: post\n  operationId: postWebCrawl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /web/search\n  method: post\n  operationId: postWebSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/deliveries\n  method: post\n  operationId: listWebhookDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/deliveries/{delivery_id}\n  method: get\n  operationId: getWebhookDelivery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/deliveries/{delivery_id}/attempts\n  method: get\n  operationId: listWebhookDeliveryAttempts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/deliveries/{delivery_id}/retry\n  method: post\n  operationId: retryWebhookDelivery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/contextdev/agentic-access/contextdev-agentic-access.yml
summary_line: 47 operations · 17 acting
tags:
- Web Scraping
- Brand Intelligence
- Data Enrichment
- AI Agents
- Web Data
- Classification
- Website Monitoring
- Company Data
- Developer Tools
- A2A
---
