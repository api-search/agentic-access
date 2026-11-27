---
acting_count: 24
action_class_counts:
  acting: 24
  connected: 19
api_specs:
- filename: xavio-in-bookings-api-openapi.yml
  format: yaml
  label: xavio-in Bookings API
  slug: xavio-in-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xavio-in/openapi/xavio-in-bookings-api-openapi.yml
- filename: xavio-in-discovery-api-openapi.yml
  format: yaml
  label: xavio-in Discovery API
  slug: xavio-in-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xavio-in/openapi/xavio-in-discovery-api-openapi.yml
- filename: xavio-in-leads-api-openapi.yml
  format: yaml
  label: xavio-in Leads API
  slug: xavio-in-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xavio-in/openapi/xavio-in-leads-api-openapi.yml
- filename: xavio-in-mcp-api-openapi.yml
  format: yaml
  label: xavio-in MCP API
  slug: xavio-in-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xavio-in/openapi/xavio-in-mcp-api-openapi.yml
- filename: xavio-in-orders-api-openapi.yml
  format: yaml
  label: xavio-in Orders API
  slug: xavio-in-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xavio-in/openapi/xavio-in-orders-api-openapi.yml
- filename: xavio-in-products-api-openapi.yml
  format: yaml
  label: xavio-in Products API
  slug: xavio-in-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xavio-in/openapi/xavio-in-products-api-openapi.yml
- filename: xavio-in-stories-api-openapi.yml
  format: yaml
  label: xavio-in Stories API
  slug: xavio-in-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xavio-in/openapi/xavio-in-stories-api-openapi.yml
- filename: xavio-in-uploads-api-openapi.yml
  format: yaml
  label: xavio-in Uploads API
  slug: xavio-in-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xavio-in/openapi/xavio-in-uploads-api-openapi.yml
- filename: xavio-in-webhooks-api-openapi.yml
  format: yaml
  label: xavio-in Webhooks API
  slug: xavio-in-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xavio-in/openapi/xavio-in-webhooks-api-openapi.yml
consequence_counts:
  physical: 5
  read: 19
  write: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: xavio-in Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/orders/{id}/cod
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/orders/{id}/refunds
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/orders/{id}/status
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/orders/{id}/tracking
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /api/v1/products/{id}
operation_count: 43
overview: 'xavio-in exposes 43 API operations that an AI agent could call, of which 24 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read, 19 write, and 5 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: xavio-in
provider_slug: xavio-in
slug: xavio-in-agentic-access
source_filename: xavio-in-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/xavio-in-bookings-api-openapi.yml, openapi/xavio-in-discovery-api-openapi.yml,\n  openapi/xavio-in-leads-api-openapi.yml, openapi/xavio-in-mcp-api-openapi.yml, openapi/xavio-in-orders-api-openapi.yml,\n  openapi/xavio-in-products-api-openapi.yml, openapi/xavio-in-stories-api-openapi.yml, openapi/xavio-in-uploads-api-openapi.yml,\n  openapi/xavio-in-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 43\n  by_action_class:\n    connected: 19\n    acting: 24\n  by_consequence:\n    read: 19\n    write: 19\n    physical: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/booking-listings\n  method: get\n  operationId: getApiV1BookingListings\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - bookings:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/booking-listings\n  method: post\n  operationId: postApiV1BookingListings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - bookings:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/booking-listings/{id}\n  method: get\n  operationId: getApiV1BookingListingsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - bookings:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/booking-listings/{id}\n  method: patch\n  operationId: patchApiV1BookingListingsById\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    scope:\n    - bookings:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/booking-listings/{id}/slots\n  method: get\n  operationId: getApiV1BookingListingsByIdSlots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - bookings:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/bookings\n  method: get\n  operationId: getApiV1Bookings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - bookings:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/bookings/{id}\n  method: get\n  operationId: getApiV1BookingsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - bookings:read\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/bookings/{id}\n  method: patch\n  operationId: patchApiV1BookingsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - bookings:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/public/components\n  method: get\n  operationId: getApiV1PublicComponents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/categories\n  method: get\n  operationId: getApiV1PublicCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/audiences\n  method: get\n  operationId: getApiV1PublicAudiences\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/leads\n  method: get\n  operationId: getApiV1Leads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/leads\n  method: post\n  operationId: postApiV1Leads\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/leads/outcome\n  method: post\n  operationId: postApiV1LeadsOutcome\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp\n  method: post\n  operationId: postApiMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orders\n  method: get\n  operationId: getApiV1Orders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - orders:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orders/{id}\n  method: get\n  operationId: getApiV1OrdersById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - orders:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orders/{id}/status\n  method: post\n  operationId: postApiV1OrdersByIdStatus\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - orders:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orders/{id}/tracking\n  method: post\n  operationId: postApiV1OrdersByIdTracking\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - orders:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orders/{id}/refunds\n  method: get\n  operationId: getApiV1OrdersByIdRefunds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    scope:\n    - orders:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/orders/{id}/refunds\n  method: post\n  operationId: postApiV1OrdersByIdRefunds\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - refunds:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orders/{id}/cod\n  method: post\n  operationId: postApiV1OrdersByIdCod\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - orders:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/v1/products\n  method: get\n  operationId: getApiV1Products\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products\n  method: post\n  operationId: postApiV1Products\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/products/{id}\n  method: get\n  operationId: getApiV1ProductsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products/{id}\n  method: patch\n  operationId: patchApiV1ProductsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/products/{id}\n  method: delete\n  operationId: deleteApiV1ProductsById\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/products/{id}/variants\n  method: get\n  operationId: getApiV1ProductsByIdVariants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - products:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products/{id}/variants\n  method: post\n  operationId: postApiV1ProductsByIdVariants\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    scope:\n    - products:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/products/{id}/stock\n  method: put\n  operationId: putApiV1ProductsByIdStock\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - products:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/products/{id}/variants/{variantId}/stock\n  method: put\n  operationId: putApiV1ProductsByIdVariantsByVariantIdStock\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - products:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/stock\n  method: put\n  operationId: putApiV1Stock\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - products:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/stories\n  method: post\n  operationId: postApiV1Stories\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/stories/{id}\n  method: get\n  operationId: getApiV1StoriesById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stories/{id}\n  method: patch\n  operationId: patchApiV1StoriesById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/stories/{id}\n  method: delete\n  operationId: deleteApiV1StoriesById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/stories/{id}/components\n  method: post\n  operationId: postApiV1StoriesByIdComponents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n \
  \   audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/components\n  method: get\n  operationId: getApiV1Components\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/uploads/sign\n  method: post\n  operationId: postApiV1UploadsSign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks\n  method: get\n  operationId: getApiV1Webhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks\n\
  \  method: post\n  operationId: postApiV1Webhooks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/deliveries\n  method: get\n  operationId: getApiV1WebhooksDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - webhooks:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/deliveries/{id}/redeliver\n  method: post\n  operationId: postApiV1WebhooksDeliveriesByIdRedeliver\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - webhooks:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n  \
  \    - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/xavio-in/agentic-access/xavio-in-agentic-access.yml
summary_line: 43 operations · 24 acting
tags:
- Company
- Placeholder
---
