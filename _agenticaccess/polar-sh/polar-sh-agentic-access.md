---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 25
api_specs:
- filename: polar-sh-benefits-api-openapi.yml
  format: yaml
  label: Polar Benefits API
  slug: polar-sh-benefits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polar-sh/openapi/polar-sh-benefits-api-openapi.yml
- filename: polar-sh-checkouts-api-openapi.yml
  format: yaml
  label: Polar Checkouts API
  slug: polar-sh-checkouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polar-sh/openapi/polar-sh-checkouts-api-openapi.yml
- filename: polar-sh-customer-portal-api-openapi.yml
  format: yaml
  label: Polar Customer Portal API
  slug: polar-sh-customer-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polar-sh/openapi/polar-sh-customer-portal-api-openapi.yml
- filename: polar-sh-customers-api-openapi.yml
  format: yaml
  label: Polar Customers API
  slug: polar-sh-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polar-sh/openapi/polar-sh-customers-api-openapi.yml
- filename: polar-sh-events-api-openapi.yml
  format: yaml
  label: Polar Events API
  slug: polar-sh-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polar-sh/openapi/polar-sh-events-api-openapi.yml
- filename: polar-sh-license-keys-api-openapi.yml
  format: yaml
  label: Polar License Keys API
  slug: polar-sh-license-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polar-sh/openapi/polar-sh-license-keys-api-openapi.yml
- filename: polar-sh-meters-api-openapi.yml
  format: yaml
  label: Polar Meters API
  slug: polar-sh-meters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polar-sh/openapi/polar-sh-meters-api-openapi.yml
- filename: polar-sh-orders-api-openapi.yml
  format: yaml
  label: Polar Orders API
  slug: polar-sh-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polar-sh/openapi/polar-sh-orders-api-openapi.yml
- filename: polar-sh-products-api-openapi.yml
  format: yaml
  label: Polar Products API
  slug: polar-sh-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polar-sh/openapi/polar-sh-products-api-openapi.yml
- filename: polar-sh-subscriptions-api-openapi.yml
  format: yaml
  label: Polar Subscriptions API
  slug: polar-sh-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polar-sh/openapi/polar-sh-subscriptions-api-openapi.yml
- filename: polar-sh-webhooks-api-openapi.yml
  format: yaml
  label: Polar Webhooks API
  slug: polar-sh-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polar-sh/openapi/polar-sh-webhooks-api-openapi.yml
consequence_counts:
  physical: 2
  read: 25
  safety-critical: 1
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Polar Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /subscriptions/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /checkout-links/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /checkouts/
operation_count: 41
overview: 'Polar exposes 41 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read, 13 write, 2 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Polar
provider_slug: polar-sh
slug: polar-sh-agentic-access
source_filename: polar-sh-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/polar-sh-benefits-api-openapi.yml, openapi/polar-sh-checkouts-api-openapi.yml,\n  openapi/polar-sh-customer-portal-api-openapi.yml, openapi/polar-sh-customers-api-openapi.yml,\n  openapi/polar-sh-events-api-openapi.yml, openapi/polar-sh-license-keys-api-openapi.yml, openapi/polar-sh-meters-api-openapi.yml,\n  openapi/polar-sh-orders-api-openapi.yml, openapi/polar-sh-products-api-openapi.yml, openapi/polar-sh-subscriptions-api-openapi.yml,\n  openapi/polar-sh-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 41\n  by_action_class:\n    acting: 16\n    connected: 25\n  by_consequence:\n    write: 13\n    read: 25\n    physical: 2\n    safety-critical: 1\n  human_in_the_loop_required:\
  \ 1\noperations:\n- path: /products/{id}/benefits\n  method: post\n  operationId: products:updateBenefits\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /benefits/\n  method: get\n  operationId: benefits:list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /benefits/\n  method: post\n  operationId: benefits:create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /benefits/{id}\n  method: get\n  operationId: benefits:get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /checkouts/\n  method: get\n  operationId: checkouts:list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /checkouts/\n  method: post\n  operationId: checkouts:create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /checkouts/{id}\n  method: get\n  operationId: checkouts:get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /checkout-links/\n\
  \  method: get\n  operationId: checkoutLinks:list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /checkout-links/\n  method: post\n  operationId: checkoutLinks:create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer-portal/license-keys/validate\n  method: post\n  operationId: customerPortal:validateLicenseKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers/\n  method: get\n  operationId: customers:list\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers/\n  method: post\n  operationId: customers:create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers/{id}\n  method: get\n  operationId: customers:get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers/{id}\n  method: delete\n  operationId: customers:delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /customers/{id}/state\n  method: get\n  operationId: customers:getState\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events/\n  method: get\n  operationId: events:list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events/ingest\n  method: post\n  operationId: events:ingest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /license-keys/\n  method: get\n  operationId: licenseKeys:list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /license-keys/{id}\n  method: get\n  operationId: licenseKeys:get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /license-keys/validate\n  method: post\n  operationId: licenseKeys:validate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /license-keys/activate\n  method: post\n  operationId: licenseKeys:activate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer-portal/license-keys/validate\n  method: post\n  operationId: customerPortal:validateLicenseKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /meters/\n  method: get\n  operationId: meters:list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /meters/\n  method: post\n  operationId: meters:create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /meters/{id}\n  method: get\n  operationId: meters:get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/\n  method: get\n  operationId: orders:list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /orders/{id}\n  method: get\n  operationId: orders:get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/{id}/invoice\n  method: get\n  operationId: orders:getInvoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/\n  method: get\n  operationId: products:list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/\n  method: post\n  operationId: products:create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /products/{id}\n  method: get\n  operationId: products:get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/{id}\n  method: patch\n  operationId: products:update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products/{id}/benefits\n  method: post\n  operationId: products:updateBenefits\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/\n  method: get\n  operationId: subscriptions:list\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/{id}\n  method: get\n  operationId: subscriptions:get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/{id}\n  method: patch\n  operationId: subscriptions:update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/{id}\n  method: delete\n  operationId: subscriptions:revoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required:\
  \ true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /webhooks/endpoints\n  method: get\n  operationId: webhooks:listEndpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/endpoints\n  method: post\n  operationId: webhooks:createEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/endpoints/{id}\n  method: get\n  operationId: webhooks:getEndpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/endpoints/{id}\n  method: delete\n  operationId:\
  \ webhooks:deleteEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/polar-sh/agentic-access/polar-sh-agentic-access.yml
summary_line: 41 operations · 16 acting · 1 human-in-the-loop
tags:
- Billing
- Payments
- Merchant of Record
- Monetization
- Subscription
- Usage-Based Billing
---
