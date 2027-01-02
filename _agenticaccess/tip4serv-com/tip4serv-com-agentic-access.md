---
acting_count: 42
action_class_counts:
  acting: 42
  connected: 32
api_specs:
- filename: tip4serv-com-checkout-api-openapi.yml
  format: yaml
  label: Tip4Serv Checkout API
  slug: tip4serv-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tip4serv-com/openapi/tip4serv-com-checkout-api-openapi.yml
- filename: tip4serv-com-customers-api-openapi.yml
  format: yaml
  label: Tip4Serv Customers API
  slug: tip4serv-com-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tip4serv-com/openapi/tip4serv-com-customers-api-openapi.yml
- filename: tip4serv-com-discounts-api-openapi.yml
  format: yaml
  label: Tip4Serv Discounts API
  slug: tip4serv-com-discounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tip4serv-com/openapi/tip4serv-com-discounts-api-openapi.yml
- filename: tip4serv-com-discounts-user-api-openapi.yml
  format: yaml
  label: Tip4Serv Discounts (User) API
  slug: tip4serv-com-discounts-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tip4serv-com/openapi/tip4serv-com-discounts-user-api-openapi.yml
- filename: tip4serv-com-partner-connect-api-openapi.yml
  format: yaml
  label: Tip4Serv Partner Connect API
  slug: tip4serv-com-partner-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tip4serv-com/openapi/tip4serv-com-partner-connect-api-openapi.yml
- filename: tip4serv-com-payments-api-openapi.yml
  format: yaml
  label: Tip4Serv Payments API
  slug: tip4serv-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tip4serv-com/openapi/tip4serv-com-payments-api-openapi.yml
- filename: tip4serv-com-payments-user-api-openapi.yml
  format: yaml
  label: Tip4Serv Payments (User) API
  slug: tip4serv-com-payments-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tip4serv-com/openapi/tip4serv-com-payments-user-api-openapi.yml
- filename: tip4serv-com-products-api-openapi.yml
  format: yaml
  label: Tip4Serv Products API
  slug: tip4serv-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tip4serv-com/openapi/tip4serv-com-products-api-openapi.yml
- filename: tip4serv-com-servers-api-openapi.yml
  format: yaml
  label: Tip4Serv Servers API
  slug: tip4serv-com-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tip4serv-com/openapi/tip4serv-com-servers-api-openapi.yml
- filename: tip4serv-com-store-api-openapi.yml
  format: yaml
  label: Tip4Serv Store API
  slug: tip4serv-com-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tip4serv-com/openapi/tip4serv-com-store-api-openapi.yml
- filename: tip4serv-com-subscriptions-api-openapi.yml
  format: yaml
  label: Tip4Serv Subscriptions API
  slug: tip4serv-com-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tip4serv-com/openapi/tip4serv-com-subscriptions-api-openapi.yml
- filename: tip4serv-com-subscriptions-user-api-openapi.yml
  format: yaml
  label: Tip4Serv Subscriptions (User) API
  slug: tip4serv-com-subscriptions-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tip4serv-com/openapi/tip4serv-com-subscriptions-user-api-openapi.yml
- filename: tip4serv-com-user-api-openapi.yml
  format: yaml
  label: Tip4Serv User API
  slug: tip4serv-com-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tip4serv-com/openapi/tip4serv-com-user-api-openapi.yml
