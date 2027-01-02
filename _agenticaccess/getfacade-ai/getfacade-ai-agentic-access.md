---
acting_count: 20
action_class_counts:
  acting: 20
  connected: 26
api_specs:
- filename: getfacade-ai-account-api-openapi.yml
  format: yaml
  label: GetFacade Account API
  slug: getfacade-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfacade-ai/openapi/getfacade-ai-account-api-openapi.yml
- filename: getfacade-ai-albums-api-openapi.yml
  format: yaml
  label: GetFacade Albums API
  slug: getfacade-ai-albums-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfacade-ai/openapi/getfacade-ai-albums-api-openapi.yml
- filename: getfacade-ai-buildings-api-openapi.yml
  format: yaml
  label: GetFacade Buildings API
  slug: getfacade-ai-buildings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfacade-ai/openapi/getfacade-ai-buildings-api-openapi.yml
- filename: getfacade-ai-designs-api-openapi.yml
  format: yaml
  label: GetFacade Designs API
  slug: getfacade-ai-designs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfacade-ai/openapi/getfacade-ai-designs-api-openapi.yml
- filename: getfacade-ai-estimates-api-openapi.yml
  format: yaml
  label: GetFacade Estimates API
  slug: getfacade-ai-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfacade-ai/openapi/getfacade-ai-estimates-api-openapi.yml
- filename: getfacade-ai-feedback-api-openapi.yml
  format: yaml
  label: GetFacade Feedback API
  slug: getfacade-ai-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfacade-ai/openapi/getfacade-ai-feedback-api-openapi.yml
- filename: getfacade-ai-jobs-api-openapi.yml
  format: yaml
  label: GetFacade Jobs API
  slug: getfacade-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfacade-ai/openapi/getfacade-ai-jobs-api-openapi.yml
- filename: getfacade-ai-reference-api-openapi.yml
  format: yaml
  label: GetFacade Reference API
  slug: getfacade-ai-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfacade-ai/openapi/getfacade-ai-reference-api-openapi.yml
- filename: getfacade-ai-renders-api-openapi.yml
  format: yaml
  label: GetFacade Renders API
  slug: getfacade-ai-renders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfacade-ai/openapi/getfacade-ai-renders-api-openapi.yml
- filename: getfacade-ai-views-api-openapi.yml
  format: yaml
  label: GetFacade Views API
  slug: getfacade-ai-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfacade-ai/openapi/getfacade-ai-views-api-openapi.yml
- filename: getfacade-ai-wallet-api-openapi.yml
  format: yaml
  label: GetFacade Wallet API
  slug: getfacade-ai-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfacade-ai/openapi/getfacade-ai-wallet-api-openapi.yml
