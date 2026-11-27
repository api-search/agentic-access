---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 9
api_specs:
- filename: icontainers-bookings-api-openapi.yml
  format: yaml
  label: iContainers Bookings API
  slug: icontainers-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/icontainers/openapi/icontainers-bookings-api-openapi.yml
- filename: icontainers-documents-api-openapi.yml
  format: yaml
  label: iContainers Documents API
  slug: icontainers-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/icontainers/openapi/icontainers-documents-api-openapi.yml
- filename: icontainers-places-api-openapi.yml
  format: yaml
  label: iContainers Places API
  slug: icontainers-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/icontainers/openapi/icontainers-places-api-openapi.yml
- filename: icontainers-quotes-api-openapi.yml
  format: yaml
  label: iContainers Quotes API
  slug: icontainers-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/icontainers/openapi/icontainers-quotes-api-openapi.yml
- filename: icontainers-rates-api-openapi.yml
  format: yaml
  label: iContainers Rates API
  slug: icontainers-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/icontainers/openapi/icontainers-rates-api-openapi.yml
consequence_counts:
  read: 9
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: iContainers Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'iContainers exposes 15 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: iContainers
provider_slug: icontainers
slug: icontainers-agentic-access
source_filename: icontainers-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/icontainers-bookings-api-openapi.yml, openapi/icontainers-documents-api-openapi.yml,\n  openapi/icontainers-places-api-openapi.yml, openapi/icontainers-quotes-api-openapi.yml, openapi/icontainers-rates-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    acting: 6\n    connected: 9\n  by_consequence:\n    write: 6\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/bookings/{bookingUuid}/documents\n  method: post\n  operationId: AddDocumentForBooking\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/rates/{rateUuid}/book\n  method: post\n  operationId: BookRate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/bookings/{bookingUuid}/details\n  method: get\n  operationId: GetBookingDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/bookings/{bookingUuid}/documents/{documentId}\n  method: get\n  operationId: GetBookingDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/bookings/{bookingUuid}/trackAndTrace\n\
  \  method: get\n  operationId: GetBookingTrackAndTracer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tenant/v1/documents/{documentId}\n  method: get\n  operationId: GetDocumentTenant\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/documents/{documentId}\n  method: get\n  operationId: GetDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/locations/aerial/places\n  method: get\n  operationId: f7652b9cd80cf6ebb58789309b5420bd\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/locations/maritime/places\n  method: get\n  operationId: 34de8aa5b349a2047b75f06e974d840c\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/quotes/fcl\n  method: post\n  operationId: FclQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/quotes/lcl\n  method: post\n  operationId: LclQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/quotes/air\n  method: post\n  operationId: AirQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/quotes/ltl\n  method: post\n  operationId: LtlQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/quotes/{uuid}\n  method: get\n  operationId: GetQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rates/{rateUuid}/calculatePrices\n  method: post\n  operationId: RateCalculatePrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/icontainers/agentic-access/icontainers-agentic-access.yml
summary_line: 15 operations · 6 acting
tags:
- Company
- Marketplace
- Logistics
- Freight
- Shipping
- Ocean Freight
- Air Freight
- Supply Chain
- Customs
- Freight Quoting
- Container Shipping
- Track and Trace
---
