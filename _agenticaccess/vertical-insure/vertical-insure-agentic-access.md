---
acting_count: 67
action_class_counts:
  acting: 67
  connected: 20
api_specs:
- filename: vertical-insure-customer-api-openapi.yml
  format: yaml
  label: Vertical Insure Customer API
  slug: vertical-insure-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertical-insure/openapi/vertical-insure-customer-api-openapi.yml
- filename: vertical-insure-document-signatures-api-openapi.yml
  format: yaml
  label: Vertical Insure Document Signatures API
  slug: vertical-insure-document-signatures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertical-insure/openapi/vertical-insure-document-signatures-api-openapi.yml
- filename: vertical-insure-events-api-openapi.yml
  format: yaml
  label: Vertical Insure Events API
  slug: vertical-insure-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertical-insure/openapi/vertical-insure-events-api-openapi.yml
- filename: vertical-insure-partner-api-openapi.yml
  format: yaml
  label: Vertical Insure Partner API
  slug: vertical-insure-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertical-insure/openapi/vertical-insure-partner-api-openapi.yml
- filename: vertical-insure-policies-api-openapi.yml
  format: yaml
  label: Vertical Insure Policies API
  slug: vertical-insure-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertical-insure/openapi/vertical-insure-policies-api-openapi.yml
- filename: vertical-insure-products-api-openapi.yml
  format: yaml
  label: Vertical Insure Products API
  slug: vertical-insure-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertical-insure/openapi/vertical-insure-products-api-openapi.yml
- filename: vertical-insure-purchase-bind-policies-api-openapi.yml
  format: yaml
  label: Vertical Insure Purchase & Bind Policies API
  slug: vertical-insure-purchase-bind-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertical-insure/openapi/vertical-insure-purchase-bind-policies-api-openapi.yml
- filename: vertical-insure-quotes-api-openapi.yml
  format: yaml
  label: Vertical Insure Quotes API
  slug: vertical-insure-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertical-insure/openapi/vertical-insure-quotes-api-openapi.yml
- filename: vertical-insure-reports-api-openapi.yml
  format: yaml
  label: Vertical Insure Reports API
  slug: vertical-insure-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertical-insure/openapi/vertical-insure-reports-api-openapi.yml
- filename: vertical-insure-room-block-protection-api-openapi.yml
  format: yaml
  label: Vertical Insure Room Block Protection API
  slug: vertical-insure-room-block-protection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertical-insure/openapi/vertical-insure-room-block-protection-api-openapi.yml
- filename: vertical-insure-uploads-api-openapi.yml
  format: yaml
  label: Vertical Insure Uploads API
  slug: vertical-insure-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertical-insure/openapi/vertical-insure-uploads-api-openapi.yml
- filename: vertical-insure-webhooks-api-openapi.yml
  format: yaml
  label: Vertical Insure Webhooks API
  slug: vertical-insure-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vertical-insure/openapi/vertical-insure-webhooks-api-openapi.yml