consequence_counts:
  physical: 3
  read: 26
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: GetFacade Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /concepts/{concept}/album/generate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /projects/{project}/concepts/{concept}/estimates
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /tokens/purchase
operation_count: 46
overview: 'GetFacade exposes 46 API operations that an AI agent could call, of which 20 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 26 read, 17 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GetFacade
provider_slug: getfacade-ai
slug: getfacade-ai-agentic-access
source_filename: getfacade-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/getfacade-ai-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 46\n  by_action_class:\n    acting: 20\n    connected: 26\n  by_consequence:\n    write: 17\n    read: 26\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /projects\n  method: post\n  operationId: createBuilding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - agent\n- path: /projects/{project}/uploads\n  method: get\n  operationId: listUploads\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n- path: /projects/{project}/uploads\n  method: post\n  operationId: registerUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - agent\n- path: /projects/{project}/uploads/{upload}/confirm\n  method: post\n  operationId: confirmUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - agent\n- path: /projects/{project}/uploads/{upload}\n\
  \  method: get\n  operationId: getUpload\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n- path: /projects/{project}/uploads/{upload}/promote\n  method: post\n  operationId: promoteUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - agent\n- path: /projects/{project}/angles\n  method: get\n  operationId: listViews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n- path: /projects/{project}/angles\n  method: post\n  operationId: registerView\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - agent\n- path: /angles/{angle}/confirm\n  method: post\n  operationId: confirmView\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - agent\n- path: /angles/{angle}/validation\n  method: get\n  operationId: getViewValidation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n- path: /projects/{project}/concepts\n  method: get\n  operationId: listDesigns\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n- path: /projects/{project}/concepts\n  method: post\n  operationId: createDesign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - agent\n- path: /concepts/{concept}/angles\n  method: get\n  operationId: listDesignViews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n- path: /concepts/{concept}/angles/{conceptAngle}/renders\n  method: post\n  operationId: startRender\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - agent\n- path: /renders/{render}\n  method: get\n  operationId: getRender\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n- path: /renders/{render}\n  method: delete\n  operationId: deleteRender\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - agent\n- path: /renders/{render}/download\n  method: get\n  operationId: downloadRender\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n    scope:\n    - agent\n- path: /projects/{project}/concepts/{concept}\n  method: get\n  operationId: showDesign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n- path: /projects/{project}/concepts/{concept}\n  method: delete\n  operationId: deleteDesign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - agent\n- path: /projects/{project}/concepts/{concept}/estimates\n  method: post\n  operationId: orderEstimate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n   \
  \ escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - agent\n- path: /estimates/{estimate}\n  method: get\n  operationId: getEstimate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n- path: /estimates/{estimate}/regenerate\n  method: post\n  operationId: regenerateEstimate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - agent\n- path: /concepts/{concept}/album\n  method: get\n  operationId: listAlbums\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n    scope:\n    - agent\n- path: /concepts/{concept}/album/generate\n  method: post\n  operationId: orderAlbum\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - agent\n- path: /renders/{render}/upscale\n  method: post\n  operationId: upscaleRender\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - agent\n- path: /projects/{project}\n  method: delete\n  operationId: deleteBuilding\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - agent\n- path: /estimates/{estimate}/items\n  method: post\n  operationId: addEstimateLine\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - agent\n- path: /estimates/{estimate}/items/{item}\n  method: patch\n  operationId: updateEstimateLine\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  \    scope:\n    - agent\n- path: /estimates/{estimate}/items/{item}\n  method: delete\n  operationId: deleteEstimateLine\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - agent\n- path: /catalog/brands\n  method: get\n  operationId: listBrands\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n- path: /catalog/categories\n  method: get\n  operationId: listProductCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n- path: /catalog/lines\n  method: get\n  operationId: listProductLines\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n- path: /catalog/products\n  method: get\n  operationId: listProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n- path: /palettes\n  method: get\n  operationId: listPalettes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n- path: /styles\n  method: get\n  operationId: listStyles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n- path: /materials\n  method: get\n  operationId: listMaterials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n- path: /output-styles\n  method: get\n  operationId: listOutputStyles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n- path: /currencies\n  method: get\n  operationId: listCurrencies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n- path: /renders/token-prices\n  method: get\n  operationId: listRenderTokenPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n- path: /queue/status\n  method: get\n  operationId: showQueueStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n- path: /user\n  method: get\n  operationId: showAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n- path: /tokens/packages\n  method: get\n  operationId: listTokenPackages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n- path: /tokens/purchase\n  method: post\n  operationId: buyTokens\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - agent\n- path: /history\n  method: get\n  operationId:\
  \ listJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n- path: /tokens/balance\n  method: get\n  operationId: getBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - agent\n- path: /feedback\n  method: post\n  operationId: reportProblem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - agent\n"
source_yaml_url: https://artifacts.apis.io/getfacade-ai/agentic-access/getfacade-ai-agentic-access.yml
summary_line: 46 operations · 20 acting
tags:
- Company
- Artificial Intelligence
- Architecture
- Real Estate
- Design
---
