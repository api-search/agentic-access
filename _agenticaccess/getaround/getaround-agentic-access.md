---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 19
api_specs:
- filename: getaround-cars-api-openapi.yml
  format: yaml
  label: Getaround Cars API
  slug: getaround-cars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getaround/openapi/getaround-cars-api-openapi.yml
- filename: getaround-checkouts-api-openapi.yml
  format: yaml
  label: Getaround Checkouts API
  slug: getaround-checkouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getaround/openapi/getaround-checkouts-api-openapi.yml
- filename: getaround-driverinvoicingdata-api-openapi.yml
  format: yaml
  label: Getaround Driver Invoicing Data API
  slug: getaround-driverinvoicingdata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getaround/openapi/getaround-driverinvoicingdata-api-openapi.yml
- filename: getaround-invoices-api-openapi.yml
  format: yaml
  label: Getaround Invoices API
  slug: getaround-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getaround/openapi/getaround-invoices-api-openapi.yml
- filename: getaround-messages-api-openapi.yml
  format: yaml
  label: Getaround Messages API
  slug: getaround-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getaround/openapi/getaround-messages-api-openapi.yml
- filename: getaround-payouts-api-openapi.yml
  format: yaml
  label: Getaround Payouts API
  slug: getaround-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getaround/openapi/getaround-payouts-api-openapi.yml
- filename: getaround-rentals-api-openapi.yml
  format: yaml
  label: Getaround Rentals API
  slug: getaround-rentals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getaround/openapi/getaround-rentals-api-openapi.yml
- filename: getaround-unavailabilities-api-openapi.yml
  format: yaml
  label: Getaround Unavailabilities API
  slug: getaround-unavailabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getaround/openapi/getaround-unavailabilities-api-openapi.yml
- filename: getaround-users-api-openapi.yml
  format: yaml
  label: Getaround Users API
  slug: getaround-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getaround/openapi/getaround-users-api-openapi.yml
- filename: getaround-check-ins-api-openapi.yml
  format: yaml
  label: Getaround Check Ins API
  slug: getaround-check-ins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getaround/openapi/getaround-check-ins-api-openapi.yml
consequence_counts:
  read: 19
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Getaround Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 22
overview: 'Getaround exposes 22 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Getaround
provider_slug: getaround
slug: getaround-agentic-access
source_filename: getaround-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: generated\nsource: openapi/getaround-owner-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    connected: 19\n    acting: 3\n  by_consequence:\n    read: 19\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /driver_invoicing_data.json\n  method: get\n  operationId: getDriverInvoicingData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /driver_invoicing_data/{id}.json\n  method: get\n  operationId: getDriverInvoicingDataByTransactionId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /invoices.json\n  method: get\n  operationId: getInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /invoices/{id}.json\n  method: get\n  operationId: getInvoiceById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payouts.json\n  method: get\n  operationId: getPayouts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payouts/{id}.json\n  method: get\n  operationId: getPayoutById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rentals.json\n  method: get\n  operationId: getRentals\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rentals/{id}.json\n  method: get\n  operationId: getRentalById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rentals/{rental_id}/invoices.json\n  method: get\n  operationId: getInvoicesForRental\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rentals/{rental_id}/messages.json\n  method: get\n  operationId: getMessagesForRental\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rentals/{rental_id}/messages.json\n  method: post\n  operationId: createMessages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rentals/{rental_id}/messages/{id}.json\n  method: get\n  operationId: getMessageById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rentals/{rental_id}/checkin.json\n  method: get\n  operationId: getCheckinByRentalId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rentals/{rental_id}/checkout.json\n  method: get\n  operationId: getCheckoutByRentalId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cars.json\n  method: get\n  operationId: getCars\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cars/{id}.json\n  method: get\n  operationId: getCarById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{id}.json\n  method: get\n  operationId: getUserById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /checkins.json\n  method: get\n  operationId: getCheckins\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /checkouts.json\n  method: get\n  operationId: getCheckouts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cars/{car_id}/unavailabilities.json\n \
  \ method: get\n  operationId: getUnavailabilitiesForCar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cars/{car_id}/unavailabilities.json\n  method: post\n  operationId: createUnavailabilities\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cars/{car_id}/unavailabilities.json\n  method: delete\n  operationId: destroyUnavailability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/getaround/agentic-access/getaround-agentic-access.yml
summary_line: 22 operations · 3 acting
tags:
- Car Sharing
- Mobility
- Connected Vehicles
- Fleet Management
- Peer-to-Peer
- Discontinued
- Defunct
---
