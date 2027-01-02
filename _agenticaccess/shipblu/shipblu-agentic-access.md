---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 18
api_specs:
- filename: shipblu-cash-collections-api-openapi.yml
  format: yaml
  label: ShipBlu Cash Collections API
  slug: shipblu-cash-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipblu/openapi/shipblu-cash-collections-api-openapi.yml
- filename: shipblu-cities-api-openapi.yml
  format: yaml
  label: ShipBlu Cities API
  slug: shipblu-cities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipblu/openapi/shipblu-cities-api-openapi.yml
- filename: shipblu-delivery-orders-api-openapi.yml
  format: yaml
  label: ShipBlu Delivery Orders API
  slug: shipblu-delivery-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipblu/openapi/shipblu-delivery-orders-api-openapi.yml
- filename: shipblu-exchanges-api-openapi.yml
  format: yaml
  label: ShipBlu Exchanges API
  slug: shipblu-exchanges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipblu/openapi/shipblu-exchanges-api-openapi.yml
- filename: shipblu-governorates-api-openapi.yml
  format: yaml
  label: ShipBlu Governorates API
  slug: shipblu-governorates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipblu/openapi/shipblu-governorates-api-openapi.yml
- filename: shipblu-orders-api-openapi.yml
  format: yaml
  label: ShipBlu Orders API
  slug: shipblu-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipblu/openapi/shipblu-orders-api-openapi.yml
- filename: shipblu-pickup-points-api-openapi.yml
  format: yaml
  label: ShipBlu Pickup Points API
  slug: shipblu-pickup-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipblu/openapi/shipblu-pickup-points-api-openapi.yml
- filename: shipblu-pricing-api-openapi.yml
  format: yaml
  label: ShipBlu Pricing API
  slug: shipblu-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipblu/openapi/shipblu-pricing-api-openapi.yml
- filename: shipblu-return-points-api-openapi.yml
  format: yaml
  label: ShipBlu Return Points API
  slug: shipblu-return-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipblu/openapi/shipblu-return-points-api-openapi.yml
- filename: shipblu-returns-api-openapi.yml
  format: yaml
  label: ShipBlu Returns API
  slug: shipblu-returns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipblu/openapi/shipblu-returns-api-openapi.yml
consequence_counts:
  physical: 7
  read: 18
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ShipBlu Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/delivery-orders/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/delivery-orders/request-pickup/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/pricing/orders/{order_type}/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/returns/refund-otp/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/returns/{return_order_id}/pickup-photo-proof/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v1/returns/{return_order_id}/pickup-photo-proof/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/pricing/orders/{order_type}/
operation_count: 29
overview: 'ShipBlu exposes 29 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read, 4 write, and 7 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ShipBlu
provider_slug: shipblu
slug: shipblu-agentic-access
source_filename: shipblu-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/shipblu-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 29\n  by_action_class:\n    connected: 18\n    acting: 11\n  by_consequence:\n    read: 18\n    write: 4\n    physical: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/cash-collections/\n  method: get\n  operationId: v1_cash-collections_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cash-collections/\n  method: post\n  operationId: v1_cash-collections_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cash-collections/{id}/\n  method: get\n  operationId: v1_cash-collections_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cities/{city_id}/zones/\n  method: get\n  operationId: v1_cities_zones_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cities/{id}/\n  method: get\n  operationId: v1_cities_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/delivery-orders/\n  method: get\n  operationId: v1_delivery-orders_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/delivery-orders/\n  method: post\n  operationId: v1_delivery-orders_create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/delivery-orders/request-pickup/\n  method: post\n  operationId: v1_delivery-orders_request-pickup_create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/delivery-orders/{id}/\n  method: get\n  operationId:\
  \ v1_delivery-orders_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/delivery-orders/{id}/shipping-label/\n  method: get\n  operationId: v1_delivery-orders_shipping-label_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/exchanges/\n  method: get\n  operationId: v1_exchanges_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/exchanges/\n  method: post\n  operationId: v1_exchanges_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/exchanges/{id}/\n  method: get\n  operationId: v1_exchanges_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/governorates/\n  method: get\n  operationId: v1_governorates_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/governorates/{governorate_id}/cities/\n  method: get\n  operationId: v1_governorates_cities_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/governorates/{id}/\n  method: get\n  operationId: v1_governorates_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orders/shipping-label/\n  method: get\n \
  \ operationId: v1_orders_shipping-label_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pickup-points/\n  method: get\n  operationId: v1_pickup-points_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pricing/orders/{order_type}/\n  method: post\n  operationId: v1_pricing_orders_create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/return-points/\n  method: get\n  operationId: v1_return-points_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/returns/\n  method: get\n  operationId: v1_returns_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/returns/\n  method: post\n  operationId: v1_returns_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/returns/refund-otp/\n  method: post\n  operationId: v1_returns_refund-otp_create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/returns/{id}/\n  method: get\n  operationId: v1_returns_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/returns/{id}/shipping-label/\n  method: get\n  operationId: v1_returns_shipping-label_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/returns/{return_order_id}/pickup-photo-proof/\n  method: post\n  operationId: v1_returns_pickup-photo-proof_create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/returns/{return_order_id}/pickup-photo-proof/\n\
  \  method: patch\n  operationId: v1_returns_pickup-photo-proof_partial_update\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/exchanges/\n  method: post\n  operationId: v2_exchanges_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/pricing/orders/{order_type}/\n  method: post\n  operationId: v2_pricing_orders_create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/shipblu/agentic-access/shipblu-agentic-access.yml
summary_line: 29 operations · 11 acting
tags:
- Company
- Logistics
- Shipping
- Delivery
- E-Commerce
- Cash on Delivery
- Egypt
- Webhook
---
