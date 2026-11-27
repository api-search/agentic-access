---
acting_count: 31
action_class_counts:
  acting: 31
  connected: 25
api_specs:
- filename: esimker-com-account-api-openapi.yml
  format: yaml
  label: esimker Account API
  slug: esimker-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimker-com/openapi/esimker-com-account-api-openapi.yml
- filename: esimker-com-blog-api-openapi.yml
  format: yaml
  label: esimker Blog API
  slug: esimker-com-blog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimker-com/openapi/esimker-com-blog-api-openapi.yml
- filename: esimker-com-catalog-api-openapi.yml
  format: yaml
  label: esimker Catalog API
  slug: esimker-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimker-com/openapi/esimker-com-catalog-api-openapi.yml
- filename: esimker-com-orders-api-openapi.yml
  format: yaml
  label: esimker Orders API
  slug: esimker-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimker-com/openapi/esimker-com-orders-api-openapi.yml
- filename: esimker-com-pages-api-openapi.yml
  format: yaml
  label: esimker Pages API
  slug: esimker-com-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimker-com/openapi/esimker-com-pages-api-openapi.yml
- filename: esimker-com-rates-api-openapi.yml
  format: yaml
  label: esimker Rates API
  slug: esimker-com-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimker-com/openapi/esimker-com-rates-api-openapi.yml
- filename: esimker-com-reseller-api-openapi.yml
  format: yaml
  label: esimker Reseller API
  slug: esimker-com-reseller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimker-com/openapi/esimker-com-reseller-api-openapi.yml
- filename: esimker-com-seo-api-openapi.yml
  format: yaml
  label: esimker Seo API
  slug: esimker-com-seo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimker-com/openapi/esimker-com-seo-api-openapi.yml
- filename: esimker-com-support-api-openapi.yml
  format: yaml
  label: esimker Support API
  slug: esimker-com-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimker-com/openapi/esimker-com-support-api-openapi.yml
- filename: esimker-com-telegram-api-openapi.yml
  format: yaml
  label: esimker Telegram API
  slug: esimker-com-telegram-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimker-com/openapi/esimker-com-telegram-api-openapi.yml
- filename: esimker-com-topups-api-openapi.yml
  format: yaml
  label: esimker Topups API
  slug: esimker-com-topups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimker-com/openapi/esimker-com-topups-api-openapi.yml
- filename: esimker-com-wallet-api-openapi.yml
  format: yaml
  label: esimker Wallet API
  slug: esimker-com-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esimker-com/openapi/esimker-com-wallet-api-openapi.yml
