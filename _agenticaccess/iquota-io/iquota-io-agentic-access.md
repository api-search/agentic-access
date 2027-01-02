---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 12
api_specs:
- filename: iquota-io-api-de-venta-api-openapi.yml
  format: yaml
  label: iQuota API de venta API
  slug: iquota-io-api-de-venta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iquota-io/openapi/iquota-io-api-de-venta-api-openapi.yml
- filename: iquota-io-barometro-api-openapi.yml
  format: yaml
  label: iQuota Barometro API
  slug: iquota-io-barometro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iquota-io/openapi/iquota-io-barometro-api-openapi.yml
- filename: iquota-io-en-api-openapi.yml
  format: yaml
  label: iQuota En API
  slug: iquota-io-en-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iquota-io/openapi/iquota-io-en-api-openapi.yml
- filename: iquota-io-opentravel-ota-xml-api-openapi.yml
  format: yaml
  label: iQuota OpenTravel (OTA XML) API
  slug: iquota-io-opentravel-ota-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iquota-io/openapi/iquota-io-opentravel-ota-xml-api-openapi.yml
consequence_counts:
  read: 12
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: iQuota Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 20
overview: 'iQuota exposes 20 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: iQuota
provider_slug: iquota-io
slug: iquota-io-agentic-access
source_filename: iquota-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/iquota-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 12\n    acting: 8\n  by_consequence:\n    read: 12\n    write: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/status\n  method: get\n  operationId: status_api_v1_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/properties\n  method: get\n  operationId: list_properties_api_v1_properties_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v1/properties/{code}\n  method: get\n  operationId: get_property_api_v1_properties__code__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/availability\n  method: post\n  operationId: availability_api_v1_availability_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/quote\n  method: post\n  operationId: requote_api_v1_quote_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/bookings\n\
  \  method: post\n  operationId: book_api_v1_bookings_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/bookings\n  method: get\n  operationId: list_bookings_api_v1_bookings_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/bookings/{locator}\n  method: get\n  operationId: get_booking_api_v1_bookings__locator__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/bookings/{locator}/cancel\n  method: post\n  operationId: cancel_api_v1_bookings__locator__cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/ari\n  method: get\n  operationId: ari_api_v1_ari_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhook\n  method: get\n  operationId: webhook_get_api_v1_webhook_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhook\n  method: put\n  operationId: webhook_put_api_v1_webhook_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/v1/webhook\n  method: delete\n  operationId: webhook_delete_api_v1_webhook_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhook/test\n  method: post\n  operationId: webhook_test_api_v1_webhook_test_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ota/v1\n  method: post\n  operationId: ota_ota_v1_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /barometro\n  method: get\n  operationId: barometer_es_barometro_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /barometro\n  method: head\n  operationId: barometer_es_barometro_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /en/ai-hotel-barometer\n  method: get\n  operationId: barometer_en_en_ai_hotel_barometer_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /en/ai-hotel-barometer\n  method: head\n  operationId: barometer_en_en_ai_hotel_barometer_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /barometro/{kind}.csv\n  method: get\n  operationId: barometer_csv_public_barometro__kind__csv_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/iquota-io/agentic-access/iquota-io-agentic-access.yml
summary_line: 20 operations · 8 acting
tags:
- Hotel Distribution
- AI Booking
- Direct Booking
- Travel
- MCP
- A2A
- Open Travel
- Hospitality
---
