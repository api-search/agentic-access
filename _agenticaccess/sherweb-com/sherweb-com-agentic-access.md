---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 19
api_specs:
- filename: sherweb-com-customercatalogs-api-openapi.yml
  format: yaml
  label: Sherweb Customer Catalogs API
  slug: sherweb-com-customercatalogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sherweb-com/openapi/sherweb-com-customercatalogs-api-openapi.yml
- filename: sherweb-com-customerplatforms-api-openapi.yml
  format: yaml
  label: Sherweb Customer Platforms API
  slug: sherweb-com-customerplatforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sherweb-com/openapi/sherweb-com-customerplatforms-api-openapi.yml
- filename: sherweb-com-customers-api-openapi.yml
  format: yaml
  label: Sherweb Customers API
  slug: sherweb-com-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sherweb-com/openapi/sherweb-com-customers-api-openapi.yml
- filename: sherweb-com-oidc-api-openapi.yml
  format: yaml
  label: Sherweb Oidc API
  slug: sherweb-com-oidc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sherweb-com/openapi/sherweb-com-oidc-api-openapi.yml
- filename: sherweb-com-orders-api-openapi.yml
  format: yaml
  label: Sherweb Orders API
  slug: sherweb-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sherweb-com/openapi/sherweb-com-orders-api-openapi.yml
- filename: sherweb-com-payablecharges-api-openapi.yml
  format: yaml
  label: Sherweb Payable Charges API
  slug: sherweb-com-payablecharges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sherweb-com/openapi/sherweb-com-payablecharges-api-openapi.yml
- filename: sherweb-com-platforms-api-openapi.yml
  format: yaml
  label: Sherweb Platforms API
  slug: sherweb-com-platforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sherweb-com/openapi/sherweb-com-platforms-api-openapi.yml
- filename: sherweb-com-products-api-openapi.yml
  format: yaml
  label: Sherweb Products API
  slug: sherweb-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sherweb-com/openapi/sherweb-com-products-api-openapi.yml
- filename: sherweb-com-receivablecharges-api-openapi.yml
  format: yaml
  label: Sherweb Receivable Charges API
  slug: sherweb-com-receivablecharges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sherweb-com/openapi/sherweb-com-receivablecharges-api-openapi.yml
- filename: sherweb-com-subscriptions-api-openapi.yml
  format: yaml
  label: Sherweb Subscriptions API
  slug: sherweb-com-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sherweb-com/openapi/sherweb-com-subscriptions-api-openapi.yml
- filename: sherweb-com-tracking-api-openapi.yml
  format: yaml
  label: Sherweb Tracking API
  slug: sherweb-com-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sherweb-com/openapi/sherweb-com-tracking-api-openapi.yml
consequence_counts:
  physical: 1
  read: 19
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Sherweb Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders
operation_count: 25
overview: 'Sherweb exposes 25 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read, 5 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Sherweb
provider_slug: sherweb-com
slug: sherweb-com-agentic-access
source_filename: sherweb-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/sherweb-com-authorization-api-openapi.yml, openapi/sherweb-com-distributor-api-openapi.yml,\n  openapi/sherweb-com-service-provider-api-beta-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 25\n  by_action_class:\n    acting: 6\n    connected: 19\n  by_consequence:\n    write: 5\n    read: 19\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /oidc/connect/token\n  method: post\n  operationId: post_oidc-connect-token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /billing/payable-charges\n  method: get\n  operationId: GetPayableCharges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/receivable-charges\n  method: get\n  operationId: GetReceivableCharges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/subscriptions\n  method: get\n  operationId: GetCustomerSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/subscriptions/amendments\n  method: post\n  operationId: CreateSubscriptionsAmendment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/subscriptions/amendments/{subscriptionsAmendmentId}/status\n  method: get\n  operationId: GetSubscriptionsAmendmentStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/subscriptions/cancellations\n  method: post\n  operationId: CancelSubscriptions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/subscriptions/cancellations/{subscriptionsCancellationId}/status\n  method: get\n  operationId: GetSubscriptionsCancellationStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/subscriptions/details\n  method: get\n  operationId: GetCustomerSubscriptionsDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/subscriptions/meters\n  method: get\n  operationId: GetCustomerSubscriptionMeters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/subscriptions/pricing-information\n  method: get\n  operationId: GetCustomerSubscriptionsPricingInformation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer-catalogs/{customerId}\n  method: get\n  operationId: GetCustomerCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer-catalogs/{customerId}/catalog-items-pricing\n  method: post\n  operationId: GetCustomerCatalogItemsPricingInformation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers\n  method: get\n  operationId: GetCustomers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers/{customerId}/platforms-configurations\n  method: get\n  operationId: GetCustomerPlatformsConfigurations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers/{customerId}/platforms-configurations\n  method: post\n  operationId: ConfigurePlatforms\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers/{customerId}/platforms/{platformId}/details\n  method: get\n  operationId: GetCustomerPlatformDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers/{customerId}/platforms/{platformId}/meter-usages\n  method: get\n  operationId: GetCustomerMeterUsages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders\n  method: post\n  operationId: PlaceOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/validate\n  method: post\n  operationId: ValidatePlaceOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platforms\n  method: get\n  operationId: GetAllPlatforms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platforms/platforms-for-skus\n  method: post\n  operationId: GetPlatformsForSkus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platforms/required-parameters\n  method: post\n  operationId: GetPlatformRequiredParameters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/productSkuMapping\n  method: post\n  operationId: ProductSkuMapping\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tracking/{trackingId}\n  method: get\n  operationId: TrackRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/sherweb-com/agentic-access/sherweb-com-agentic-access.yml
summary_line: 25 operations · 6 acting
tags:
- Cloud Distribution
- Marketplace
- Managed Service Providers
- Professional Services
- Security Solutions
- Billing Automation
---
