---
acting_count: 27
action_class_counts:
  acting: 27
  connected: 43
api_specs:
- filename: coingate-currencies-api-openapi.yml
  format: yaml
  label: CoinGate Currencies API
  slug: coingate-currencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coingate/openapi/coingate-currencies-api-openapi.yml
- filename: coingate-orders-api-openapi.yml
  format: yaml
  label: CoinGate Orders API
  slug: coingate-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coingate/openapi/coingate-orders-api-openapi.yml
- filename: coingate-refunds-api-openapi.yml
  format: yaml
  label: CoinGate Refunds API
  slug: coingate-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coingate/openapi/coingate-refunds-api-openapi.yml
- filename: coingate-send-requests-api-openapi.yml
  format: yaml
  label: CoinGate Send Requests API
  slug: coingate-send-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coingate/openapi/coingate-send-requests-api-openapi.yml
- filename: coingate-beneficiaries-api-openapi.yml
  format: yaml
  label: CoinGate Beneficiaries API
  slug: coingate-beneficiaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coingate/openapi/coingate-beneficiaries-api-openapi.yml
- filename: coingate-beneficiary-payout-settings-api-openapi.yml
  format: yaml
  label: CoinGate Beneficiary Payout Settings API
  slug: coingate-beneficiary-payout-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coingate/openapi/coingate-beneficiary-payout-settings-api-openapi.yml
- filename: coingate-billing-api-openapi.yml
  format: yaml
  label: CoinGate Billing API
  slug: coingate-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coingate/openapi/coingate-billing-api-openapi.yml
- filename: coingate-contacts-api-openapi.yml
  format: yaml
  label: CoinGate Contacts API
  slug: coingate-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coingate/openapi/coingate-contacts-api-openapi.yml
- filename: coingate-countries-api-openapi.yml
  format: yaml
  label: CoinGate Countries API
  slug: coingate-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coingate/openapi/coingate-countries-api-openapi.yml
- filename: coingate-deposits-api-openapi.yml
  format: yaml
  label: CoinGate Deposits API
  slug: coingate-deposits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coingate/openapi/coingate-deposits-api-openapi.yml
- filename: coingate-industries-api-openapi.yml
  format: yaml
  label: CoinGate Industries API
  slug: coingate-industries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coingate/openapi/coingate-industries-api-openapi.yml
- filename: coingate-invoice-api-openapi.yml
  format: yaml
  label: CoinGate Invoice API
  slug: coingate-invoice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coingate/openapi/coingate-invoice-api-openapi.yml
- filename: coingate-ledger-api-openapi.yml
  format: yaml
  label: CoinGate Ledger API
  slug: coingate-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coingate/openapi/coingate-ledger-api-openapi.yml
- filename: coingate-mass-payouts-api-openapi.yml
  format: yaml
  label: CoinGate Mass Payouts API
  slug: coingate-mass-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coingate/openapi/coingate-mass-payouts-api-openapi.yml
- filename: coingate-new-endpoint-api-openapi.yml
  format: yaml
  label: CoinGate New Endpoint API
  slug: coingate-new-endpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coingate/openapi/coingate-new-endpoint-api-openapi.yml
- filename: coingate-payment-channels-api-openapi.yml
  format: yaml
  label: CoinGate Payment Channels API
  slug: coingate-payment-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coingate/openapi/coingate-payment-channels-api-openapi.yml
- filename: coingate-payout-links-api-openapi.yml
  format: yaml
  label: CoinGate Payout Links API
  slug: coingate-payout-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coingate/openapi/coingate-payout-links-api-openapi.yml
- filename: coingate-ping-api-openapi.yml
  format: yaml
  label: CoinGate Ping API
  slug: coingate-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coingate/openapi/coingate-ping-api-openapi.yml
- filename: coingate-platforms-api-openapi.yml
  format: yaml
  label: CoinGate Platforms API
  slug: coingate-platforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coingate/openapi/coingate-platforms-api-openapi.yml
- filename: coingate-rates-api-openapi.yml
  format: yaml
  label: CoinGate Rates API
  slug: coingate-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coingate/openapi/coingate-rates-api-openapi.yml
