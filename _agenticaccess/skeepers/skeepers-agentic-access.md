---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 5
api_specs:
- filename: skeepers-brand-reviews-api-openapi.yml
  format: yaml
  label: Skeepers Brand Reviews API
  slug: skeepers-brand-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skeepers/openapi/skeepers-brand-reviews-api-openapi.yml
- filename: skeepers-product-reviews-api-openapi.yml
  format: yaml
  label: Skeepers Product Reviews API
  slug: skeepers-product-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skeepers/openapi/skeepers-product-reviews-api-openapi.yml
- filename: skeepers-purchase-events-api-openapi.yml
  format: yaml
  label: Skeepers Purchase Events API
  slug: skeepers-purchase-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skeepers/openapi/skeepers-purchase-events-api-openapi.yml
consequence_counts:
  physical: 1
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Skeepers Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/purchase-events/bulk
operation_count: 6
overview: 'Skeepers exposes 6 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Skeepers
provider_slug: skeepers
slug: skeepers-agentic-access
source_filename: skeepers-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/skeepers-verified-reviews-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 5\n    acting: 1\n  by_consequence:\n    read: 5\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v2/published/products\n  method: get\n  operationId: getProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - verified-reviews.published.admin\n    - verified-reviews.published.read\n    - verified-reviews.published.write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/published/products/reviews\n  method: get\n  operationId: getProductReviews\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - verified-reviews.published.admin\n    - verified-reviews.published.read\n    - verified-reviews.published.write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/published/products/ratings\n  method: get\n  operationId: getProductRatings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - verified-reviews.published.admin\n    - verified-reviews.published.read\n    - verified-reviews.published.write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/published/brands/reviews\n  method: get\n  operationId: getBrandReviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - verified-reviews.published.admin\n    - verified-reviews.published.read\n    - verified-reviews.published.write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/published/brands\n\
  \  method: get\n  operationId: getBrandRatings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - verified-reviews.published.admin\n    - verified-reviews.published.read\n    - verified-reviews.published.write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/purchase-events/bulk\n  method: post\n  operationId: postPurchaseEvents\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - verified-reviews.purchase-events.admin\n    - verified-reviews.purchase-events.write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/skeepers/agentic-access/skeepers-agentic-access.yml
summary_line: 6 operations · 1 acting
tags:
- Company
- User Generated Content
- Ratings and Reviews
- Influencer Marketing
- Creator Marketing
- Brand Communities
- Marketing
- E-Commerce
---
