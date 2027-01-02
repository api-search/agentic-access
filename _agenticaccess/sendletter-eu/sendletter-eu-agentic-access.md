---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 10
api_specs:
- filename: sendletter-eu-addresses-api-openapi.yml
  format: yaml
  label: SendLetter Addresses API
  slug: sendletter-eu-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendletter-eu/openapi/sendletter-eu-addresses-api-openapi.yml
- filename: sendletter-eu-invoices-api-openapi.yml
  format: yaml
  label: SendLetter Invoices API
  slug: sendletter-eu-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendletter-eu/openapi/sendletter-eu-invoices-api-openapi.yml
- filename: sendletter-eu-letters-api-openapi.yml
  format: yaml
  label: SendLetter Letters API
  slug: sendletter-eu-letters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendletter-eu/openapi/sendletter-eu-letters-api-openapi.yml
- filename: sendletter-eu-pricing-api-openapi.yml
  format: yaml
  label: SendLetter Pricing API
  slug: sendletter-eu-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendletter-eu/openapi/sendletter-eu-pricing-api-openapi.yml
- filename: sendletter-eu-webhooks-api-openapi.yml
  format: yaml
  label: SendLetter Webhooks API
  slug: sendletter-eu-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendletter-eu/openapi/sendletter-eu-webhooks-api-openapi.yml
consequence_counts:
  physical: 3
  read: 10
  safety-critical: 2
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: SendLetter Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/letters/{id}/cancel
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/webhooks/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/letters
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/letters/prepare
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/webhooks
operation_count: 18
overview: 'SendLetter exposes 18 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 3 write, 3 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SendLetter
provider_slug: sendletter-eu
slug: sendletter-eu-agentic-access
source_filename: sendletter-eu-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/sendletter-eu-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    acting: 8\n    connected: 10\n  by_consequence:\n    physical: 3\n    read: 10\n    safety-critical: 2\n    write: 3\n  human_in_the_loop_required: 2\noperations:\n- path: /api/v1/letters/prepare\n  method: post\n  operationId: prepareLetter\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/letters\n\
  \  method: post\n  operationId: sendLetter\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/letters\n  method: get\n  operationId: listLetters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/letters/{id}\n  method: get\n  operationId: getLetter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/letters/{id}/cancel\n  method: post\n  operationId: cancelLetter\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/letters/{id}/pdf\n  method: get\n  operationId: downloadLetter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/invoices\n  method: get\n  operationId: listInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/invoices/{id}/pdf\n  method: get\n  operationId: downloadInvoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/credit-notes/{id}/pdf\n  method: get\n  operationId: downloadCreditNote\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/addresses/validate\n  method: post\n  operationId: validateAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/addresses\n  method: get\n  operationId: listAddresses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/addresses\n  method: post\n  operationId: saveAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/addresses/{id}\n  method: delete\n  operationId: deleteAddress\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks\n  method: post\n  operationId: subscribeWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{id}\n  method: delete\n  operationId: unsubscribeWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/quote\n  method: post\n  operationId: quoteLetter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/countries\n  method: get\n  operationId: listCountries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/sendletter-eu/agentic-access/sendletter-eu-agentic-access.yml
summary_line: 18 operations · 8 acting · 2 human-in-the-loop
tags:
- Company
- Online Service
- Letter
- Europe
---