consequence_counts:
  physical: 21
  read: 20
  write: 46
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Vertical Insure Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/purchase/builders-risk
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/purchase/event-exhibitor-liability
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/purchase/event-host-cancellation
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/purchase/event-host-cancellation-pp
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/purchase/event-host-liability
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/purchase/event-host-liability-rental-coverage
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/purchase/gap-medical
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/purchase/hunting-lease-liability
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/purchase/membership-insurance
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/purchase/pet-insurance
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/purchase/registration-cancellation
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/purchase/shipping
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/purchase/team-registration
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/purchase/ticket-refund
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/purchase/travel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/purchase/tuition
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/purchase/{productCode}/batch
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/quote/event-deposit-cancellation
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/quote/shipping
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/quote/ticket-refund
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/purchase
operation_count: 87
overview: 'Vertical Insure exposes 87 API operations that an AI agent could call, of which 67 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read, 46 write, and 21 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Vertical Insure
provider_slug: vertical-insure
slug: vertical-insure-agentic-access
source_filename: vertical-insure-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/vertical-insure-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 87\n  by_action_class:\n    acting: 67\n    connected: 20\n  by_consequence:\n    write: 46\n    read: 20\n    physical: 21\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/auth/customer/secret\n  method: post\n  operationId: create-customer-client-secret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/partner/secret\n  method: post\n  operationId: create-partner-client-secret\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/document-signatures/{quote_id}\n  method: post\n  operationId: create-document-signature\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/document-signatures/{quote_id}/complete\n  method: post\n  operationId: complete-document-signature\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/events\n  method: get\n  operationId: event-list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events\n  method: post\n  operationId: event-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events/{event_id}\n  method: get\n  operationId: event-get-by-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/{event_id}/vendors\n  method: get\n  operationId: event-get-vendors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/{event_id}/vendors/batch\n  method: get\n  operationId: event-get-vendors-by-ids\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/{event_id}/vendors/{vendor_id}/status\n  method: put\n  operationId: event-update-vendor-status\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partners/certificate\n  method: post\n  operationId: create-partner-certificate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partners/onboard\n  method: post\n  operationId: onboard-limited-partner\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/policies/{policy_number}\n  method: get\n  operationId: get-policy-details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/policies/{policy_number}/cancel\n  method: post\n  operationId: submit-policy-cancellation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n  \
  \    - high-value\n    audit: required\n- path: /v1/policies/{policy_number}/document\n  method: get\n  operationId: policy-get-document\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/policies/{policy_number}/endorsement\n  method: post\n  operationId: create-policy-endorsement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/products/event-exhibitor-liability/events\n  method: get\n  operationId: get-product-event-exhibitor-liability-event\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/products/event-exhibitor-liability/events/underwrite\n\
  \  method: post\n  operationId: underwrite-product-event-exhibitor-liability-event\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/products/event-host-cancellation/add-ons\n  method: post\n  operationId: product-event-host-cancellation-add-ons\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/products/event-host-cancellation/event-types\n  method: get\n  operationId: product-event-host-cancellation-event-types\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/products/gap-medical/age-bands\n  method: get\n  operationId: product-gap-medical-age-bands\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/products/gap-medical/covered-sport\n  method: post\n  operationId: product-gap-medical-covered-sport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/products/pet-insurance/age\n  method: get\n  operationId: product-pet-insurance-ages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/products/pet-insurance/breeds\n  method: get\n  operationId: product-pet-insurance-breeds\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/products/stay-to-play/events\n  method: post\n  operationId: product-stay-to-play-events-confirm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/products/stay-to-play/events/underwrite\n  method: post\n  operationId: product-stay-to-play-events-underwrite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/products/stay-to-play/events/{eventId}\n  method: put\n\
  \  operationId: product-stay-to-play-events-status-update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/products/travel/destination-countries\n  method: get\n  operationId: product-travel-destination-countries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/purchase/builders-risk\n  method: post\n  operationId: purchase-builders-risk\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/purchase/event-exhibitor-liability\n  method: post\n  operationId: purchase-event-exhibitor-liability\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/purchase/event-host-cancellation\n  method: post\n  operationId: issue-event-host-cancellation\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/purchase/event-host-cancellation-pp\n  method: post\n  operationId: issue-event-host-cancellation-pp\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/purchase/event-host-liability\n  method: post\n  operationId: issue-event-host-liability\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/purchase/event-host-liability-rental-coverage\n  method: post\n  operationId: issue-event-host-liability_1\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/purchase/gap-medical\n  method: post\n  operationId: purchase-gap-medical\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/purchase/hunting-lease-liability\n  method: post\n  operationId: purchase-hunting-lease-liability\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/purchase/membership-insurance\n  method: post\n  operationId: purchase-membership-insurance\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/purchase/pet-insurance\n  method: post\n  operationId: purchase-pet-insurance\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/purchase/registration-cancellation\n  method: post\n\
  \  operationId: purchase-registration-cancellation\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/purchase/shipping\n  method: post\n  operationId: purchase-shipping\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/purchase/team-registration\n  method: post\n  operationId: purchase-team-registration\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/purchase/ticket-refund\n  method: post\n  operationId: purchase-ticket-refund\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/purchase/travel\n  method: post\n  operationId: purchase-travel\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n   \
  \   - abnormal\n      - high-value\n    audit: required\n- path: /v1/purchase/tuition\n  method: post\n  operationId: purchase-tuition\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/purchase/{productCode}/batch\n  method: post\n  operationId: purchase-batch\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/quote/builders-risk\n  method: post\n  operationId: quote-builders-risk\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/quote/event-deposit-cancellation\n  method: post\n  operationId: quote-event-deposit-cancellation\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/quote/event-exhibitor-liability\n  method: post\n  operationId: quote-event-exhibitor-liability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/quote/event-host-cancellation\n  method: post\n  operationId: quote-event-host-cancellation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/quote/event-host-cancellation-pp\n  method: post\n  operationId: quote-event-host-cancellation-pp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/quote/event-host-liability\n  method: post\n  operationId: quote-event-host-liability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/quote/event-host-liability-rental-coverage\n  method: post\n  operationId: quote-event-host-liability-rental-coverage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/quote/gap-medical\n  method: post\n  operationId: quote-gap-medical\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/quote/hunting-lease-liability\n\
  \  method: post\n  operationId: quote-hunting-lease-liability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/quote/membership-insurance\n  method: post\n  operationId: quote-membership-insurance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/quote/registration-cancellation\n  method: post\n  operationId: quote-registration-cancellation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/quote/shipping\n  method: post\n  operationId: quote-shipping\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/quote/surety-bond-probate\n  method: post\n  operationId: quote-surety-bonds-probate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/quote/team-registration\n  method: post\n  operationId: quote-team-registration\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/quote/ticket-refund\n  method: post\n  operationId: quote-ticket-refund\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/quote/travel\n  method: post\n  operationId: quote-travel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/quote/tuition\n  method: post\n  operationId: quote-tuition\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/quote/{productCode}/batch\n  method: post\n  operationId: quote-batch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/quote/{productCode}/short-link\n  method: post\n  operationId: create-quote-short-link\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/quote/{productCode}/{quoteId}\n  method: get\n  operationId: get-quote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/uploads\n  method: post\n  operationId: create-upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/uploads/{uploadId}\n  method: get\n  operationId: fetch-upload\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/uploads/{uploadId}/confirm\n  method: post\n  operationId: confirm-upload\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks\n  method: get\n  operationId: webhook-list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: post\n  operationId: webhook-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{webhook_id}\n  method: get\n  operationId: webhook-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /v1/webhooks/{webhook_id}\n  method: put\n  operationId: webhook-update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{webhook_id}\n  method: delete\n  operationId: webhook-delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/partners/{partner_id}/domains\n  method: get\n  operationId: list-partner-domains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/partners/{partner_id}/domains\n\
  \  method: post\n  operationId: add-partner-domain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/partners/{partner_id}/domains/{domain_id}\n  method: delete\n  operationId: delete-partner-domain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/purchase\n  method: post\n  operationId: purchase-v2\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/quote/booking-protection\n  method: post\n  operationId: quote-booking-protection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/quote/collectibles\n  method: post\n  operationId: quote-collectibles-v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/quote/event-cancellation/stay-to-play\n  method: post\n  operationId: quote-stay-to-play\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/quote/pet\n  method: post\n  operationId: quote-pet-protection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/quote/renters\n  method: post\n  operationId: quote-renters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/quote/travel\n  method: post\n  operationId: quote-travel-insurance\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/report/policy\n  method: post\n  operationId: create-policy-report\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/report/policy/{report_id}\n  method: get\n  operationId: get-policy-report\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/report/marketing-payouts\n  method: get\n  operationId: list-marketing-payout-reports\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/report/marketing-payouts/{report_id}\n  method: get\n  operationId: get-marketing-payout-report\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/vertical-insure/agentic-access/vertical-insure-agentic-access.yml
summary_line: 87 operations · 67 acting
tags:
- Company
- Insurance
- Embedded Insurance
- Insurtech
- Vertical SaaS
- Payments
- Webhook
---
