---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 24
api_specs:
- filename: fetchx-ai-batches-api-openapi.yml
  format: yaml
  label: FetchX Batches API
  slug: fetchx-ai-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchx-ai/openapi/fetchx-ai-batches-api-openapi.yml
- filename: fetchx-ai-browser-sessions-api-openapi.yml
  format: yaml
  label: FetchX Browser sessions API
  slug: fetchx-ai-browser-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchx-ai/openapi/fetchx-ai-browser-sessions-api-openapi.yml
- filename: fetchx-ai-captchas-api-openapi.yml
  format: yaml
  label: FetchX Captchas API
  slug: fetchx-ai-captchas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchx-ai/openapi/fetchx-ai-captchas-api-openapi.yml
- filename: fetchx-ai-feedback-api-openapi.yml
  format: yaml
  label: FetchX Feedback API
  slug: fetchx-ai-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchx-ai/openapi/fetchx-ai-feedback-api-openapi.yml
- filename: fetchx-ai-fetch-api-openapi.yml
  format: yaml
  label: FetchX Fetch API
  slug: fetchx-ai-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchx-ai/openapi/fetchx-ai-fetch-api-openapi.yml
- filename: fetchx-ai-logins-api-openapi.yml
  format: yaml
  label: FetchX Logins API
  slug: fetchx-ai-logins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchx-ai/openapi/fetchx-ai-logins-api-openapi.yml
- filename: fetchx-ai-service-api-openapi.yml
  format: yaml
  label: FetchX Service API
  slug: fetchx-ai-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchx-ai/openapi/fetchx-ai-service-api-openapi.yml
- filename: fetchx-ai-usage-api-openapi.yml
  format: yaml
  label: FetchX Usage API
  slug: fetchx-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchx-ai/openapi/fetchx-ai-usage-api-openapi.yml
consequence_counts:
  physical: 2
  read: 24
  safety-critical: 1
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: FetchX Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/me
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/estimate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/feedback
operation_count: 37
overview: 'FetchX exposes 37 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read, 10 write, 2 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FetchX
provider_slug: fetchx-ai
slug: fetchx-ai-agentic-access
source_filename: fetchx-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: generated\nsource: openapi/fetchx-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 37\n  by_action_class:\n    connected: 24\n    acting: 13\n  by_consequence:\n    read: 24\n    write: 10\n    physical: 2\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/fetch\n  method: post\n  operationId: createFetch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fetch\n  method: get\n  operationId: listFetches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fetch/{id}\n\
  \  method: get\n  operationId: getFetch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fetch/{id}\n  method: delete\n  operationId: deleteFetch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fetch/{id}/next\n  method: post\n  operationId: createNextPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fetch/{id}/content\n  method: get\n  operationId: getFetchContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fetch/{id}/screenshot\n\
  \  method: get\n  operationId: getFetchScreenshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/estimate\n  method: post\n  operationId: createEstimate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/balance\n  method: get\n  operationId: getBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/prices\n  method: get\n  operationId: getPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/batches\n  method: post\n  operationId: createBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/batches\n  method: get\n  operationId: listBatches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/batches/{id}\n\
  \  method: get\n  operationId: getBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/batches/{id}/items\n  method: get\n  operationId: listBatchItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/batches/{id}/cancel\n  method: post\n  operationId: cancelBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fetch/{id}/network\n  method: get\n  operationId: listFetchNetwork\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fetch/{id}/network.har\n\
  \  method: get\n  operationId: getFetchNetworkHar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fetch/{id}/network/{index}\n  method: get\n  operationId: getFetchNetworkCall\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fetch/{id}/network/{index}/body\n  method: get\n  operationId: getFetchNetworkCallBody\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me\n  method: delete\n  operationId: revokeMe\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/feedback\n  method: post\n  operationId: sendFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/feedback/{id}\n  method: get\n  operationId: getFeedback\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/logins\n  method: get\n  operationId: listLogins\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/logins\n  method: post\n  operationId: createLogin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/logins/{id}\n  method: get\n  operationId: getLogin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/logins/{id}\n  method: patch\n  operationId: updateLogin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/logins/{id}\n \
  \ method: delete\n  operationId: deleteLogin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/browser-sessions\n  method: post\n  operationId: createBrowserSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/browser-sessions\n  method: get\n  operationId: listBrowserSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/browser-sessions/{id}\n  method: get\n  operationId: getBrowserSession\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/browser-sessions/{id}\n  method: delete\n  operationId: closeBrowserSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/browser-sessions/{id}/fill\n  method: post\n  operationId: fillBrowserSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/captchas\n  method: post\n  operationId: createCaptcha\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/captchas/{id}\n  method: get\n  operationId: getCaptcha\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/fetchx-ai/agentic-access/fetchx-ai-agentic-access.yml
summary_line: 37 operations · 13 acting · 1 human-in-the-loop
tags:
- Company
- Web Scraping
- Artificial Intelligence
- Data
---
