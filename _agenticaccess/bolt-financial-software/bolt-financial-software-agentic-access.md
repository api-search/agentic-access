---
acting_count: 22
action_class_counts:
  acting: 22
  connected: 9
api_specs:
- filename: bolt-financial-software-account-api-openapi.yml
  format: yaml
  label: Bolt Financial Software Account API
  slug: bolt-financial-software-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolt-financial-software/openapi/bolt-financial-software-account-api-openapi.yml
- filename: bolt-financial-software-configuration-api-openapi.yml
  format: yaml
  label: Bolt Financial Software Configuration API
  slug: bolt-financial-software-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolt-financial-software/openapi/bolt-financial-software-configuration-api-openapi.yml
- filename: bolt-financial-software-oauth-api-openapi.yml
  format: yaml
  label: Bolt Financial Software OAuth API
  slug: bolt-financial-software-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolt-financial-software/openapi/bolt-financial-software-oauth-api-openapi.yml
- filename: bolt-financial-software-orders-api-openapi.yml
  format: yaml
  label: Bolt Financial Software Orders API
  slug: bolt-financial-software-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolt-financial-software/openapi/bolt-financial-software-orders-api-openapi.yml
- filename: bolt-financial-software-statements-api-openapi.yml
  format: yaml
  label: Bolt Financial Software Statements API
  slug: bolt-financial-software-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolt-financial-software/openapi/bolt-financial-software-statements-api-openapi.yml
- filename: bolt-financial-software-testing-api-openapi.yml
  format: yaml
  label: Bolt Financial Software Testing API
  slug: bolt-financial-software-testing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolt-financial-software/openapi/bolt-financial-software-testing-api-openapi.yml
- filename: bolt-financial-software-transactions-api-openapi.yml
  format: yaml
  label: Bolt Financial Software Transactions API
  slug: bolt-financial-software-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolt-financial-software/openapi/bolt-financial-software-transactions-api-openapi.yml
- filename: bolt-financial-software-webhooks-api-openapi.yml
  format: yaml
  label: Bolt Financial Software Webhooks API
  slug: bolt-financial-software-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolt-financial-software/openapi/bolt-financial-software-webhooks-api-openapi.yml
consequence_counts:
  physical: 6
  read: 9
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Bolt Financial Software Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/account/payment_methods
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/account/payment_methods/{payment_method_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/merchant/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/merchant/track_shipment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/merchant/transactions/credit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/shipments/mock_bolt_shipping
operation_count: 31
overview: 'Bolt Financial Software exposes 31 API operations that an AI agent could call, of which 22 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read, 16 write, and 6 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Bolt Financial Software
provider_slug: bolt-financial-software
slug: bolt-financial-software-agentic-access
source_filename: bolt-financial-software-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: generated\nsource: openapi/bolt-financial-software-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 31\n  by_action_class:\n    connected: 9\n    acting: 22\n  by_consequence:\n    read: 9\n    write: 16\n    physical: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - bolt.account.manage\n    - bolt.account.view\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account\n  method: post\n  operationId: createAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n   \
  \ audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/profile\n  method: patch\n  operationId: updateAccountProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - bolt.account.manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/addresses\n  method: post\n  operationId: addAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - bolt.account.manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/addresses/{id}\n\
  \  method: delete\n  operationId: deleteAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - bolt.account.manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/addresses/{id}\n  method: post\n  operationId: replaceAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - bolt.account.manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/addresses/{id}\n  method: put\n  operationId: editAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - bolt.account.manage\n    audience: null\n   \
  \ token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/exists\n  method: get\n  operationId: detectAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - bolt.account.manage\n    - bolt.account.view\n- path: /v1/account/payment_methods\n  method: post\n  operationId: addPaymentMethod\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - bolt.account.manage\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/payment_methods/{payment_method_id}\n  method: delete\n  operationId: deletePaymentMethod\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - bolt.account.manage\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/merchant/callbacks\n  method: get\n  operationId: getMerchantCallbacks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/merchant/callbacks\n  method: post\n  operationId: setMerchantCallbacks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/merchant/identifiers\n \
  \ method: get\n  operationId: getMerchantIdentifiers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/merchant/orders\n  method: post\n  operationId: createOrderToken\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/merchant/statement\n  method: post\n  operationId: getStatements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - X-API-Key\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/merchant/track_shipment\n  method: post\n  operationId: trackOrder\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    scope:\n    - X-API-Key\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/merchant/transactions/authorize\n  method: post\n  operationId: authorizeTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/merchant/transactions/capture\n  method: post\n  operationId: captureTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/merchant/transactions/credit\n  method: post\n  operationId: refundTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/merchant/transactions/review\n  method: post\n  operationId: reviewTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/merchant/transactions/void\n  method: post\n  operationId: voidTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/merchant/transactions/{REFERENCE}\n  method: get\n  operationId: getTransactionDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/merchant/transactions/{REFERENCE}\n  method: patch\n  operationId: updateTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/oauth/token\n  method: post\n  operationId: OAuthToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n \
  \   token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - bolt.account.manage\n    - bolt.account.view\n- path: /v1/shipments/mock_bolt_shipping\n  method: post\n  operationId: testShipping\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks\n  method: get\n  operationId: queryWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n \
  \   subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{webhook_id}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{webhook_id}\n  method: get\n  operationId: getWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/testing/shopper/create\n  method: post\n  operationId: createTestingShopperAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/testing/card_token\n  method: get\n  operationId: getTestCreditCardToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/bolt-financial-software/agentic-access/bolt-financial-software-agentic-access.yml
summary_line: 31 operations · 22 acting
tags:
- Company
- Payments
- Checkout
- Fraud Prevention
---
