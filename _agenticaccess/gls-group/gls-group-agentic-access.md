---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 4
api_specs:
- filename: gls-group-authentication-api-openapi.yml
  format: yaml
  label: GLS Group Authentication API
  slug: gls-group-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gls-group/openapi/gls-group-authentication-api-openapi.yml
- filename: gls-group-delivery-api-openapi.yml
  format: yaml
  label: GLS Group Delivery API
  slug: gls-group-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gls-group/openapi/gls-group-delivery-api-openapi.yml
- filename: gls-group-deliveryoptions-api-openapi.yml
  format: yaml
  label: GLS Group Delivery Options API
  slug: gls-group-deliveryoptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gls-group/openapi/gls-group-deliveryoptions-api-openapi.yml
- filename: gls-group-home-api-openapi.yml
  format: yaml
  label: GLS Group Home API
  slug: gls-group-home-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gls-group/openapi/gls-group-home-api-openapi.yml
- filename: gls-group-monitor-api-openapi.yml
  format: yaml
  label: GLS Group Monitor API
  slug: gls-group-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gls-group/openapi/gls-group-monitor-api-openapi.yml
- filename: gls-group-parcel-api-openapi.yml
  format: yaml
  label: GLS Group Parcel API
  slug: gls-group-parcel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gls-group/openapi/gls-group-parcel-api-openapi.yml
- filename: gls-group-parcelshop-api-openapi.yml
  format: yaml
  label: GLS Group Parcel Shop API
  slug: gls-group-parcelshop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gls-group/openapi/gls-group-parcelshop-api-openapi.yml
- filename: gls-group-pickup-api-openapi.yml
  format: yaml
  label: GLS Group Pickup API
  slug: gls-group-pickup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gls-group/openapi/gls-group-pickup-api-openapi.yml
- filename: gls-group-pod-api-openapi.yml
  format: yaml
  label: GLS Group Pod API
  slug: gls-group-pod-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gls-group/openapi/gls-group-pod-api-openapi.yml
- filename: gls-group-shopreturn-api-openapi.yml
  format: yaml
  label: GLS Group Shop Return API
  slug: gls-group-shopreturn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gls-group/openapi/gls-group-shopreturn-api-openapi.yml
consequence_counts:
  read: 4
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: GLS Group Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'GLS Group exposes 15 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 11 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GLS Group
provider_slug: gls-group
slug: gls-group-agentic-access
source_filename: gls-group-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: generated\nsource: openapi/gls-group-authentication-api-openapi.yml, openapi/gls-group-delivery-api-openapi.yml,\n  openapi/gls-group-deliveryoptions-api-openapi.yml, openapi/gls-group-home-api-openapi.yml,\n  openapi/gls-group-monitor-api-openapi.yml, openapi/gls-group-parcel-api-openapi.yml, openapi/gls-group-parcelshop-api-openapi.yml,\n  openapi/gls-group-pickup-api-openapi.yml, openapi/gls-group-pod-api-openapi.yml, openapi/gls-group-shopreturn-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    acting: 11\n    connected: 4\n  by_consequence:\n    write: 11\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/Authentication/ValidateLogin\n  method:\
  \ post\n  operationId: ValidateLogin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/Label/Create\n  method: post\n  operationId: CreateLabel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/Label/Delete\n  method: post\n  operationId: DeleteLabel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/Label/Confirm\n  method: post\n  operationId: ConfirmLabel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/Label/ConfirmMultiple\n  method: post\n  operationId: ConfirmMultiple\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/DeliveryOptions/GetDeliveryOptions\n  method: post\n  operationId: GetDeliveryOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId:\
  \ get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Monitor/HealthProbe\n  method: head\n  operationId: HealthProbe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/parcel/v1/details\n  method: post\n  operationId: post-api-parcel-v1-details\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/parcel/v1/search\n  method: post\n  operationId: post-api-parcel-v1-search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n  \
  \    human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ParcelShop/GetParcelShops\n  method: post\n  operationId: GetParcelShops\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Pickup/Create\n  method: post\n  operationId: CreatePickup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/Pickup/Delete\n  method: post\n  operationId: DeletePickup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/pod/v1\n  method: post\n  operationId: post-api-pod-v1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ShopReturn/Create\n  method: post\n  operationId: CreateShopReturn\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/gls-group/agentic-access/gls-group-agentic-access.yml
summary_line: 15 operations · 11 acting
tags:
- Logistics
- Supply Chain
- Netherlands
- Parcel
- Shipping
- Track and Trace
- Freight
- Last Mile Delivery
- Europe
- Customs
---
