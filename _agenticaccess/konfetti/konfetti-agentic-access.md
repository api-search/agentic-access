---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 15
api_specs:
- filename: konfetti-account-api-openapi.yml
  format: yaml
  label: konfetti Account API
  slug: konfetti-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/konfetti/openapi/konfetti-account-api-openapi.yml
- filename: konfetti-auth-api-openapi.yml
  format: yaml
  label: konfetti Auth API
  slug: konfetti-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/konfetti/openapi/konfetti-auth-api-openapi.yml
- filename: konfetti-catalog-api-openapi.yml
  format: yaml
  label: konfetti Catalog API
  slug: konfetti-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/konfetti/openapi/konfetti-catalog-api-openapi.yml
- filename: konfetti-checkout-api-openapi.yml
  format: yaml
  label: konfetti Checkout API
  slug: konfetti-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/konfetti/openapi/konfetti-checkout-api-openapi.yml
- filename: konfetti-requests-api-openapi.yml
  format: yaml
  label: konfetti Requests API
  slug: konfetti-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/konfetti/openapi/konfetti-requests-api-openapi.yml
consequence_counts:
  read: 15
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: konfetti Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 21
overview: 'konfetti exposes 21 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: konfetti
provider_slug: konfetti
slug: konfetti-agentic-access
source_filename: konfetti-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/konfetti-account-api-openapi.yml, openapi/konfetti-auth-api-openapi.yml, openapi/konfetti-catalog-api-openapi.yml,\n  openapi/konfetti-checkout-api-openapi.yml, openapi/konfetti-requests-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 15\n    acting: 6\n  by_consequence:\n    read: 15\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/user/profile\n  method: get\n  operationId: getUserProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/register\n  method: post\n  operationId: registerCustomer\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/oauth/token\n  method: post\n  operationId: issueAccessToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/store/events\n  method: get\n  operationId: listEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/store/events/{permalink}\n  method: get\n  operationId: getEvent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/store/events/{permalink}/similar\n  method: get\n  operationId: listSimilarEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/store/events/{id}/pricings\n  method: post\n  operationId: calculateEventPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/store/events/{id}/add-ons\n  method: get\n  operationId: listEventAddOns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/store/events/{id}/calendar\n  method: get\n  operationId: getEventCalendar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/store/categories\n  method: get\n  operationId: listStoreCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/categories\n  method: get\n  operationId: listCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/store/suppliers/{id}/subdomain\n  method: get\n  operationId: getSupplierSubdomain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/store/metrics/{resource}/{id}\n  method: get\n  operationId: recordMetric\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/store/coupon/{code}/validate\n  method: post\n  operationId: validateCoupon\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/checkout/cart/validate\n  method: post\n  operationId: validateCart\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/checkout/orders\n  method: get\n  operationId: listOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/store/events/{id}/subscribe\n  method: post\n  operationId: subscribeToEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/store/date-requests\n  method:\
  \ post\n  operationId: createDateRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/store/date-requests/{id}/similar-events\n  method: get\n  operationId: listDateRequestSimilarEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/store/private-event-requests\n  method: post\n  operationId: createPrivateEventRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/store/customers/subscribe-newsletter\n\
  \  method: post\n  operationId: subscribeNewsletter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/konfetti/agentic-access/konfetti-agentic-access.yml
summary_line: 21 operations · 6 acting
tags:
- Company
- Marketplace
- Experience
- Booking
- Event
- Workshops
- Ticketing
- Gift Cards
- Travel And Leisure
- Germany
- Commerce
---
