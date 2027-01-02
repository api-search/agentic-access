---
acting_count: 20
action_class_counts:
  acting: 20
  connected: 14
api_specs:
- filename: exgo-io-ai-api-openapi.yml
  format: yaml
  label: EX & GO AI API
  slug: exgo-io-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exgo-io/openapi/exgo-io-ai-api-openapi.yml
- filename: exgo-io-categories-api-openapi.yml
  format: yaml
  label: EX & GO Categories API
  slug: exgo-io-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exgo-io/openapi/exgo-io-categories-api-openapi.yml
- filename: exgo-io-listings-api-openapi.yml
  format: yaml
  label: EX & GO Listings API
  slug: exgo-io-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exgo-io/openapi/exgo-io-listings-api-openapi.yml
- filename: exgo-io-live-api-openapi.yml
  format: yaml
  label: EX & GO Live API
  slug: exgo-io-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exgo-io/openapi/exgo-io-live-api-openapi.yml
- filename: exgo-io-me-api-openapi.yml
  format: yaml
  label: EX & GO Me API
  slug: exgo-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exgo-io/openapi/exgo-io-me-api-openapi.yml
- filename: exgo-io-partner-api-openapi.yml
  format: yaml
  label: EX & GO Partner API
  slug: exgo-io-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exgo-io/openapi/exgo-io-partner-api-openapi.yml
- filename: exgo-io-suggest-api-openapi.yml
  format: yaml
  label: EX & GO Suggest API
  slug: exgo-io-suggest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exgo-io/openapi/exgo-io-suggest-api-openapi.yml
consequence_counts:
  physical: 1
  read: 14
  safety-critical: 1
  write: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: EX & GO Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/ai/campaigns/schedule-executor/retry-failed
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /api/v1/listings/{id}
operation_count: 34
overview: 'EX & GO exposes 34 API operations that an AI agent could call, of which 20 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read, 18 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: EX & GO
provider_slug: exgo-io
slug: exgo-io-agentic-access
source_filename: exgo-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/exgo-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 34\n  by_action_class:\n    connected: 14\n    acting: 20\n  by_consequence:\n    read: 14\n    write: 18\n    physical: 1\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v1/listings\n  method: get\n  operationId: getApiV1Listings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/listings\n  method: post\n  operationId: postApiV1Listings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/listings/{id}\n  method: get\n  operationId: getApiV1ListingsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/listings/{id}\n  method: patch\n  operationId: patchApiV1ListingsById\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/listings/{id}\n  method: delete\n  operationId: deleteApiV1ListingsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/live\n  method: get\n  operationId: getApiV1Live\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/live/{id}\n  method: get\n  operationId: getApiV1LiveById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/categories\n  method: get\n  operationId: getApiV1Categories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/suggest\n  method: get\n  operationId: getApiV1Suggest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/partner\n  method: get\n  operationId: getApiV1Partner\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/listings\n  method: get\n  operationId: getApiV1MeListings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/shop\n  method: get\n  operationId: getApiV1MeShop\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me/shop\n  method: put\n  operationId: putApiV1MeShop\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /api/v1/ai/campaigns\n  method: get\n  operationId: getApiV1AiCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ai/campaigns\n  method: post\n  operationId: postApiV1AiCampaigns\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/ai/campaigns/{id}\n  method: get\n  operationId: getApiV1AiCampaignsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ai/campaigns/{id}\n  method: delete\n  operationId: deleteApiV1AiCampaignsById\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/ai/campaigns/{id}/plan-topics\n  method: post\n  operationId: postApiV1AiCampaignsByIdPlanTopics\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/ai/campaigns/{id}/topics/{topicIndex}/questions\n  method: post\n  operationId: postApiV1AiCampaignsByIdTopicsByTopicIndexQuestions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/v1/ai/campaigns/{id}/items/{itemId}/publish\n  method: post\n  operationId: postApiV1AiCampaignsByIdItemsByItemIdPublish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/ai/campaigns/{id}/items/{itemId}/regenerate\n  method: post\n  operationId: postApiV1AiCampaignsByIdItemsByItemIdRegenerate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/ai/campaigns/{id}/items/{itemId}/complete\n  method: post\n  operationId: postApiV1AiCampaignsByIdItemsByItemIdComplete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/ai/campaigns/{id}/finalize\n  method: post\n  operationId: postApiV1AiCampaignsByIdFinalize\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/ai/campaigns/{id}/schedule\n  method: post\n  operationId: postApiV1AiCampaignsByIdSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/v1/ai/campaigns/{id}/languages\n  method: post\n  operationId: postApiV1AiCampaignsByIdLanguages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/ai/campaigns/{id}/budget\n  method: post\n  operationId: postApiV1AiCampaignsByIdBudget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/ai/campaigns/{id}/bulk-status\n  method: post\n  operationId: postApiV1AiCampaignsByIdBulkStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n  \
  \  subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/ai/campaigns/ai-model\n  method: post\n  operationId: postApiV1AiCampaignsAiModel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/ai/campaigns/suggestions\n  method: get\n  operationId: getApiV1AiCampaignsSuggestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ai/campaigns/incomplete-articles\n  method: get\n  operationId: getApiV1AiCampaignsIncompleteArticles\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ai/campaigns/schedule-executor\n  method: get\n  operationId: getApiV1AiCampaignsScheduleExecutor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ai/campaigns/schedule-executor/run\n  method: post\n  operationId: postApiV1AiCampaignsScheduleExecutorRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/ai/campaigns/schedule-executor/retry-failed\n  method: post\n  operationId: postApiV1AiCampaignsScheduleExecutorRetryFailed\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/ai/stream\n  method: post\n  operationId: postApiV1AiStream\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/exgo-io/agentic-access/exgo-io-agentic-access.yml
summary_line: 34 operations · 20 acting · 1 human-in-the-loop
tags:
- Company
- Classifieds
- Marketplace
- E-Commerce
- Listings
- MCP
- Ukraine
- Europe
---
