---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 17
api_specs:
- filename: bookingmachine-io-account-api-openapi.yml
  format: yaml
  label: BookingMachine Account API
  slug: bookingmachine-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bookingmachine-io/openapi/bookingmachine-io-account-api-openapi.yml
- filename: bookingmachine-io-booking-api-openapi.yml
  format: yaml
  label: BookingMachine Booking API
  slug: bookingmachine-io-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bookingmachine-io/openapi/bookingmachine-io-booking-api-openapi.yml
- filename: bookingmachine-io-businesses-api-openapi.yml
  format: yaml
  label: BookingMachine Businesses API
  slug: bookingmachine-io-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bookingmachine-io/openapi/bookingmachine-io-businesses-api-openapi.yml
- filename: bookingmachine-io-partner-api-openapi.yml
  format: yaml
  label: BookingMachine Partner API
  slug: bookingmachine-io-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bookingmachine-io/openapi/bookingmachine-io-partner-api-openapi.yml
- filename: bookingmachine-io-prices-and-times-api-openapi.yml
  format: yaml
  label: BookingMachine Prices and times API
  slug: bookingmachine-io-prices-and-times-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bookingmachine-io/openapi/bookingmachine-io-prices-and-times-api-openapi.yml
- filename: bookingmachine-io-reviews-api-openapi.yml
  format: yaml
  label: BookingMachine Reviews API
  slug: bookingmachine-io-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bookingmachine-io/openapi/bookingmachine-io-reviews-api-openapi.yml
consequence_counts:
  physical: 1
  read: 17
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: BookingMachine Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /account/quotes/{id}/send
operation_count: 31
overview: 'BookingMachine exposes 31 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read, 13 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: BookingMachine
provider_slug: bookingmachine-io
slug: bookingmachine-io-agentic-access
source_filename: bookingmachine-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/bookingmachine-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 31\n  by_action_class:\n    connected: 17\n    acting: 14\n  by_consequence:\n    read: 17\n    write: 13\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /businesses/{slug}\n  method: get\n  operationId: businesses.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /businesses/{slug}/services\n  method: get\n  operationId: services.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /businesses/{slug}/services/{serviceId}/requirements\n  method: get\n  operationId: services.requirements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /businesses/{slug}/quotes\n  method: post\n  operationId: quotes.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /businesses/{slug}/availability\n  method: get\n  operationId: availability.query\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /businesses/{slug}/holds\n  method: post\n  operationId: holds.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /businesses/{slug}/holds/{token}\n  method: delete\n  operationId: holds.release\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /businesses/{slug}/bookings\n  method: post\n  operationId: bookings.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /businesses/{slug}/bookings/{id}\n  method: get\n  operationId:\
  \ bookings.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /businesses/{slug}/bookings/{id}/simulate\n  method: post\n  operationId: bookings.simulate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /businesses/{slug}/reviews\n  method: get\n  operationId: reviews.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account\n  method: get\n  operationId: account.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/bookings\n\
  \  method: get\n  operationId: account.bookings.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/bookings/{id}\n  method: get\n  operationId: account.bookings.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/customers\n  method: get\n  operationId: account.customers.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/customers\n  method: post\n  operationId: account.customers.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /account/bookings/{id}/status\n  method: post\n  operationId: account.bookings.status\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/bookings/{id}/reschedule\n  method: post\n  operationId: account.bookings.reschedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/webhooks\n  method: get\n  operationId: account.webhooks.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /account/webhooks\n  method: post\n  operationId: account.webhooks.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/webhooks/{id}\n  method: delete\n  operationId: account.webhooks.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/customers/{id}\n  method: get\n  operationId: account.customers.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/quotes\n  method: get\n\
  \  operationId: account.quotes.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/quotes\n  method: post\n  operationId: account.quotes.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/quotes/{id}\n  method: get\n  operationId: account.quotes.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/quotes/{id}/send\n  method: post\n  operationId: account.quotes.send\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n\
  \      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner\n  method: get\n  operationId: partner.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/businesses\n  method: get\n  operationId: partner.businesses.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/businesses\n  method: post\n  operationId: partner.businesses.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/businesses/{slug}\n\
  \  method: get\n  operationId: partner.businesses.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/businesses/{slug}/invite\n  method: post\n  operationId: partner.businesses.invite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/bookingmachine-io/agentic-access/bookingmachine-io-agentic-access.yml
summary_line: 31 operations · 14 acting
tags:
- Company
- Booking
- Scheduling
- Appointments
- Local Services
- Quotes
- Payments
- MCP
- AI Agents
---
