---
acting_count: 20
action_class_counts:
  acting: 20
  connected: 33
api_specs:
- filename: clickwise-net-account-api-openapi.yml
  format: yaml
  label: Clickwise Account API
  slug: clickwise-net-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickwise-net/openapi/clickwise-net-account-api-openapi.yml
- filename: clickwise-net-deals-api-openapi.yml
  format: yaml
  label: Clickwise Deals API
  slug: clickwise-net-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickwise-net/openapi/clickwise-net-deals-api-openapi.yml
- filename: clickwise-net-feeds-api-openapi.yml
  format: yaml
  label: Clickwise Feeds API
  slug: clickwise-net-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickwise-net/openapi/clickwise-net-feeds-api-openapi.yml
- filename: clickwise-net-links-api-openapi.yml
  format: yaml
  label: Clickwise Links API
  slug: clickwise-net-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickwise-net/openapi/clickwise-net-links-api-openapi.yml
- filename: clickwise-net-monetize-api-openapi.yml
  format: yaml
  label: Clickwise Monetize API
  slug: clickwise-net-monetize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickwise-net/openapi/clickwise-net-monetize-api-openapi.yml
- filename: clickwise-net-news-api-openapi.yml
  format: yaml
  label: Clickwise News API
  slug: clickwise-net-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickwise-net/openapi/clickwise-net-news-api-openapi.yml
- filename: clickwise-net-offers-api-openapi.yml
  format: yaml
  label: Clickwise Offers API
  slug: clickwise-net-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickwise-net/openapi/clickwise-net-offers-api-openapi.yml
- filename: clickwise-net-onboarding-api-openapi.yml
  format: yaml
  label: Clickwise Onboarding API
  slug: clickwise-net-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickwise-net/openapi/clickwise-net-onboarding-api-openapi.yml
- filename: clickwise-net-postbacks-api-openapi.yml
  format: yaml
  label: Clickwise Postbacks API
  slug: clickwise-net-postbacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickwise-net/openapi/clickwise-net-postbacks-api-openapi.yml
- filename: clickwise-net-products-api-openapi.yml
  format: yaml
  label: Clickwise Products API
  slug: clickwise-net-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickwise-net/openapi/clickwise-net-products-api-openapi.yml
- filename: clickwise-net-programs-api-openapi.yml
  format: yaml
  label: Clickwise Programs API
  slug: clickwise-net-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickwise-net/openapi/clickwise-net-programs-api-openapi.yml
- filename: clickwise-net-public-api-openapi.yml
  format: yaml
  label: Clickwise Public API
  slug: clickwise-net-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickwise-net/openapi/clickwise-net-public-api-openapi.yml
- filename: clickwise-net-reporting-api-openapi.yml
  format: yaml
  label: Clickwise Reporting API
  slug: clickwise-net-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickwise-net/openapi/clickwise-net-reporting-api-openapi.yml
- filename: clickwise-net-subscribers-api-openapi.yml
  format: yaml
  label: Clickwise Subscribers API
  slug: clickwise-net-subscribers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickwise-net/openapi/clickwise-net-subscribers-api-openapi.yml
- filename: clickwise-net-widgets-api-openapi.yml
  format: yaml
  label: Clickwise Widgets API
  slug: clickwise-net-widgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickwise-net/openapi/clickwise-net-widgets-api-openapi.yml
consequence_counts:
  physical: 1
  read: 33
  write: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Clickwise Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /postback/test/
