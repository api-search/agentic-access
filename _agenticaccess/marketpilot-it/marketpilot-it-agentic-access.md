---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 31
api_specs:
- filename: marketpilot-it-orders-api-openapi.yml
  format: yaml
  label: MarketPilot Orders API
  slug: marketpilot-it-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketpilot-it/openapi/marketpilot-it-orders-api-openapi.yml
- filename: marketpilot-it-point-api-openapi.yml
  format: yaml
  label: MarketPilot Point API
  slug: marketpilot-it-point-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketpilot-it/openapi/marketpilot-it-point-api-openapi.yml
- filename: marketpilot-it-press-api-openapi.yml
  format: yaml
  label: MarketPilot Press API
  slug: marketpilot-it-press-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketpilot-it/openapi/marketpilot-it-press-api-openapi.yml
- filename: marketpilot-it-products-api-openapi.yml
  format: yaml
  label: MarketPilot Products API
  slug: marketpilot-it-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketpilot-it/openapi/marketpilot-it-products-api-openapi.yml
- filename: marketpilot-it-public-api-openapi.yml
  format: yaml
  label: MarketPilot Public API
  slug: marketpilot-it-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketpilot-it/openapi/marketpilot-it-public-api-openapi.yml
- filename: marketpilot-it-search-places-api-openapi.yml
  format: yaml
  label: MarketPilot Search Places API
  slug: marketpilot-it-search-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketpilot-it/openapi/marketpilot-it-search-places-api-openapi.yml
- filename: marketpilot-it-support-api-openapi.yml
  format: yaml
  label: MarketPilot Support API
  slug: marketpilot-it-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketpilot-it/openapi/marketpilot-it-support-api-openapi.yml
- filename: marketpilot-it-tools-api-openapi.yml
  format: yaml
  label: MarketPilot Tools API
  slug: marketpilot-it-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketpilot-it/openapi/marketpilot-it-tools-api-openapi.yml
consequence_counts:
  physical: 7
  read: 31
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MarketPilot Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/quote
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /point/charge-requests
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /point/charge-requests/{chargeRequestId}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /press/order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/public/ai-checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/public/ai-signup/send-code
operation_count: 47
overview: 'MarketPilot exposes 47 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 31 read, 9 write, and 7 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MarketPilot
provider_slug: marketpilot-it
slug: marketpilot-it-agentic-access
source_filename: marketpilot-it-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/marketpilot-it-ai-openapi.json, openapi/marketpilot-it-tools-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 47\n  by_action_class:\n    connected: 31\n    acting: 16\n  by_consequence:\n    read: 31\n    physical: 7\n    write: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/public/press-media\n  method: get\n  operationId: getPublicPressMedia\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/public/ai-catalog\n  method: get\n  operationId: getPublicCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/public/ai-checkout\n  method: post\n  operationId: createCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/public/ai-checkout/{checkoutToken}\n  method: get\n  operationId: getCheckoutStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/public/ai-signup/send-code\n  method: post\n  operationId: sendSignupCode\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/public/ai-signup\n  method: post\n  operationId: signUp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/public/ai-inquiry\n  method: post\n  operationId: submitInquiry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/public/ai-forms\n  method: get\n  operationId: listPublicForms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /products\n  method: get\n  operationId: listProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/{productId}\n  method: get\n  operationId: getProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search-places\n  method: get\n  operationId: searchPlaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /press/media\n  method: get\n  operationId: listPressMedia\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /press/recommend\n  method: post\n  operationId: recommendPressMedia\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /press/draft\n  method: post\n  operationId: draftPressRelease\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /press/quote\n  method: post\n  operationId: quotePressRelease\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /press/order\n  method: post\n  operationId: createPressRelease\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/quote\n  method: post\n  operationId: quoteOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders\n  method: post\n  operationId: createOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders\n  method: get\n  operationId: listMyOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/{orderId}\n  method: get\n  operationId: getMyOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /point/balance\n  method: get\n  operationId: getPointBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /point/charge-requests\n  method: post\n  operationId: requestPointCharge\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange:\
  \ true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /point/charge-requests\n  method: get\n  operationId: listChargeRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /point/charge-requests/{chargeRequestId}\n  method: get\n  operationId: getChargeRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /point/charge-requests/{chargeRequestId}/cancel\n  method: post\n  operationId: cancelChargeRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/public/support-profile\n  method: post\n  operationId: createSupportProfileDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/public/support-profile/matches\n  method: get\n  operationId: previewSupportProfileDraft\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /support/profile/claim\n  method: post\n  operationId: claimSupportProfileDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /support/profile/{profileId}\n  method: delete\n  operationId: deleteSupportProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /support/profile\n  method: get\n  operationId: getSupportProfiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /support/profile\n  method: put\n  operationId: saveSupportProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /support/matches\n  method: get\n  operationId: listSupportMatches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /support/programs\n  method: get\n  operationId: searchSupportPrograms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /support/programs/{programId}\n  method: get\n  operationId: getSupportProgram\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/salary\n  method: get\n  operationId: calc_salary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/social-insurance\n  method: get\n  operationId: calc_social_insurance\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/unemployment-benefit\n  method: get\n  operationId: calc_unemployment_benefit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/severance-pay\n  method: get\n  operationId: calc_severance_pay\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/hourly-wage\n  method: get\n  operationId: calc_hourly_wage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/weekly-holiday-pay\n  method: get\n  operationId: calc_weekly_holiday_pay\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/annual-leave\n  method: get\n  operationId: calc_annual_leave\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/income-tax\n  method: get\n  operationId: calc_income_tax\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/withholding-tax\n  method: get\n  operationId: calc_withholding_tax\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/vat\n  method: get\n  operationId: calc_vat\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/loan\n  method: get\n \
  \ operationId: calc_loan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/smartstore-fee\n  method: get\n  operationId: calc_smartstore_fee\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tools/coupang-fee\n  method: get\n  operationId: calc_coupang_fee\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/marketpilot-it/agentic-access/marketpilot-it-agentic-access.yml
summary_line: 47 operations · 16 acting
tags:
- Marketing
- Artificial Intelligence
- E-Commerce
- Small Business
- South Korea
---
