---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 6
api_specs:
- filename: gordiansoftware-authorization-api-openapi.yml
  format: yaml
  label: Gordiansoftware Authorization API
  slug: gordiansoftware-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gordiansoftware/openapi/gordiansoftware-authorization-api-openapi.yml
- filename: gordiansoftware-basket-api-openapi.yml
  format: yaml
  label: Gordiansoftware Basket API
  slug: gordiansoftware-basket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gordiansoftware/openapi/gordiansoftware-basket-api-openapi.yml
- filename: gordiansoftware-callbacks-api-openapi.yml
  format: yaml
  label: Gordiansoftware Callbacks API
  slug: gordiansoftware-callbacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gordiansoftware/openapi/gordiansoftware-callbacks-api-openapi.yml
- filename: gordiansoftware-cancel-api-openapi.yml
  format: yaml
  label: Gordiansoftware Cancel API
  slug: gordiansoftware-cancel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gordiansoftware/openapi/gordiansoftware-cancel-api-openapi.yml
- filename: gordiansoftware-refunds-api-openapi.yml
  format: yaml
  label: Gordiansoftware Refunds API
  slug: gordiansoftware-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gordiansoftware/openapi/gordiansoftware-refunds-api-openapi.yml
- filename: gordiansoftware-search-api-openapi.yml
  format: yaml
  label: Gordiansoftware Search API
  slug: gordiansoftware-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gordiansoftware/openapi/gordiansoftware-search-api-openapi.yml
- filename: gordiansoftware-trip-api-openapi.yml
  format: yaml
  label: Gordiansoftware Trip API
  slug: gordiansoftware-trip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gordiansoftware/openapi/gordiansoftware-trip-api-openapi.yml
consequence_counts:
  physical: 2
  read: 6
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Gordiansoftware Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2.2/sandbox/trip/{trip_id}/item/{item_id}/issue_refund
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2.2/trip/{trip_id}/ticket/{ticket_id}/request_airline_refund
operation_count: 16
overview: 'Gordiansoftware exposes 16 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read, 8 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Gordiansoftware
provider_slug: gordiansoftware
slug: gordiansoftware-agentic-access
source_filename: gordiansoftware-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: generated\nsource: openapi/gordiansoftware-gordian-flights-ancillaries-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    acting: 10\n    connected: 6\n  by_consequence:\n    write: 8\n    read: 6\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v2.2/authorize\n  method: post\n  operationId: authorizeClient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2.2/callback_subscription\n  method: get\n  operationId:\
  \ list_callback_subscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2.2/callback_subscription\n  method: post\n  operationId: create_callback_subscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2.2/callback_subscription/{callback_subscription_id}\n  method: get\n  operationId: get_callback_subscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2.2/callback_subscription/{callback_subscription_id}\n  method: delete\n  operationId: deactivate_callback_subscription\n  x-agentic-access:\n    action-class: acting\n  \
  \  consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2.2/refresh_token\n  method: post\n  operationId: refresh_trip_access_token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2.2/sandbox/trip/{trip_id}/item/{item_id}/issue_refund\n  method: post\n  operationId: sandboxIssueRefund\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v2.2/trip\n  method: post\n  operationId: create_trip\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2.2/trip/{trip_id}/basket\n  method: put\n  operationId: update_basket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2.2/trip/{trip_id}/basket/check\n  method: post\n  operationId: start_basket_check\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2.2/trip/{trip_id}/product/{product_id}/search_id\n  method: get\n  operationId: productDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2.2/trip/{trip_id}/refund\n  method: get\n  operationId: get_trip_refund\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2.2/trip/{trip_id}/search\n  method: post\n  operationId: create_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2.2/trip/{trip_id}/ticket/{ticket_id}/request_airline_refund\n  method: post\n  operationId: createAirlineRefundRequest\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2.2/trip/{trip_id}/to_cancel\n  method: post\n  operationId: start_cancellation_check\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2.2/trip/{trip_id}/to_cancel\n  method: get\n  operationId: get_cancellation_amount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/gordiansoftware/agentic-access/gordiansoftware-agentic-access.yml
summary_line: 16 operations · 10 acting
tags:
- Company
- Travel Tech
- Airline Ancillaries
- API Platform
- Software-as-a-Service
---
