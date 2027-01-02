---
acting_count: 15
action_class_counts:
  acting: 15
  connected: 24
api_specs:
- filename: tronergy-io-api-keys-api-openapi.yml
  format: yaml
  label: Tronergy API keys API
  slug: tronergy-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tronergy-io/openapi/tronergy-io-api-keys-api-openapi.yml
- filename: tronergy-io-balance-api-openapi.yml
  format: yaml
  label: Tronergy Balance API
  slug: tronergy-io-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tronergy-io/openapi/tronergy-io-balance-api-openapi.yml
- filename: tronergy-io-batches-api-openapi.yml
  format: yaml
  label: Tronergy Batches API
  slug: tronergy-io-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tronergy-io/openapi/tronergy-io-batches-api-openapi.yml
- filename: tronergy-io-checkout-api-openapi.yml
  format: yaml
  label: Tronergy Checkout API
  slug: tronergy-io-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tronergy-io/openapi/tronergy-io-checkout-api-openapi.yml
- filename: tronergy-io-operations-api-openapi.yml
  format: yaml
  label: Tronergy Operations API
  slug: tronergy-io-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tronergy-io/openapi/tronergy-io-operations-api-openapi.yml
- filename: tronergy-io-pricing-api-openapi.yml
  format: yaml
  label: Tronergy Pricing API
  slug: tronergy-io-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tronergy-io/openapi/tronergy-io-pricing-api-openapi.yml
- filename: tronergy-io-relays-api-openapi.yml
  format: yaml
  label: Tronergy Relays API
  slug: tronergy-io-relays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tronergy-io/openapi/tronergy-io-relays-api-openapi.yml
- filename: tronergy-io-webhooks-api-openapi.yml
  format: yaml
  label: Tronergy Webhooks API
  slug: tronergy-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tronergy-io/openapi/tronergy-io-webhooks-api-openapi.yml
consequence_counts:
  physical: 5
  read: 24
  safety-critical: 1
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Tronergy Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /customer_api_keys/portal/keys
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /energy_shop/public/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /energy_shop/public/orders/{id}/payment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /energy_shop/public/quote
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /webhooks/portal/deliveries/{id}/redeliver
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /webhooks/portal/endpoints/{id}/test
operation_count: 39
overview: 'Tronergy exposes 39 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read, 9 write, 5 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tronergy
provider_slug: tronergy-io
slug: tronergy-io-agentic-access
source_filename: tronergy-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/tronergy-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 39\n  by_action_class:\n    connected: 24\n    acting: 15\n  by_consequence:\n    read: 24\n    write: 9\n    physical: 5\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /relayer_tron/public/rate\n  method: get\n  operationId: getRate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /relayer_tron/public/price-feed\n  method: get\n  operationId: getPriceFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /relayer_tron/public/price-history\n  method: get\n  operationId: getPriceHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chain_relayers/portal/estimate\n  method: post\n  operationId: estimateRelay\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chain_relayers/portal/construct-tx\n  method: post\n  operationId: constructTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chain_relayers/portal/execute\n  method: post\n  operationId: executeRelay\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chain_relayers/portal/providers\n  method: get\n  operationId: listModes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chain_relayers/portal/operations\n  method: get\n  operationId: listOperations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chain_relayers/portal/operations/{id}\n  method: get\n  operationId: getOperation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chain_relayers/portal/operations/{id}/cancel\n  method: post\n\
  \  operationId: cancelOperation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chain_relayers/portal/operations/stats\n  method: get\n  operationId: getOperationStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chain_relayers/portal/stream\n  method: get\n  operationId: streamOperation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chain_relayers/portal/batch\n  method: post\n  operationId: submitBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n     \
  \ max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chain_relayers/portal/batch/{id}\n  method: get\n  operationId: getBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chain_relayers/portal/batch/{id}/retry\n  method: post\n  operationId: retryBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /gas_tank/portal/balance\n  method: get\n  operationId: getBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment_gateways/portal/deposit\n\
  \  method: get\n  operationId: getDepositAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gas_tank/portal/accounts\n  method: get\n  operationId: listBalances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gas_tank/portal/stats\n  method: get\n  operationId: getBalanceStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gas_tank/portal/transactions\n  method: get\n  operationId: listTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gas_tank/portal/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gas_tank/portal/accounts/{id}/alerts\n  method: get\n  operationId: getBalanceAlerts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/portal/endpoints\n  method: get\n  operationId: listWebhookEndpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/portal/endpoints\n  method: post\n  operationId: createWebhookEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/portal/endpoints/{id}\n  method: patch\n  operationId:\
  \ updateWebhookEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/portal/endpoints/{id}\n  method: delete\n  operationId: deleteWebhookEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/portal/endpoints/{id}/rotate-secret\n  method: post\n  operationId: rotateWebhookSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/portal/endpoints/{id}/test\n  method: post\n  operationId: testWebhookEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/portal/deliveries\n  method: get\n  operationId: listWebhookDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/portal/deliveries/{id}/redeliver\n  method: post\n  operationId: redeliverWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n \
  \     purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer_api_keys/portal/keys\n  method: get\n  operationId: listApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer_api_keys/portal/keys\n  method: delete\n  operationId: revokeApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /energy_shop/public/offer\n  method: get\n  operationId: getCheckoutOffer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /energy_shop/public/price\n  method: get\n  operationId: getCheckoutPrice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /energy_shop/public/quote\n  method: post\n  operationId: quoteCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /energy_shop/public/orders\n  method: post\n  operationId: createCheckoutOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /energy_shop/public/orders/{id}\n  method: get\n  operationId: getCheckoutOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /energy_shop/public/orders/{id}/payment\n  method: post\n  operationId: reportCheckoutPayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /energy_shop/public/payments/{txHash}\n  method: get\n  operationId: getCheckoutPayment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tronergy-io/agentic-access/tronergy-io-agentic-access.yml
summary_line: 39 operations · 15 acting · 1 human-in-the-loop
tags:
- Company
- TRON
- Blockchain
- Cryptocurrency
- USDT
- Energy Rental
- Payments
- Gasless Transactions
- Web3
---