consequence_counts:
  physical: 6
  read: 25
  safety-critical: 3
  write: 22
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: esimker Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/account/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/account/reset/confirm
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/account/sessions/{session_id}/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/orders/{token}/claim
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/orders/{token}/email
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/orders/{token}/review
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/reseller/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/wallet/deposits
operation_count: 56
overview: 'esimker exposes 56 API operations that an AI agent could call, of which 31 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read, 22 write, 6 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: esimker
provider_slug: esimker-com
slug: esimker-com-agentic-access
source_filename: esimker-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-07'\nmethod: generated\nsource: openapi/esimker-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 56\n  by_action_class:\n    connected: 25\n    acting: 31\n  by_consequence:\n    read: 25\n    write: 22\n    safety-critical: 3\n    physical: 6\n  human_in_the_loop_required: 3\noperations:\n- path: /api/account/csrf\n  method: get\n  operationId: csrf_api_account_csrf_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account/me\n  method: get\n  operationId: me_api_account_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/account/sessions\n  method: get\n  operationId: sessions_api_account_sessions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account/wallets\n  method: get\n  operationId: wallets_api_account_wallets_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account/wallets\n  method: post\n  operationId: link_wallet_api_account_wallets_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/orders\n  method: get\n  operationId: orders_api_account_orders_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account/register\n  method: post\n  operationId: register_api_account_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/verify\n  method: post\n  operationId: verify_api_account_verify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/login\n  method: post\n  operationId: login_api_account_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/logout\n  method: post\n  operationId: logout_api_account_logout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/sessions/{session_id}/revoke\n  method: post\n  operationId: revoke_session_api_account_sessions__session_id__revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop:\
  \ required\n    audit: required\n- path: /api/account/reset\n  method: post\n  operationId: request_reset_api_account_reset_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/account/reset/confirm\n  method: post\n  operationId: confirm_reset_api_account_reset_confirm_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/account/password\n  method: post\n  operationId: change_password_api_account_password_post\n  x-agentic-access:\n  \
  \  action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/email\n  method: post\n  operationId: change_email_api_account_email_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/email/confirm\n  method: post\n  operationId: confirm_email_api_account_email_confirm_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n  \
  \  audit: required\n- path: /api/account/delete\n  method: post\n  operationId: delete_account_api_account_delete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/wallets/{wallet_id}/unlink\n  method: post\n  operationId: unlink_wallet_api_account_wallets__wallet_id__unlink_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/wallets/{wallet_id}/code\n  method: post\n  operationId: reveal_wallet_code_api_account_wallets__wallet_id__code_post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/passkeys\n  method: get\n  operationId: list_passkeys_api_account_passkeys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account/passkeys\n  method: post\n  operationId: add_api_account_passkeys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/passkeys/options\n  method: post\n  operationId: add_options_api_account_passkeys_options_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/passkeys/login/options\n  method: post\n  operationId: login_options_api_account_passkeys_login_options_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/passkeys/login\n  method: post\n  operationId: login_api_account_passkeys_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/account/passkeys/{passkey_id}/rename\n  method: post\n  operationId: rename_api_account_passkeys__passkey_id__rename_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/passkeys/{passkey_id}/remove\n  method: post\n  operationId: remove_api_account_passkeys__passkey_id__remove_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/blog\n  method: get\n  operationId: blog_feed_api_blog_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/blog/images/{name}\n  method: get\n  operationId: blog_image_api_blog_images__name__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/catalog\n  method: get\n  operationId: catalog_index_api_catalog_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/catalog/{slug}\n  method: get\n  operationId: catalog_destination_api_catalog__slug__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orders\n  method: post\n  operationId: create_order_api_orders_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/payment-methods\n  method: get\n  operationId: payment_methods_api_payment_methods_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orders/{token}\n  method: get\n  operationId: get_order_api_orders__token__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orders/{token}/claim\n  method: post\n  operationId: claim_gift_api_orders__token__claim_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orders/{token}/email\n  method: post\n  operationId: resend_email_api_orders__token__email_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orders/{token}/review\n  method: get\n  operationId: review_state_api_orders__token__review_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orders/{token}/review\n  method: post\n  operationId: create_review_api_orders__token__review_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/promo/{code}\n  method: get\n  operationId: check_promo_api_promo__code__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reseller/me\n  method: get\n  operationId: me_api_reseller_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reseller/packages\n  method: get\n  operationId: packages_api_reseller_packages_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reseller/orders\n\
  \  method: post\n  operationId: create_order_api_reseller_orders_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/reseller/orders/{token}\n  method: get\n  operationId: get_order_api_reseller_orders__token__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/seo\n  method: get\n  operationId: seo_overrides_api_seo_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pages\n  method: get\n  operationId: page_texts_api_pages_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/rates\n  method: get\n  operationId: exchange_rates_api_rates_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/support/tickets\n  method: post\n  operationId: create_ticket_api_support_tickets_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/telegram/orders\n  method: get\n  operationId: chat_orders_api_telegram_orders_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/telegram/wallet/reveal\n  method: post\n  operationId:\
  \ reveal_chat_wallet_api_telegram_wallet_reveal_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/telegram/wallet/forget\n  method: post\n  operationId: forget_chat_wallet_api_telegram_wallet_forget_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/topups/{iccid}\n  method: get\n  operationId: list_topups_api_topups__iccid__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/usage/{iccid}\n  method:\
  \ get\n  operationId: get_usage_api_usage__iccid__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/wallet\n  method: post\n  operationId: create_api_wallet_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/wallet\n  method: get\n  operationId: read_api_wallet_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/wallet/connect\n  method: post\n  operationId: connect_api_wallet_connect_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/wallet/deposits\n  method: post\n  operationId: deposit_api_wallet_deposits_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/wallet/deposits/{token}\n  method: get\n  operationId: deposit_status_api_wallet_deposits__token__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/esimker-com/agentic-access/esimker-com-agentic-access.yml
summary_line: 56 operations · 31 acting · 3 human-in-the-loop
tags:
- Travel
- Mobile
- eSIM
- Prepaid
- International
---