consequence_counts:
  physical: 12
  read: 43
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CoinGate Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /beneficiary_payout_settings
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /invoice/{uuid}/request-void
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /mass_payouts
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /mass_payouts/exchange
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /mass_payouts/{id}/confirm
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/{order_id}/refunds
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment_channels
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment_channels/{id}/addresses
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payout_links
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /payout_links/{id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /send_requests
operation_count: 70
overview: 'CoinGate exposes 70 API operations that an AI agent could call, of which 27 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 43 read, 15 write, and 12 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CoinGate
provider_slug: coingate
slug: coingate-agentic-access
source_filename: coingate-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/coingate-beneficiaries-api-openapi.yml, openapi/coingate-beneficiary-payout-settings-api-openapi.yml,\n  openapi/coingate-billing-api-openapi.yml, openapi/coingate-contacts-api-openapi.yml, openapi/coingate-conversions-api-openapi.yml,\n  openapi/coingate-countries-api-openapi.yml, openapi/coingate-currencies-api-openapi.yml, openapi/coingate-deposits-api-openapi.yml,\n  openapi/coingate-industries-api-openapi.yml, openapi/coingate-invoice-api-openapi.yml, openapi/coingate-ledger-api-openapi.yml,\n  openapi/coingate-mass-payouts-api-openapi.yml, openapi/coingate-new-endpoint-api-openapi.yml,\n  openapi/coingate-orders-api-openapi.yml, openapi/coingate-payment-channels-api-openapi.yml,\n  openapi/coingate-payout-links-api-openapi.yml, openapi/coingate-ping-api-openapi.yml, openapi/coingate-platforms-api-openapi.yml,\n  openapi/coingate-rates-api-openapi.yml, openapi/coingate-refunds-api-openapi.yml, openapi/coingate-send-requests-api-openapi.yml\n\
  description: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 70\n  by_action_class:\n    acting: 27\n    connected: 43\n  by_consequence:\n    write: 15\n    read: 43\n    physical: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /beneficiaries\n  method: post\n  operationId: create-beneficiary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /beneficiaries\n  method: get\n  operationId: list-beneficiaries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /beneficiaries/{id}\n  method: get\n  operationId: get-beneficiary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /beneficiary_payout_settings\n  method: post\n  operationId: create-beneficiary-payout-setting\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/contacts\n  method: post\n  operationId: create-billing-contact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /billing/contacts\n  method: get\n  operationId: list-billing-contacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/contacts/{id}\n  method: get\n  operationId: get-billing-contact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/contacts/{id}\n  method: delete\n  operationId: delete-billing-contact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/products\n  method: post\n  operationId: create-billing-product\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/products\n  method: get\n  operationId: list-billing-products\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/products/{id}\n  method: get\n  operationId: get-billing-product\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/products/{id}\n  method: delete\n  operationId: delete-billing-product\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n    \
  \  - high-value\n    audit: required\n- path: /billing/requests\n  method: post\n  operationId: create-billing-request\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/requests\n  method: get\n  operationId: list-billing-requests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/requests/{id}\n  method: get\n  operationId: get-billing-request\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/recurrings\n  method: get\n  operationId: list-billing-requests-1\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/recurrings\n  method: post\n  operationId: create-billing-request-1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/recurrings/{id}\n  method: get\n  operationId: list-billing-requests-1-1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/recurrings/{id}/discontinue\n  method: patch\n  operationId: list-billing-requests-1-1-1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /contacts\n  method: post\n  operationId: post_contacts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts\n  method: get\n  operationId: get_contacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts/{id}\n  method: get\n  operationId: get_contacts-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts/{id}/upload-documents\n  method: post\n  operationId: post_contacts-id-upload-documents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ledger/conversions\n  method: post\n  operationId: create-conversion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ledger/conversions\n  method: get\n  operationId: list-conversions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /countries/merchants\n  method: get\n  operationId: get_countries-merchants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /countries/shoppers\n  method: get\n  operationId: get_countries-shoppers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /currencies\n  method: get\n  operationId: currencies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deposits/supported-currencies\n  method: get\n  operationId: deposit-supported-currencies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /industries\n  method: get\n  operationId: list-industries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /invoice/{uuid}/request-void\n  method: post\n  operationId: void-request\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invoice/{uuid}/request-void\n  method: get\n  operationId: get-void-request\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /invoice/{uuid}\n  method: get\n  operationId: invoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ledger/accounts\n  method: get\n  operationId: ledger-accounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /ledger/transactions\n  method: get\n  operationId: list-transactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ledger/conversions\n  method: post\n  operationId: create-conversion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ledger/conversions\n  method: get\n  operationId: list-conversions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ledger/conversions/{id}/confirm\n  method: patch\n  operationId: confirm-conversion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ledger/conversions/{id}/cancel\n  method: patch\n  operationId: cancel-conversion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ledger/conversions/{id}\n  method: get\n  operationId: get-conversion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ledger/conversions/rates\n  method: get\n  operationId: conversion-rates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /mass_payouts\n  method: post\n  operationId: create-mass-payout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mass_payouts\n  method: get\n  operationId: list-mass-payouts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mass_payouts/exchange\n  method: post\n  operationId: create-mass-payout-exchange\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /mass_payouts/{id}\n  method: get\n  operationId: get-mass-payout\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mass_payouts/{id}/confirm\n  method: patch\n  operationId: confirm-mass-payout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mass_payouts/:id/entries\n  method: get\n  operationId: get-mass-payout-entries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mass_payouts/{mass_payout_id}/entries/{entry_id}\n  method: get\n  operationId:\
  \ show-entry-of-mass-payout\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /new-endpoint\n  method: post\n  operationId: post_new-endpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders\n  method: post\n  operationId: create-order\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders\n  method: get\n  operationId: list-orders\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/{id}\n  method: get\n  operationId: get-order\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment_channels\n  method: post\n  operationId: post_payment-channels\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment_channels\n  method: get\n  operationId: get_payment-channels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment_channels/supported-currencies\n\
  \  method: get\n  operationId: get_payment-channels-supported-currencies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment_channels/{id}/addresses\n  method: post\n  operationId: post_payment-channels-id-addresses\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment_channels/{id}\n  method: get\n  operationId: get_payment-channels-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payout_links\n  method: post\n  operationId: create-payout-link\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payout_links\n  method: get\n  operationId: list-payout-links\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payout_links/{id}\n  method: get\n  operationId: get-payout-link\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payout_links/{id}/cancel\n  method: patch\n  operationId: cancel-payout-link\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ping\n  method: get\n  operationId: ping\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platforms\n  method: get\n  operationId: platforms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platforms/{id_name}/available\n  method: get\n  operationId: platform-available\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rates/merchant/{from}/{to}\n  method: get\n  operationId: get-rate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /rates\n  method: get\n  operationId: list-rates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/{order_id}/refunds\n  method: post\n  operationId: create-refund\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /send_requests\n  method: post\n  operationId: create-send\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n  \
  \  audit: required\n- path: /send_requests\n  method: get\n  operationId: list-send\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /send_requests/{id}\n  method: get\n  operationId: get-send\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/coingate/agentic-access/coingate-agentic-access.yml
summary_line: 70 operations · 27 acting
tags:
- Cryptocurrency
- Payments
- Payment Gateway
- Fintech
- Bitcoin
- Ethereum
- Merchant Services
---
