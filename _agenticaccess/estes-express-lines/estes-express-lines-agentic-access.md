---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 13
api_specs:
- filename: estes-express-lines-api-key-api-openapi.yml
  format: yaml
  label: Estes Express Lines API Key API
  slug: estes-express-lines-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estes-express-lines/openapi/estes-express-lines-api-key-api-openapi.yml
- filename: estes-express-lines-authentication-api-openapi.yml
  format: yaml
  label: Estes Express Lines Authentication API
  slug: estes-express-lines-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estes-express-lines/openapi/estes-express-lines-authentication-api-openapi.yml
- filename: estes-express-lines-bol-api-openapi.yml
  format: yaml
  label: Estes Express Lines BOL API
  slug: estes-express-lines-bol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estes-express-lines/openapi/estes-express-lines-bol-api-openapi.yml
- filename: estes-express-lines-images-api-openapi.yml
  format: yaml
  label: Estes Express Lines Images API
  slug: estes-express-lines-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estes-express-lines/openapi/estes-express-lines-images-api-openapi.yml
- filename: estes-express-lines-invoice-api-openapi.yml
  format: yaml
  label: Estes Express Lines Invoice API
  slug: estes-express-lines-invoice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estes-express-lines/openapi/estes-express-lines-invoice-api-openapi.yml
- filename: estes-express-lines-pickup-api-openapi.yml
  format: yaml
  label: Estes Express Lines Pickup API
  slug: estes-express-lines-pickup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estes-express-lines/openapi/estes-express-lines-pickup-api-openapi.yml
- filename: estes-express-lines-pickup-subscription-api-openapi.yml
  format: yaml
  label: Estes Express Lines Pickup Subscription API
  slug: estes-express-lines-pickup-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estes-express-lines/openapi/estes-express-lines-pickup-subscription-api-openapi.yml
- filename: estes-express-lines-rate-quote-api-openapi.yml
  format: yaml
  label: Estes Express Lines Rate Quote API
  slug: estes-express-lines-rate-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estes-express-lines/openapi/estes-express-lines-rate-quote-api-openapi.yml
- filename: estes-express-lines-routeguides-api-openapi.yml
  format: yaml
  label: Estes Express Lines Route Guides API
  slug: estes-express-lines-routeguides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estes-express-lines/openapi/estes-express-lines-routeguides-api-openapi.yml
- filename: estes-express-lines-shipment-subscription-api-openapi.yml
  format: yaml
  label: Estes Express Lines Shipment Subscription API
  slug: estes-express-lines-shipment-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estes-express-lines/openapi/estes-express-lines-shipment-subscription-api-openapi.yml
- filename: estes-express-lines-shipment-tracking-api-openapi.yml
  format: yaml
  label: Estes Express Lines Shipment Tracking API
  slug: estes-express-lines-shipment-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estes-express-lines/openapi/estes-express-lines-shipment-tracking-api-openapi.yml
- filename: estes-express-lines-shipments-api-openapi.yml
  format: yaml
  label: Estes Express Lines Shipments API
  slug: estes-express-lines-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/estes-express-lines/openapi/estes-express-lines-shipments-api-openapi.yml
consequence_counts:
  physical: 2
  read: 13
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Estes Express Lines Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/events/shipments/subscriptions
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/events/shipments/subscriptions/{subscriptionId}/accounts
operation_count: 25
overview: 'Estes Express Lines exposes 25 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read, 10 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Estes Express Lines
provider_slug: estes-express-lines
slug: estes-express-lines-agentic-access
source_filename: estes-express-lines-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/estes-express-lines-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 25\n  by_action_class:\n    acting: 12\n    connected: 13\n  by_consequence:\n    write: 10\n    read: 13\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/api-key\n  method: post\n  operationId: createAPIKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api-key\n  method: get\n  operationId: getAPIKey\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api-key\n  method: delete\n  operationId: deleteAPIKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /authenticate\n  method: post\n  operationId: getAuthToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/route-guides\n  method: post\n  operationId: route-guides\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/rate-quotes\n  method: post\n  operationId: createRateQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bol\n  method: post\n  operationId: createBolRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pickup-requests\n  method: post\n  operationId: createPickupRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pickup-requests\n  method: put\n  operationId: updatePickupRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pickup-requests/{requestNumber}\n  method: get\n  operationId: getPickupRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pickup-requests/{requestNumber}\n  method: delete\n  operationId: deletePickupRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/shipments/history\n  method: get\n  operationId: getShipmentHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/invoices\n  method: get\n  operationId: getInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/images/{document-type}\n  method: get\n  operationId: getImages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/shipments\n  method: get\n  operationId: getRecentShipments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/pickup-requests/subscriptions\n  method: post\n  operationId: createPickupEventsSubscription\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events/pickup-requests/subscriptions\n  method: get\n  operationId: getPickupEventsSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/pickup-requests/subscriptions/{subscriptionId}\n  method: get\n  operationId: getPickupEventsSubscriptionById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/pickup-requests/subscriptions/{subscriptionId}/accounts\n  method: get\n  operationId: getPickupEventsSubscriptionAccountsBySubscriptionId\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/pickup-requests/subscriptions/{subscriptionId}/accounts\n  method: delete\n  operationId: deletePickupEventsSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events/shipments/subscriptions\n  method: post\n  operationId: createShipmentsEventsSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events/shipments/subscriptions\n\
  \  method: get\n  operationId: getShipmentsEventsSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/shipments/subscriptions/{subscriptionId}\n  method: get\n  operationId: getShipmentsEventsSubscriptionsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/shipments/subscriptions/{subscriptionId}/accounts\n  method: get\n  operationId: getShipmentsEventsSubscriptionsAccountsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/shipments/subscriptions/{subscriptionId}/accounts\n  method: delete\n  operationId: deleteShipmentsEventsSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/estes-express-lines/agentic-access/estes-express-lines-agentic-access.yml
summary_line: 25 operations · 12 acting
tags:
- Company
- Freight
- Logistics
- Shipping
- LTL
---
