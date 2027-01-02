---
acting_count: 48
action_class_counts:
  acting: 48
  connected: 36
api_specs:
- filename: coronium-io-account-api-openapi.yml
  format: yaml
  label: Coronium Account API
  slug: coronium-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coronium-io/openapi/coronium-io-account-api-openapi.yml
- filename: coronium-io-authentication-api-openapi.yml
  format: yaml
  label: Coronium Authentication API
  slug: coronium-io-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coronium-io/openapi/coronium-io-authentication-api-openapi.yml
- filename: coronium-io-coupons-api-openapi.yml
  format: yaml
  label: Coronium Coupons API
  slug: coronium-io-coupons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coronium-io/openapi/coronium-io-coupons-api-openapi.yml
- filename: coronium-io-modem-actions-api-openapi.yml
  format: yaml
  label: Coronium Modem Actions API
  slug: coronium-io-modem-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coronium-io/openapi/coronium-io-modem-actions-api-openapi.yml
- filename: coronium-io-payments-api-openapi.yml
  format: yaml
  label: Coronium Payments API
  slug: coronium-io-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coronium-io/openapi/coronium-io-payments-api-openapi.yml
- filename: coronium-io-pool-gateway-api-openapi.yml
  format: yaml
  label: Coronium Pool Gateway API
  slug: coronium-io-pool-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coronium-io/openapi/coronium-io-pool-gateway-api-openapi.yml
- filename: coronium-io-support-tickets-api-openapi.yml
  format: yaml
  label: Coronium Support Tickets API
  slug: coronium-io-support-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coronium-io/openapi/coronium-io-support-tickets-api-openapi.yml
- filename: coronium-io-tariffs-api-openapi.yml
  format: yaml
  label: Coronium Tariffs API
  slug: coronium-io-tariffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coronium-io/openapi/coronium-io-tariffs-api-openapi.yml
- filename: coronium-io-wallet-auth-api-openapi.yml
  format: yaml
  label: Coronium Wallet Auth API
  slug: coronium-io-wallet-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coronium-io/openapi/coronium-io-wallet-auth-api-openapi.yml
- filename: coronium-io-webhooks-api-openapi.yml
  format: yaml
  label: Coronium Webhooks API
  slug: coronium-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coronium-io/openapi/coronium-io-webhooks-api-openapi.yml
- filename: coronium-io-x402-api-openapi.yml
  format: yaml
  label: Coronium X402 API
  slug: coronium-io-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coronium-io/openapi/coronium-io-x402-api-openapi.yml