operation_count: 53
overview: 'Clickwise exposes 53 API operations that an AI agent could call, of which 20 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 33 read, 19 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Clickwise
provider_slug: clickwise-net
slug: clickwise-net-agentic-access
source_filename: clickwise-net-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/clickwise-net-panel-openapi.yml, openapi/clickwise-net-publisher-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 53\n  by_action_class:\n    connected: 33\n    acting: 20\n  by_consequence:\n    read: 33\n    write: 19\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/deals/\n  method: get\n  operationId: deals_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/deals/{slug}/\n  method: get\n  operationId: deals_retrieve_2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/feeds/products/\n  method: get\n  operationId: feeds_products_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/monetize/\n  method: get\n  operationId: monetize_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/monetize/apply/\n  method: post\n  operationId: monetize_apply_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/monetize/apply/email-code/\n  method: post\n  operationId: monetize_apply_email_code_create\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/monetize/links/\n  method: post\n  operationId: monetize_links_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/monetize/profile/{id}/\n  method: get\n  operationId: monetize_profile_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/monetize/profile/{id}/\n  method: patch\n  operationId: monetize_profile_partial_update\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/monetize/programs/\n  method: get\n  operationId: monetize_programs_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/monetize/requests/{id}/\n  method: get\n  operationId: monetize_requests_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/monetize/social-post/\n  method: post\n  operationId: monetize_social_post_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/news/\n  method: get\n  operationId: news_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/news/{slug}/\n  method: get\n  operationId: news_retrieve_2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/onboarding/affiliate/\n  method: post\n  operationId: onboarding_affiliate_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/onboarding/affiliate/{id}/\n  method: get\n  operationId: onboarding_affiliate_retrieve\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/onboarding/affiliate/{id}/respond/\n  method: post\n  operationId: onboarding_affiliate_respond_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/onboarding/merchant/\n  method: post\n  operationId: onboarding_merchant_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/onboarding/merchant/{id}/\n  method: get\n  operationId: onboarding_merchant_retrieve\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/onboarding/merchant/{id}/\n  method: post\n  operationId: onboarding_merchant_create_2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/onboarding/merchant/{id}/credentials/\n  method: post\n  operationId: onboarding_merchant_credentials_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/onboarding/merchant/{id}/respond/\n  method: post\n \
  \ operationId: onboarding_merchant_respond_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/onboarding/merchant/programs/\n  method: post\n  operationId: onboarding_merchant_programs_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/onboarding/merchant/test-sale/{token}/\n  method: get\n  operationId: onboarding_merchant_test_sale_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1/public/catalog-sample/\n  method: get\n  operationId: public_catalog_sample_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/catalog-stats/\n  method: get\n  operationId: public_catalog_stats_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/subscribers/\n  method: post\n  operationId: subscribers_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/subscribers/confirm/{token}/\n  method: get\n  operationId: subscribers_confirm_retrieve\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/subscribers/unsubscribe/{token}/\n  method: get\n  operationId: subscribers_unsubscribe_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/widgets/items/\n  method: get\n  operationId: widgets_items_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/widgets/loader.js\n  method: get\n  operationId: widgets_loader.js_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/widgets/register/\n  method: post\n  operationId: widgets_register_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me/\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/\n  method: get\n  operationId: searchProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/lookup/\n  method: get\n  operationId: lookupProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trending-opportunities/\n  method: get\n  operationId: listTrendingOpportunities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /offers/\n  method: get\n  operationId: listOffers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /offers.csv\n  method: get\n  operationId: exportOffersCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /programs/\n  method: get\n  operationId: listPrograms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /programs/joinable/\n  method: get\n  operationId: listJoinablePrograms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /programs/apply/\n  method: post\n  operationId: applyToProgram\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /links/\n  method: get\n  operationId: listLinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /links/\n  method: post\n  operationId: createLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /links/batch/\n  method: post\n  operationId: createLinksBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n   \
  \   max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /conversions/\n  method: get\n  operationId: listConversions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reports/\n  method: get\n  operationId: getReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment-status/\n  method: get\n  operationId: getPaymentStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clicks/\n  method: get\n  operationId: listClicks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /postback/\n  method: get\n  operationId: getPostback\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /postback/\n  method: put\n  operationId: setPostback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /postback/secret/\n  method: post\n  operationId: rotatePostbackSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /postback/test/\n  method: post\n  operationId: testPostback\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /postback/deliveries/\n  method: get\n  operationId: listPostbackDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/clickwise-net/agentic-access/clickwise-net-agentic-access.yml
summary_line: 53 operations · 20 acting
tags:
- Company
- Affiliate Marketing
- Affiliate Network
- Performance Marketing
- tracked-links
- Publishers
- E-Commerce
- MCP
---
