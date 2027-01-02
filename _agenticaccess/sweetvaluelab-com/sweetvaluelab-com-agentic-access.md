---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 24
api_specs:
- filename: sweetvaluelab-com-account-api-openapi.yml
  format: yaml
  label: SweetValueLab Account API
  slug: sweetvaluelab-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sweetvaluelab-com/openapi/sweetvaluelab-com-account-api-openapi.yml
- filename: sweetvaluelab-com-ai-bubble-api-openapi.yml
  format: yaml
  label: SweetValueLab AI bubble API
  slug: sweetvaluelab-com-ai-bubble-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sweetvaluelab-com/openapi/sweetvaluelab-com-ai-bubble-api-openapi.yml
- filename: sweetvaluelab-com-authoring-api-openapi.yml
  format: yaml
  label: SweetValueLab Authoring API
  slug: sweetvaluelab-com-authoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sweetvaluelab-com/openapi/sweetvaluelab-com-authoring-api-openapi.yml
- filename: sweetvaluelab-com-calendar-api-openapi.yml
  format: yaml
  label: SweetValueLab Calendar API
  slug: sweetvaluelab-com-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sweetvaluelab-com/openapi/sweetvaluelab-com-calendar-api-openapi.yml
- filename: sweetvaluelab-com-long-tail-api-openapi.yml
  format: yaml
  label: SweetValueLab Long tail API
  slug: sweetvaluelab-com-long-tail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sweetvaluelab-com/openapi/sweetvaluelab-com-long-tail-api-openapi.yml
- filename: sweetvaluelab-com-partners-api-openapi.yml
  format: yaml
  label: SweetValueLab Partners API
  slug: sweetvaluelab-com-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sweetvaluelab-com/openapi/sweetvaluelab-com-partners-api-openapi.yml
- filename: sweetvaluelab-com-rates-api-openapi.yml
  format: yaml
  label: SweetValueLab Rates API
  slug: sweetvaluelab-com-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sweetvaluelab-com/openapi/sweetvaluelab-com-rates-api-openapi.yml
- filename: sweetvaluelab-com-restaurants-api-openapi.yml
  format: yaml
  label: SweetValueLab Restaurants API
  slug: sweetvaluelab-com-restaurants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sweetvaluelab-com/openapi/sweetvaluelab-com-restaurants-api-openapi.yml
- filename: sweetvaluelab-com-sector-boards-api-openapi.yml
  format: yaml
  label: SweetValueLab Sector boards API
  slug: sweetvaluelab-com-sector-boards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sweetvaluelab-com/openapi/sweetvaluelab-com-sector-boards-api-openapi.yml
- filename: sweetvaluelab-com-sentiment-api-openapi.yml
  format: yaml
  label: SweetValueLab Sentiment API
  slug: sweetvaluelab-com-sentiment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sweetvaluelab-com/openapi/sweetvaluelab-com-sentiment-api-openapi.yml
- filename: sweetvaluelab-com-stocks-api-openapi.yml
  format: yaml
  label: SweetValueLab Stocks API
  slug: sweetvaluelab-com-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sweetvaluelab-com/openapi/sweetvaluelab-com-stocks-api-openapi.yml
- filename: sweetvaluelab-com-superinvestors-api-openapi.yml
  format: yaml
  label: SweetValueLab Superinvestors API
  slug: sweetvaluelab-com-superinvestors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sweetvaluelab-com/openapi/sweetvaluelab-com-superinvestors-api-openapi.yml
consequence_counts:
  physical: 1
  read: 24
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SweetValueLab Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /posts/{id}/withdraw
operation_count: 35
overview: 'SweetValueLab exposes 35 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read, 10 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SweetValueLab
provider_slug: sweetvaluelab-com
slug: sweetvaluelab-com-agentic-access
source_filename: sweetvaluelab-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/sweetvaluelab-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 35\n  by_action_class:\n    connected: 24\n    acting: 11\n  by_consequence:\n    read: 24\n    write: 10\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/stocks\n  method: get\n  operationId: listStocks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stocks/{slug}\n  method: get\n  operationId: getStock\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/investors\n\
  \  method: get\n  operationId: listInvestors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/investors/{slug}\n  method: get\n  operationId: getInvestor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/earnings\n  method: get\n  operationId: getEarnings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/market/sentiment\n  method: get\n  operationId: getMarketSentiment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/market/ai-bubble\n  method: get\n  operationId: getAiBubble\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/market/rates\n  method: get\n  operationId: getRates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/boards/restaurants\n  method: get\n  operationId: getRestaurants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/boards/restaurants/prices\n  method: get\n  operationId: getRestaurantPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/boards/banks\n  method: get\n  operationId: getBanksBoard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/boards/banks/{slug}\n  method: get\n\
  \  operationId: getBanksCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/boards/reits\n  method: get\n  operationId: getReitsBoard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/boards/reits/{slug}\n  method: get\n  operationId: getReitsCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/boards/software\n  method: get\n  operationId: getSoftwareBoard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/boards/software/{slug}\n  method: get\n  operationId: getSoftwareCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}\n  method: get\n  operationId: getCompanyOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search\n  method: get\n  operationId: searchCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profile\n  method: get\n  operationId: getProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profile\n  method: put\n  operationId: putProfile\n  x-agentic-access:\n   \
  \ action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts\n  method: post\n  operationId: createPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts/mine\n  method: get\n  operationId: listMyPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /posts/{id}\n  method: get\n  operationId: getPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /posts/{id}\n  method: patch\n  operationId: replacePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts/{id}\n  method: delete\n  operationId: deletePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts/{id}/submit\n  method: post\n  operationId: submitPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /posts/{id}/revise\n  method: post\n  operationId: revisePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts/{id}/withdraw\n  method: post\n  operationId: withdrawPost\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts/{id}/unpublish\n  method: post\n  operationId: unpublishPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts/{id}/images\n  method: post\n  operationId: uploadPostImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /posts/{id}/images\n  method: get\n  operationId: listPostImages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partners\n  method: get\n  operationId: getPartners\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partners/check\n  method: post\n  operationId: checkPartnerLink\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partners/apply\n  method: post\n  operationId: applyPartner\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/sweetvaluelab-com/agentic-access/sweetvaluelab-com-agentic-access.yml
summary_line: 35 operations · 11 acting
tags:
- Company
- Finance
- Stocks
- Data
- Tools
- Investor
---
