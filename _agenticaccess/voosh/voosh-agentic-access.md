---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 8
api_specs:
- filename: voosh-dispute-manager-api-api-openapi.yml
  format: yaml
  label: Voosh Dispute Manager API
  slug: voosh-dispute-manager-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voosh/openapi/voosh-dispute-manager-api-api-openapi.yml
- filename: voosh-financial-reconciliation-api-api-openapi.yml
  format: yaml
  label: Voosh Financial Reconciliation API
  slug: voosh-financial-reconciliation-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voosh/openapi/voosh-financial-reconciliation-api-api-openapi.yml
- filename: voosh-orders-api-api-openapi.yml
  format: yaml
  label: Voosh Orders API
  slug: voosh-orders-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voosh/openapi/voosh-orders-api-api-openapi.yml
- filename: voosh-partner-authentication-api-openapi.yml
  format: yaml
  label: Voosh Partner Authentication API
  slug: voosh-partner-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voosh/openapi/voosh-partner-authentication-api-openapi.yml
- filename: voosh-restaurant-details-api-api-openapi.yml
  format: yaml
  label: Voosh Restaurant Details API
  slug: voosh-restaurant-details-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voosh/openapi/voosh-restaurant-details-api-api-openapi.yml
- filename: voosh-reviews-api-api-openapi.yml
  format: yaml
  label: Voosh Reviews API
  slug: voosh-reviews-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voosh/openapi/voosh-reviews-api-api-openapi.yml
consequence_counts:
  read: 8
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Voosh Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Voosh exposes 11 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Voosh
provider_slug: voosh
slug: voosh-agentic-access
source_filename: voosh-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/voosh-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    acting: 3\n    connected: 8\n  by_consequence:\n    write: 3\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/partnerApi/auth/signin\n  method: post\n  operationId: getInitialAccessTokens\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partnerApi/auth/refresh\n  method: post\n  operationId: refreshAccessTokens\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partnerApi/restaurantDetails/getAllDetails\n  method: get\n  operationId: getAllRestaurantDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partnerApi/review-manager/reviews\n  method: post\n  operationId: getAllOrderReviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partnerApi/review-manager/reply\n  method: post\n  operationId: replyToReview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders\n  method: get\n  operationId: getOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/financial\n  method: get\n  operationId: getOrderFinancials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/order-details\n  method: get\n  operationId: getOrderDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partnerApi/dispute-manager/disputes\n  method: post\n  operationId: getAllDisputes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/partnerApi/dispute-manager/listing-drilldown\n  method: post\n  operationId: getDisputeDrillDownByListing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partnerApi/finance/reconciliation\n  method: post\n  operationId: getReconciliationOverviewByListing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/voosh/agentic-access/voosh-agentic-access.yml
summary_line: 11 operations · 3 acting
tags:
- Company
- Restaurant
- Food Delivery
- Disputes
- Reviews
- Financial Reconciliation
- Order
- Partner API
---
