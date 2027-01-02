---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 34
api_specs:
- filename: makerradar-io-account-api-openapi.yml
  format: yaml
  label: MakerRadar Account API
  slug: makerradar-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-account-api-openapi.yml
- filename: makerradar-io-billing-api-openapi.yml
  format: yaml
  label: MakerRadar Billing API
  slug: makerradar-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-billing-api-openapi.yml
- filename: makerradar-io-blog-api-openapi.yml
  format: yaml
  label: MakerRadar Blog API
  slug: makerradar-io-blog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-blog-api-openapi.yml
- filename: makerradar-io-categories-api-openapi.yml
  format: yaml
  label: MakerRadar Categories API
  slug: makerradar-io-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-categories-api-openapi.yml
- filename: makerradar-io-collections-api-openapi.yml
  format: yaml
  label: MakerRadar Collections API
  slug: makerradar-io-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-collections-api-openapi.yml
- filename: makerradar-io-drafts-api-openapi.yml
  format: yaml
  label: MakerRadar Drafts API
  slug: makerradar-io-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-drafts-api-openapi.yml
- filename: makerradar-io-honors-api-openapi.yml
  format: yaml
  label: MakerRadar Honors API
  slug: makerradar-io-honors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-honors-api-openapi.yml
- filename: makerradar-io-launches-api-openapi.yml
  format: yaml
  label: MakerRadar Launches API
  slug: makerradar-io-launches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-launches-api-openapi.yml
- filename: makerradar-io-makers-api-openapi.yml
  format: yaml
  label: MakerRadar Makers API
  slug: makerradar-io-makers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-makers-api-openapi.yml
- filename: makerradar-io-products-api-openapi.yml
  format: yaml
  label: MakerRadar Products API
  slug: makerradar-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-products-api-openapi.yml
- filename: makerradar-io-reference-api-openapi.yml
  format: yaml
  label: MakerRadar Reference API
  slug: makerradar-io-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-reference-api-openapi.yml
- filename: makerradar-io-reports-api-openapi.yml
  format: yaml
  label: MakerRadar Reports API
  slug: makerradar-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-reports-api-openapi.yml
- filename: makerradar-io-taxonomy-api-openapi.yml
  format: yaml
  label: MakerRadar Taxonomy API
  slug: makerradar-io-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-taxonomy-api-openapi.yml
- filename: makerradar-io-tools-api-openapi.yml
  format: yaml
  label: MakerRadar Tools API
  slug: makerradar-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-tools-api-openapi.yml
consequence_counts:
  physical: 3
  read: 34
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MakerRadar Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /agent/token
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /me/checkouts
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /me/listings/{id}/launch
operation_count: 48
overview: 'MakerRadar exposes 48 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 34 read, 11 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MakerRadar
provider_slug: makerradar-io
slug: makerradar-io-agentic-access
source_filename: makerradar-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/makerradar-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 48\n  by_action_class:\n    connected: 34\n    acting: 14\n  by_consequence:\n    read: 34\n    write: 11\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /products\n  method: get\n  operationId: listProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/{slug}\n  method: get\n  operationId: getProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/{slug}/alternatives\n\
  \  method: get\n  operationId: listProductAlternatives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /categories\n  method: get\n  operationId: listCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /launches/current\n  method: get\n  operationId: listCurrentLaunches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /launches/{week}\n  method: get\n  operationId: getLaunchWeek\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/listings\n  method: get\n  operationId: listMyListings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/listings\n  method: post\n  operationId: submitMyListing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/listings/{id}\n  method: get\n  operationId: getMyListing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/listings/{id}\n  method: patch\n  operationId: updateMyListing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/listings/{id}/launch\n  method: get\n  operationId: getLaunchOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/listings/{id}/launch\n  method: post\n  operationId: chooseLaunch\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/listings/{id}/ownership\n  method: post\n  operationId: startOwnershipCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/listings/{id}/ownership/verify\n  method: post\n  operationId: verifyOwnership\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/listings/{id}/images\n  method: post\n  operationId: addListingImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/listing-options\n  method: get\n  operationId: getListingOptions\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/listings/{id}/answers\n  method: put\n  operationId: setQuickAnswers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/listings/{id}/images/{photoId}\n  method: delete\n  operationId: removeListingPhoto\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/listings/{id}/images/{photoId}/cover\n  method: post\n  operationId: setListingCover\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/listings/{id}/badge\n  method: get\n  operationId: getBadgeSnippet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pricing\n  method: get\n  operationId: getPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /perks\n  method: get\n  operationId: getPerks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/checkouts\n  method: post\n  operationId: startCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/orders\n  method: get\n  operationId: listMyOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/connect\n  method: post\n  operationId: startAgentConnect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/token\n  method: post\n  operationId: finishAgentConnect\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /drafts\n  method: post\n  operationId: createDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags\n  method: get\n  operationId: listTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /technologies\n  method: get\n  operationId: listTechnologies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /facets\n  method:\
  \ get\n  operationId: listFacets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /countries\n  method: get\n  operationId: listCountries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collections\n  method: get\n  operationId: listCollections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collections/{slug}\n  method: get\n  operationId: getCollection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /makers\n  method: get\n  operationId: listMakers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /makers/{handle}\n  method: get\n  operationId: getMaker\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /launches\n  method: get\n  operationId: listLaunchWeeks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports\n  method: get\n  operationId: listReports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports/{month}\n  method: get\n  operationId: getReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /honors\n  method: get\n  operationId: listHonors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /honors/{slug}\n  method: get\n  operationId: getHonor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /glossary\n  method: get\n  operationId: listGlossary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /posts\n  method: get\n  operationId: listPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /posts/{slug}\n  method: get\n  operationId: getPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /directories\n  method: get\n  operationId: listDirectories\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools\n  method: get\n  operationId: listTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/{tool}\n  method: post\n  operationId: runTool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /compare/{pair}\n  method: get\n  operationId: compareProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/makerradar-io/agentic-access/makerradar-io-agentic-access.yml
summary_line: 48 operations · 14 acting
tags:
- Company
- Product Launches
- Startup Directory
- Software-as-a-Service
- Developer Tools
- Community
- MCP
---
