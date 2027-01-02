---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 11
api_specs:
- filename: plandalf-com-affiliate-sales-api-openapi.yml
  format: yaml
  label: Plandalf Affiliate sales API
  slug: plandalf-com-affiliate-sales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-affiliate-sales-api-openapi.yml
- filename: plandalf-com-checkouts-api-openapi.yml
  format: yaml
  label: Plandalf Checkouts API
  slug: plandalf-com-checkouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-checkouts-api-openapi.yml
- filename: plandalf-com-customers-api-openapi.yml
  format: yaml
  label: Plandalf Customers API
  slug: plandalf-com-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-customers-api-openapi.yml
- filename: plandalf-com-discounts-api-openapi.yml
  format: yaml
  label: Plandalf Discounts API
  slug: plandalf-com-discounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-discounts-api-openapi.yml
- filename: plandalf-com-links-api-openapi.yml
  format: yaml
  label: Plandalf Links API
  slug: plandalf-com-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-links-api-openapi.yml
- filename: plandalf-com-offers-api-openapi.yml
  format: yaml
  label: Plandalf Offers API
  slug: plandalf-com-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-offers-api-openapi.yml
- filename: plandalf-com-organization-api-openapi.yml
  format: yaml
  label: Plandalf Organization API
  slug: plandalf-com-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-organization-api-openapi.yml
- filename: plandalf-com-prices-api-openapi.yml
  format: yaml
  label: Plandalf Prices API
  slug: plandalf-com-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-prices-api-openapi.yml
- filename: plandalf-com-products-api-openapi.yml
  format: yaml
  label: Plandalf Products API
  slug: plandalf-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-products-api-openapi.yml
- filename: plandalf-com-site-connection-api-openapi.yml
  format: yaml
  label: Plandalf Site connection API
  slug: plandalf-com-site-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-site-connection-api-openapi.yml
- filename: plandalf-com-subscriptions-api-openapi.yml
  format: yaml
  label: Plandalf Subscriptions API
  slug: plandalf-com-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-subscriptions-api-openapi.yml
- filename: plandalf-com-webhook-endpoints-api-openapi.yml
  format: yaml
  label: Plandalf Webhook endpoints API
  slug: plandalf-com-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plandalf-com/openapi/plandalf-com-webhook-endpoints-api-openapi.yml
consequence_counts:
  physical: 2
  read: 11
  write: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Plandalf Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/affiliate/refunds
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/checkouts
operation_count: 32
overview: 'Plandalf exposes 32 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read, 19 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Plandalf
provider_slug: plandalf-com
slug: plandalf-com-agentic-access
source_filename: plandalf-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/plandalf-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 32\n  by_action_class:\n    connected: 11\n    acting: 21\n  by_consequence:\n    read: 11\n    write: 19\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/organization\n  method: get\n  operationId: v1.organization.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/offers\n  method: get\n  operationId: v1.offers.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/products\n\
  \  method: post\n  operationId: v1.products.store\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/prices\n  method: get\n  operationId: v1.prices.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/prices\n  method: post\n  operationId: v1.prices.store\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/discounts\n  method: get\n  operationId: v1.discounts.index\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/discounts\n  method: post\n  operationId: v1.discounts.store\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/discounts/{code}\n  method: delete\n  operationId: v1.discounts.destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/links\n  method: get\n  operationId: v1.links.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/links\n  method: post\n  operationId: v1.links.store\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/links/refresh\n  method: post\n  operationId: v1.links.refresh\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/links/{link}/acknowledge\n  method: post\n  operationId: v1.links.acknowledge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/links/{link}\n  method: delete\n  operationId: v1.links.destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/checkouts\n  method: get\n  operationId: v1.checkouts.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/checkouts\n  method: post\n  operationId: v1.checkouts.store\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n  \
  \    - abnormal\n      - high-value\n    audit: required\n- path: /v1/checkouts/{checkout}\n  method: get\n  operationId: v1.checkouts.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/customers/{customer}\n  method: get\n  operationId: v1.customers.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/subscriptions/{subscription}\n  method: get\n  operationId: v1.subscriptions.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/subscriptions/{subscription}/cancel\n  method: post\n  operationId: v1.subscriptions.cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook_endpoints\n  method: get\n  operationId: v1.webhook-endpoints.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhook_endpoints\n  method: post\n  operationId: v1.webhook-endpoints.store\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook_endpoints/{webhookEndpoint}\n  method: delete\n  operationId: v1.webhook-endpoints.destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n \
  \   escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/affiliate/sales\n  method: post\n  operationId: v1.affiliate.sales.store\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/affiliate/refunds\n  method: post\n  operationId: v1.affiliate.refunds.store\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/affiliate/credits\n  method: post\n  operationId: v1.affiliate.credits.store\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/affiliate/disputes\n  method: post\n  operationId: v1.affiliate.disputes.store\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/affiliate/disputes/{externalId}/won\n  method: post\n  operationId: v1.affiliate.disputes.won\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/affiliate/disputes/{externalId}/lost\n  method: post\n  operationId: v1.affiliate.disputes.lost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/affiliate/disputes/{externalId}/warning_closed\n  method: post\n  operationId: v1.affiliate.disputes.warning_closed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/site-connection\n  method: get\n  operationId: siteOAuth.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /v1/site-connection\n  method: delete\n  operationId: siteOAuth.destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/site-connection/identity\n  method: post\n  operationId: siteOAuth.identity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/plandalf-com/agentic-access/plandalf-com-agentic-access.yml
summary_line: 32 operations · 21 acting
tags:
- Checkout
- Payments
- Subscription
- Promotions
- Affiliates
- Automation
- Webhook
- Stripe
---