consequence_counts:
  physical: 3
  read: 32
  write: 39
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Tip4Serv Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /store/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /store/payment/{payment_id}/customer
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /store/payment/{payment_id}/resend
operation_count: 74
overview: 'Tip4Serv exposes 74 API operations that an AI agent could call, of which 42 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 32 read, 39 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tip4Serv
provider_slug: tip4serv-com
slug: tip4serv-com-agentic-access
source_filename: tip4serv-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/tip4serv-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 74\n  by_action_class:\n    connected: 32\n    acting: 42\n  by_consequence:\n    read: 32\n    write: 39\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /store/cart_fields\n  method: get\n  operationId: getCartFields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /store/cart_field\n  method: post\n  operationId: createCartField\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /store/cart_field/{identifier}\n  method: patch\n  operationId: updateCartField\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /store/cart_field/{identifier}\n  method: delete\n  operationId: deleteCartField\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /store/whoami\n  method: get\n  operationId: whoami\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /store/settings\n  method: patch\n  operationId: updateStoreSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /store/theme\n  method: get\n  operationId: getTheme\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /store/additional_css\n  method: get\n  operationId: getAdditionalCss\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /store/additional_css\n  method: patch\n  operationId: updateAdditionalCss\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /store/additional_css/{theme_id}\n  method: get\n  operationId: getThemeAdditionalCss\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /store/additional_css/{theme_id}\n  method: patch\n  operationId: updateThemeAdditionalCss\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /store/payments\n  method: get\n  operationId: getPayments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /store/disputes\n  method: get\n  operationId: getDisputes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /store/payment/{id}\n  method: get\n  operationId: getPayment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /store/payment/{payment_id}/customer\n  method: patch\n  operationId: updatePaymentCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /store/payment/{payment_id}/resend\n  method: post\n  operationId: resendPaymentCommands\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /store/subscription/{subscription_id}\n  method: get\n  operationId: getSubscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /store/subscriptions\n  method: get\n  operationId: getSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /store/discount/discounts\n  method: get\n  operationId: getDiscounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /store/discount/giftcard/{code}\n  method: get\n  operationId: getGiftCardByCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /store/discount/giftcard/useless\n  method: delete\n  operationId: deleteUselessGiftCard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /store/discount/giftcard/{id}\n  method: get\n  operationId: getGiftCardById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /store/discount/giftcard/{id}\n  method: patch\n  operationId: updateGiftCard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /store/discount/giftcard/{id}\n  method: delete\n  operationId: deleteGiftCardById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /store/discount/coupon/{code}\n  method: get\n  operationId: getCouponByCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /store/discount/coupon/{code}\n  method: delete\n  operationId: deleteCouponByCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /store/discount/coupon/{id}\n  method: get\n  operationId: updateCoupon\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /store/discount/coupon/{id}\n  method: patch\n  operationId: updateCoupon\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /store/discount/coupon/{id}\n  method: delete\n  operationId: deleteCouponById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /store/discount/coupon\n  method: post\n  operationId: createCoupon\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /store/discount/coupons\n  method: get\n  operationId: getCoupons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /store/discount/giftcard\n  method: post\n  operationId: createGiftcard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /store/discount/giftcards\n  method: get\n  operationId: getGiftcards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /store/customers\n  method: get\n  operationId: getCustomers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /store/products\n  method: get\n  operationId: getProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /store/servers\n  method: get\n  operationId: getServers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /store/servers/rcon_connect\n  method: post\n  operationId: createRconServer\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /store/servers/ftp_connect\n  method: post\n  operationId: createFtpServer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /store/discord_server\n  method: post\n  operationId: createDiscordServer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /store/subscription/{subscription_id}/customer\n\
  \  method: patch\n  operationId: updateSubscriptionCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /store/subscription/{subscription_id}/resend\n  method: post\n  operationId: resendSubscriptionCommands\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /store/subscription/{id}/unsubscribe\n  method: patch\n  operationId: unsubscribe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /store/server/{id}/commands\n  method: post\n  operationId: updateServerCommands\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /store/server/{id}/commands\n  method: get\n  operationId: getServerCommands\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /store/server/{server_id}/rcon_connect\n  method: patch\n  operationId: updateRconServer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /store/server/{server_id}/ftp_connect\n  method: patch\n  operationId: updateFtpServer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /store/server/{id}/discord_channels\n  method: get\n  operationId: getDiscordChannels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /store/server/{id}/discord_roles\n  method: get\n  operationId: getDiscordRoles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /store/server/{id}\n  method: get\n  operationId: getServerById\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /store/categories\n  method: get\n  operationId: getCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /store/category\n  method: post\n  operationId: createCategory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /store/checkout/identifiers\n  method: get\n  operationId: checkoutAuth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /store/checkout\n  method: post\n  operationId: checkout\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /store/category/{id}\n  method: patch\n  operationId: updateCategory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /store/category/{id}\n  method: delete\n  operationId: deleteCategory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /store/category/{category_id}/thumbnail\n  method: post\n  operationId: uploadCategoryThumbnail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /store/category/{category_id}/thumbnail\n  method: delete\n  operationId: deleteCategoryThumbnail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /store/product/{slug}\n  method: get\n  operationId: getProductBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /store/product\n  method: post\n  operationId: createProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /store/product/{id}/thumbnail\n  method: post\n  operationId: uploadProductThumbnail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /store/product/{id}/gallery\n  method: post\n  operationId: uploadProductGallery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /store/product/{id}/file/{file_id}\n  method: delete\n  operationId: deleteProductFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /store/product/{id}/file\n  method: post\n  operationId: uploadProductFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /store/product/{id}/gallery/{image_id}\n  method: delete\n  operationId: deleteProductGallery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /store/product/{id}\n  method: delete\n  operationId: deleteProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /store/product/{id}\n  method: patch\n  operationId: updateProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /store/product/{id}\n  method: get\n  operationId: getProductById\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/whoami\n  method: get\n  operationId: userWhoami\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/subscriptions\n  method: get\n  operationId: getUserSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/discount/giftcards\n  method: get\n  operationId: getUserGiftcards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user/subscriptions/unsubscribe\n  method: patch\n  operationId: unsubscribeUserSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user/payments\n  method: get\n  operationId: getUserPayments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner-connect/authorization-links\n  method: post\n  operationId: createPartnerAuthorizationLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner-connect/oauth/token\n  method: post\n  operationId: exchangePartnerAuthorizationCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/tip4serv-com/agentic-access/tip4serv-com-agentic-access.yml
summary_line: 74 operations · 42 acting
tags:
- Gaming
- Monetization
- E-Commerce
- Platform
---
