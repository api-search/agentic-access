---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 2
api_specs:
- filename: bitfreighter-edi-events-api-openapi.yml
  format: yaml
  label: Bitfreighter EDI Events API
  slug: bitfreighter-edi-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitfreighter/openapi/bitfreighter-edi-events-api-openapi.yml
- filename: bitfreighter-internal-api-openapi.yml
  format: yaml
  label: Bitfreighter Internal API
  slug: bitfreighter-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitfreighter/openapi/bitfreighter-internal-api-openapi.yml
- filename: bitfreighter-pricing-api-openapi.yml
  format: yaml
  label: Bitfreighter Pricing API
  slug: bitfreighter-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitfreighter/openapi/bitfreighter-pricing-api-openapi.yml
- filename: bitfreighter-real-time-rating-api-openapi.yml
  format: yaml
  label: Bitfreighter Real Time Rating API
  slug: bitfreighter-real-time-rating-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitfreighter/openapi/bitfreighter-real-time-rating-api-openapi.yml
- filename: bitfreighter-sending-edi-events-api-openapi.yml
  format: yaml
  label: Bitfreighter Sending EDI Events API
  slug: bitfreighter-sending-edi-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitfreighter/openapi/bitfreighter-sending-edi-events-api-openapi.yml
- filename: bitfreighter-spot-api-openapi.yml
  format: yaml
  label: Bitfreighter Spot API
  slug: bitfreighter-spot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitfreighter/openapi/bitfreighter-spot-api-openapi.yml
- filename: bitfreighter-webhooks-api-openapi.yml
  format: yaml
  label: Bitfreighter Webhooks API
  slug: bitfreighter-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitfreighter/openapi/bitfreighter-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 2
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Bitfreighter Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/events
operation_count: 10
overview: 'Bitfreighter exposes 10 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read, 7 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Bitfreighter
provider_slug: bitfreighter
slug: bitfreighter-agentic-access
source_filename: bitfreighter-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-15'\nmethod: generated\nsource: openapi/bitfreighter-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 2\n    acting: 8\n  by_consequence:\n    read: 2\n    write: 7\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /live_quote/custom_pricing_engine_test\n  method: post\n  operationId: BitfreighterWeb.CustomPricingEngineStubController.fetch_truck_rate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /live_quote/internal/rate_request\n  method: post\n  operationId: BitfreighterWeb.CustomerInternalController.rate_request\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /live_quote/rate_request\n  method: post\n  operationId: BitfreighterWeb.RealTimeRatingController.shipper_rate_request\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /live_quote/rate_request/response\n  method: post\n  operationId: BitfreighterWeb.RealTimeRatingController.rate_request_response\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /live_quote/{integration}/spot_load\n  method: post\n  operationId: BitfreighterWeb.SpotLoadsController.post_load\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /live_quote/{integration}/spot_loads\n  method: post\n  operationId: BitfreighterWeb.SpotLoadsController.post_loads\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events\n  method: post\n  operationId: BitfreighterWeb.Api.EventController.create\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{your-webhook-url}/{tenant}/decline\n  method: post\n  operationId: BitfreighterWeb.RPAStubController.decline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{your-webhook-url}/{tenant}/fetch\n  method: post\n  operationId: BitfreighterWeb.RPAStubController.fetch_loads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{your-webhook-url}/{tenant}/place_bids\n\
  \  method: post\n  operationId: BitfreighterWeb.RPAStubController.place_bids\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/bitfreighter/agentic-access/bitfreighter-agentic-access.yml
summary_line: 10 operations · 8 acting
tags:
- Company
- Freight
- EDI
- Logistics
---
