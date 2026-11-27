---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 5
api_specs:
- filename: nisebookings-com-availability-api-openapi.yml
  format: yaml
  label: nisebookings Availability API
  slug: nisebookings-com-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nisebookings-com/openapi/nisebookings-com-availability-api-openapi.yml
- filename: nisebookings-com-bookings-api-openapi.yml
  format: yaml
  label: nisebookings Bookings API
  slug: nisebookings-com-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nisebookings-com/openapi/nisebookings-com-bookings-api-openapi.yml
- filename: nisebookings-com-catalogue-api-openapi.yml
  format: yaml
  label: nisebookings Catalogue API
  slug: nisebookings-com-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nisebookings-com/openapi/nisebookings-com-catalogue-api-openapi.yml
- filename: nisebookings-com-events-api-openapi.yml
  format: yaml
  label: nisebookings Events API
  slug: nisebookings-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nisebookings-com/openapi/nisebookings-com-events-api-openapi.yml
- filename: nisebookings-com-packages-api-openapi.yml
  format: yaml
  label: nisebookings Packages API
  slug: nisebookings-com-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nisebookings-com/openapi/nisebookings-com-packages-api-openapi.yml
- filename: nisebookings-com-payments-api-openapi.yml
  format: yaml
  label: nisebookings Payments API
  slug: nisebookings-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nisebookings-com/openapi/nisebookings-com-payments-api-openapi.yml
- filename: nisebookings-com-sandbox-api-openapi.yml
  format: yaml
  label: nisebookings Sandbox API
  slug: nisebookings-com-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nisebookings-com/openapi/nisebookings-com-sandbox-api-openapi.yml
consequence_counts:
  physical: 2
  read: 5
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: nisebookings Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/public/{key}/bookings
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/public/{key}/quote
operation_count: 13
overview: 'nisebookings exposes 13 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 6 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: nisebookings
provider_slug: nisebookings-com
slug: nisebookings-com-agentic-access
source_filename: nisebookings-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/guide-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 5\n    acting: 8\n  by_consequence:\n    read: 5\n    write: 6\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/public/{key}/services\n  method: get\n  operationId: listServices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/{key}/slots\n  method: get\n  operationId: getSlots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/{key}/slots\n\
  \  method: post\n  operationId: postSlots\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/{key}/recurrence\n  method: post\n  operationId: postRecurrence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/{key}/quote\n  method: post\n  operationId: postQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/{key}/uploads\n  method: post\n  operationId: postUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/{key}/bookings\n  method: post\n  operationId: postBookings\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/{key}/bookings/{token}/reschedule\n  method: post\n  operationId: postBookingReschedule\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/{key}/payments/{token}\n  method: get\n  operationId: getPayment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/{key}/packages/{token}\n  method: get\n  operationId: getPackage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/{key}/events\n  method: get\n  operationId: listEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/{key}/events/{id}/tickets\n  method: post\n  operationId:\
  \ postTickets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/sandbox\n  method: post\n  operationId: createSandbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/nisebookings-com/agentic-access/nisebookings-com-agentic-access.yml
summary_line: 13 operations · 8 acting
tags:
- Booking
- Software-as-a-Service
- Scheduling
- Payments
---