consequence_counts:
  physical: 13
  read: 36
  safety-critical: 1
  write: 34
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Coronium Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /modems/{modem_id}/openvpn/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /modems/{modem_id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment/buy-modems-with-crypto-balance
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment/buy-pool-with-account-credit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment/buy-with-account-credit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment/buy-with-card/{card_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment/buy-with-shared-payment-token
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment/mpp
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment/renew-modems-with-crypto-balance
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment/renew-with-account-credit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment/renew-with-card/{card_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /x402/buy
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /x402/renew
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /x402/topup
operation_count: 84
overview: 'Coronium exposes 84 API operations that an AI agent could call, of which 48 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 36 read, 34 write, 13 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Coronium
provider_slug: coronium-io
slug: coronium-io-agentic-access
source_filename: coronium-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/coronium-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 84\n  by_action_class:\n    acting: 48\n    connected: 36\n  by_consequence:\n    write: 34\n    read: 36\n    physical: 13\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /signup\n  method: post\n  operationId: sign_up\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /get-token\n  method: post\n  operationId: get_token\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /check-token\n  method: post\n  operationId: check_token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /countries\n  method: get\n  operationId: list_countries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tariffs\n  method: get\n  operationId: list_tariffs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /tariffs/available\n  method: get\n  operationId: list_available_tariffs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /free-modems\n  method: get\n  operationId: get_free_modems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/ip-pool\n  method: get\n  operationId: get_ip_pool_stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account\n  method: get\n  operationId: get_account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/card-list\n  method: get\n  operationId: list_saved_cards\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/proxies\n  method: get\n  operationId: list_my_proxies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/proxies/health\n  method: get\n  operationId: get_proxies_health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/webhook\n  method: get\n  operationId: get_webhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/webhook\n  method: put\n  operationId: set_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/webhook\n  method: delete\n  operationId: delete_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/webhook/test\n  method: post\n  operationId: test_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/crypto-balance\n  method: get\n  operationId: get_crypto_balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /account/balance/convert\n  method: post\n  operationId: convert_crypto_balance_to_credit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment/buy-with-card/{card_id}\n  method: post\n  operationId: buy_with_saved_card\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment/renew-with-card/{card_id}\n  method: post\n  operationId: renew_with_saved_card\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment/buy-modems-with-crypto-balance\n  method: post\n  operationId: buy_with_crypto_balance\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment/renew-modems-with-crypto-balance\n  method: post\n  operationId: renew_with_crypto_balance\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment/buy-with-shared-payment-token\n  method: post\n  operationId: buy_with_shared_payment_token\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment/mpp\n  method: post\n  operationId: buy_with_mpp_stripe\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment/buy-with-account-credit\n\
  \  method: post\n  operationId: buy_with_account_credit\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment/renew-with-account-credit\n  method: post\n  operationId: renew_with_account_credit\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /modems/{modem_id}/restart\n  method: post\n  operationId: rotate_modem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n \
  \   audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /modems/{modem_id}/rotation-status\n  method: get\n  operationId: get_rotation_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modems/{modem_id}/set-os\n  method: put\n  operationId: set_modem_os\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /modems/{modem_id}/set-rotation-interval\n  method: put\n  operationId: set_rotation_interval\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n  \
  \  token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /modems/{modem_id}/set-metadata\n  method: put\n  operationId: set_modem_metadata\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /modems/{modem_id}/apply-settings\n  method: post\n  operationId: apply_modem_settings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /modems/{modem_id}/change-password\n  method: put\n  operationId: change_proxy_password\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /modems/{modem_id}/test\n  method: post\n  operationId: test_modem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /modems/{modem_id}/replace\n  method: post\n  operationId: replace_modem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /modems/{modem_id}/cancel\n\
  \  method: post\n  operationId: cancel_modem\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /modems/{modem_id}/openvpn\n  method: get\n  operationId: download_openvpn_profile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modems/rotate-modem-by-token/{token}\n  method: get\n  operationId: rotate_modem_by_token\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modems/get-rotating-modem-status-by-token/{token}\n  method: get\n  operationId: get_rotation_status_by_token\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/{payment_id}/status\n  method: get\n  operationId: get_payment_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /coupons/check\n  method: post\n  operationId: check_coupon\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tickets\n  method: get\n  operationId: list_tickets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tickets\n  method: post\n  operationId: create_ticket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tickets/{ticket_id}\n  method: get\n  operationId: get_ticket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tickets/{ticket_id}/reply\n  method: post\n  operationId: reply_to_ticket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tickets/{ticket_id}/archive\n  method: put\n  operationId: archive_ticket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n   \
  \   - abnormal\n      - high-value\n    audit: required\n- path: /account/low-balance-threshold\n  method: get\n  operationId: get_low_balance_threshold\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/low-balance-threshold\n  method: put\n  operationId: set_low_balance_threshold\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wallet-challenge\n  method: post\n  operationId: create_wallet_challenge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wallet-signup\n  method: post\n  operationId: wallet_sign_up\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wallet-key/rotate-challenge\n  method: post\n  operationId: create_wallet_key_rotate_challenge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wallet-key/rotate\n  method: post\n  operationId: rotate_wallet_key\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/payments\n  method: get\n  operationId: list_my_payments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/subscriptions\n  method: get\n  operationId: list_my_subscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modems/{modem_id}/p0f-options\n  method: get\n  operationId: get_p0f_options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pool/stock\n  method: get\n  operationId: get_pool_stock\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/pool-keys\n  method: get\n  operationId: list_pool_keys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/pool-keys/{id}/proxy-url\n\
  \  method: post\n  operationId: build_pool_proxy_url\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/pool-keys/{id}/topup\n  method: post\n  operationId: top_up_pool_key\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/pool-keys/{id}/cancel\n  method: post\n  operationId: cancel_pool_key\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /payment/buy-pool-with-account-credit\n  method: post\n  operationId: buy_pool_with_account_credit\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/pool/sessions\n  method: get\n  operationId: list_pool_sessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/pool/sessions\n  method: delete\n  operationId: close_all_pool_sessions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/pool/sessions/{sessionKey}\n  method: delete\n  operationId: close_pool_session\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment/renewal-quote\n  method: post\n  operationId: get_renewal_quote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/webhook/secret/rotate\n  method: post\n  operationId: rotate_webhook_secret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /account/history\n  method: get\n  operationId: get_account_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modems/{modem_id}/set-white-list\n  method: put\n  operationId: set_ip_whitelist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /modems/{modem_id}/usage\n  method: get\n  operationId: get_modem_usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modems/{modem_id}/speed-test\n  method: post\n  operationId: start_speed_test\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /modems/{modem_id}/speed-test\n  method: get\n  operationId: get_speed_test\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modems/{modem_id}/openvpn/revoke\n  method: post\n  operationId: revoke_openvpn_profile\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /account/pool/saved\n  method: get\n  operationId: list_saved_pool_configs\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/pool/saved\n  method: post\n  operationId: save_pool_config\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/pool/saved/{id}\n  method: delete\n  operationId: delete_saved_pool_config\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/pool/saved/{id}/url\n  method: post\n  operationId: build_saved_pool_config_url\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pool/stock/carriers/{country}\n  method: get\n  operationId: get_pool_stock_by_carrier\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modems/{modem_id}/auto-renewal\n  method: get\n  operationId: get_modem_auto_renewal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modems/{modem_id}/auto-renewal\n  method: put\n  operationId: set_modem_auto_renewal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /x402\n  method: get\n  operationId: x402_discovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/topup\n  method: post\n  operationId: x402_topup\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/buy\n  method: post\n  operationId: x402_buy\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n   \
  \   - abnormal\n      - high-value\n    audit: required\n- path: /x402/renew\n  method: post\n  operationId: x402_renew\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/sign-in\n  method: post\n  operationId: x402_sign_in\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/coronium-io/agentic-access/coronium-io-agentic-access.yml
summary_line: 84 operations · 48 acting · 1 human-in-the-loop
tags:
- Company
- Mobile Proxies
- Proxies
- 4G
- 5G
- Web Scraping
- AI Agents
- MCP
- Payments
- x402
---
