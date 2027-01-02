---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 15
api_specs:
- filename: lululab-billing-api-openapi.yml
  format: yaml
  label: Lululab Billing API
  slug: lululab-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lululab/openapi/lululab-billing-api-openapi.yml
- filename: lululab-creative-tasks-api-openapi.yml
  format: yaml
  label: Lululab Creative tasks API
  slug: lululab-creative-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lululab/openapi/lululab-creative-tasks-api-openapi.yml
- filename: lululab-files-and-assets-api-openapi.yml
  format: yaml
  label: Lululab Files and assets API
  slug: lululab-files-and-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lululab/openapi/lululab-files-and-assets-api-openapi.yml
- filename: lululab-getting-started-api-openapi.yml
  format: yaml
  label: Lululab Getting started API
  slug: lululab-getting-started-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lululab/openapi/lululab-getting-started-api-openapi.yml
- filename: lululab-language-models-api-openapi.yml
  format: yaml
  label: Lululab Language models API
  slug: lululab-language-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lululab/openapi/lululab-language-models-api-openapi.yml
- filename: lululab-models-and-references-api-openapi.yml
  format: yaml
  label: Lululab Models and references API
  slug: lululab-models-and-references-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lululab/openapi/lululab-models-and-references-api-openapi.yml
consequence_counts:
  read: 15
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Lululab Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 24
overview: 'Lululab exposes 24 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Lululab
provider_slug: lululab
slug: lululab-agentic-access
source_filename: lululab-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: generated\nsource: openapi/lululab-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 24\n  by_action_class:\n    acting: 9\n    connected: 15\n  by_consequence:\n    write: 9\n    read: 15\n  human_in_the_loop_required: 0\noperations:\n- path: /uploads\n  method: post\n  operationId: createUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /files\n  method: get\n  operationId: listFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/estimates\n  method: post\n  operationId: estimateCredits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/quotes\n  method: post\n  operationId: createCreditQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks\n  method: post\n  operationId: submitTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks\n\
  \  method: get\n  operationId: listTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{id}\n  method: get\n  operationId: getTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/batch\n  method: post\n  operationId: submitTaskBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/prices\n  method: get\n  operationId: getCreditPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /credits\n  method: get\n  operationId:\
  \ listCreditAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usages\n  method: get\n  operationId: listCreditUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /models/video/reliability\n  method: get\n  operationId: getVideoModelReliability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assets\n  method: get\n  operationId: listAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assets\n  method: put\n  operationId: saveAsset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assets/{id}\n  method: patch\n  operationId: updateAsset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assets/{id}\n  method: delete\n  operationId: deleteAsset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /assets/{id}\n  method: get\n  operationId: resolveAsset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /assets/{id}/content\n  method: get\n  operationId: getAssetContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /media/jobs\n  method: post\n  operationId: createMediaJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /media/jobs/{jobId}\n  method: get\n  operationId: getMediaJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /creation-references/video/{id}\n  method: get\n  operationId: getVideoReference\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /creation-references/hook/{id}\n  method: get\n  operationId: getHookReference\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/models\n  method: get\n  operationId: listLanguageModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chat/completions\n  method: post\n  operationId: createChatCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/lululab/agentic-access/lululab-agentic-access.yml
summary_line: 24 operations · 9 acting
tags:
- AI Video
- Ad Remix
- E-Commerce
- DTC Brands
- TikTok Ads
---
