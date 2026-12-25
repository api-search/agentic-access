---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 40
api_specs:
- filename: kiwify-account-api-openapi.yml
  format: yaml
  label: Kiwify Account API
  slug: kiwify-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-account-api-openapi.yml
- filename: kiwify-affiliados-api-openapi.yml
  format: yaml
  label: Kiwify Affiliados API
  slug: kiwify-affiliados-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-affiliados-api-openapi.yml
- filename: kiwify-autenticacao-api-openapi.yml
  format: yaml
  label: Kiwify Autenticação API
  slug: kiwify-autenticacao-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-autenticacao-api-openapi.yml
- filename: kiwify-boleto-payments-api-openapi.yml
  format: yaml
  label: Kiwify Boleto Payments API
  slug: kiwify-boleto-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-boleto-payments-api-openapi.yml
- filename: kiwify-conta-api-openapi.yml
  format: yaml
  label: Kiwify Conta API
  slug: kiwify-conta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-conta-api-openapi.yml
- filename: kiwify-eventos-api-openapi.yml
  format: yaml
  label: Kiwify Eventos API
  slug: kiwify-eventos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-eventos-api-openapi.yml
- filename: kiwify-financeiro-api-openapi.yml
  format: yaml
  label: Kiwify Financeiro API
  slug: kiwify-financeiro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-financeiro-api-openapi.yml
- filename: kiwify-med-incoming-infractions-api-openapi.yml
  format: yaml
  label: Kiwify MED Incoming Infractions API
  slug: kiwify-med-incoming-infractions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-med-incoming-infractions-api-openapi.yml
- filename: kiwify-med-outgoing-disputes-api-openapi.yml
  format: yaml
  label: Kiwify MED Outgoing Disputes API
  slug: kiwify-med-outgoing-disputes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-med-outgoing-disputes-api-openapi.yml
- filename: kiwify-parcelado-api-openapi.yml
  format: yaml
  label: Kiwify Parcelado API
  slug: kiwify-parcelado-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-parcelado-api-openapi.yml
- filename: kiwify-pix-api-openapi.yml
  format: yaml
  label: Kiwify PIX API
  slug: kiwify-pix-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-pix-api-openapi.yml
- filename: kiwify-pix-qr-codes-api-openapi.yml
  format: yaml
  label: Kiwify PIX QR Codes API
  slug: kiwify-pix-qr-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-pix-qr-codes-api-openapi.yml
- filename: kiwify-pix-refunds-api-openapi.yml
  format: yaml
  label: Kiwify PIX Refunds API
  slug: kiwify-pix-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-pix-refunds-api-openapi.yml
- filename: kiwify-produtos-api-openapi.yml
  format: yaml
  label: Kiwify Produtos API
  slug: kiwify-produtos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-produtos-api-openapi.yml
- filename: kiwify-transactions-api-openapi.yml
  format: yaml
  label: Kiwify Transactions API
  slug: kiwify-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-transactions-api-openapi.yml
- filename: kiwify-vendas-api-openapi.yml
  format: yaml
  label: Kiwify Vendas API
  slug: kiwify-vendas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-vendas-api-openapi.yml
- filename: kiwify-webhooks-api-openapi.yml
  format: yaml
  label: Kiwify Webhooks API
  slug: kiwify-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-webhooks-api-openapi.yml
consequence_counts:
  physical: 5
  read: 40
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Kiwify Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payouts/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /sales/{id}/refund
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/boleto-payments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/refunds
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/transfers
operation_count: 54
overview: 'Kiwify exposes 54 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 40 read, 9 write, and 5 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Kiwify
provider_slug: kiwify
slug: kiwify-agentic-access
source_filename: kiwify-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: generated\nsource: openapi/kiwify-digital-account-openapi.yml, openapi/kiwify-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 54\n  by_action_class:\n    connected: 40\n    acting: 14\n  by_consequence:\n    read: 40\n    physical: 5\n    write: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/account\n  method: get\n  operationId: get_account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account-limits\n  method: get\n  operationId: get_account_limits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/balance\n  method: get\n  operationId: get_account_balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/boleto-payments\n  method: get\n  operationId: get_boleto_payments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/boleto-payments\n  method: post\n  operationId: create_boleto_payments\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/boleto-payments/{id}\n  method: get\n  operationId: get_boleto_payment_by_id\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dict-keys\n  method: get\n  operationId: list_dict_keys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dynamic-qrcode\n  method: get\n  operationId: list_dynamic_qrcodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dynamic-qrcode\n  method: post\n  operationId: create_dynamic_brcode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/dynamic-qrcode/{id}\n  method: get\n  operationId: get_dynamic_qrcode_details\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dynamic-qrcode/{id}\n  method: delete\n  operationId: cancel_dynamic_qrcode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/incoming-infractions\n  method: get\n  operationId: list_incoming_infractions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/incoming-infractions/{id}\n  method: get\n  operationId: get_incoming_infraction_by_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/outgoing-disputes\n  method: get\n  operationId: list_outgoing_disputes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/outgoing-disputes/{id}\n  method: get\n  operationId: get_outgoing_dispute_by_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/refunds\n  method: get\n  operationId: get_refunds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/refunds\n  method: post\n  operationId: create_refund\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n \
  \     triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/refunds/{id}\n  method: get\n  operationId: get_refund_by_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/scheduled-payments\n  method: get\n  operationId: list_scheduled_payments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/scheduled-payments/{id}\n  method: get\n  operationId: get_scheduled_payment_details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transactions\n  method: get\n  operationId: get_transactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/transactions/{transaction_id}\n  method: get\n  operationId: get_transaction_details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transfers\n  method: get\n  operationId: get_transfers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transfers\n  method: post\n  operationId: create_transfers\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transfers/{id}\n  method: get\n  operationId: get_transfer_by_id\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: get\n  operationId: list_webhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: post\n  operationId: create_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks-keys\n  method: get\n  operationId: list_webhook_public_keys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/{id}\n  method: get\n  operationId: get_webhook\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/{id}\n  method: delete\n  operationId: delete_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/token\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account-details\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - stats\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products\n  method: get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - products\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - products\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sales\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sales\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sales/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sales\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sales/{id}/refund\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - sales_refund\n    audience: null\n    token:\n      max-ttl: 300\n\
  \      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stats\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - stats\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /balance\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - financial\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /balance/{legal_entity_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - financial\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payouts/\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - financial\n    audience: null\n\
  \    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payouts\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - financial\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payouts/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - financial\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /affiliates\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - affiliates\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /affiliates/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n \
  \   - affiliates\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /affiliates/{id}\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - affiliates\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - webhooks\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - webhooks\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}\n  method: get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - webhooks\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{id}\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - webhooks\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - webhooks\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /events/{product_id}/participants\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    scope:\n    - events\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scheduled-installments\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - scheduled_installments\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scheduled-installments/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - scheduled_installments\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/kiwify/agentic-access/kiwify-agentic-access.yml
summary_line: 54 operations · 14 acting
tags:
- Company
- Creator Economy
- Online Courses
- Digital Products
- Payments
- Checkout
- E-Commerce
- Brazil
- MCP
- Webhooks
---
