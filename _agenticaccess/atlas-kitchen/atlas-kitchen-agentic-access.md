---
acting_count: 23
action_class_counts:
  acting: 23
  connected: 31
api_specs:
- filename: atlas-kitchen-addresses-api-openapi.yml
  format: yaml
  label: Atlas Addresses API
  slug: atlas-kitchen-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-addresses-api-openapi.yml
- filename: atlas-kitchen-brands-api-openapi.yml
  format: yaml
  label: Atlas Brands API
  slug: atlas-kitchen-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-brands-api-openapi.yml
- filename: atlas-kitchen-cart-api-openapi.yml
  format: yaml
  label: Atlas Cart API
  slug: atlas-kitchen-cart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-cart-api-openapi.yml
- filename: atlas-kitchen-carts-api-openapi.yml
  format: yaml
  label: Atlas Carts API
  slug: atlas-kitchen-carts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-carts-api-openapi.yml
- filename: atlas-kitchen-cash-vouchers-api-openapi.yml
  format: yaml
  label: Atlas Cash Vouchers API
  slug: atlas-kitchen-cash-vouchers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-cash-vouchers-api-openapi.yml
- filename: atlas-kitchen-channel-api-openapi.yml
  format: yaml
  label: Atlas Channel API
  slug: atlas-kitchen-channel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-channel-api-openapi.yml
- filename: atlas-kitchen-loyalty-api-openapi.yml
  format: yaml
  label: Atlas Loyalty API
  slug: atlas-kitchen-loyalty-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-loyalty-api-openapi.yml
- filename: atlas-kitchen-menu-api-openapi.yml
  format: yaml
  label: Atlas Menu API
  slug: atlas-kitchen-menu-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-menu-api-openapi.yml
- filename: atlas-kitchen-menus-api-openapi.yml
  format: yaml
  label: Atlas Menus API
  slug: atlas-kitchen-menus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-menus-api-openapi.yml
- filename: atlas-kitchen-order-api-openapi.yml
  format: yaml
  label: Atlas Order API
  slug: atlas-kitchen-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-order-api-openapi.yml
- filename: atlas-kitchen-outlets-api-openapi.yml
  format: yaml
  label: Atlas Outlets API
  slug: atlas-kitchen-outlets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-outlets-api-openapi.yml
- filename: atlas-kitchen-payment-api-openapi.yml
  format: yaml
  label: Atlas Payment API
  slug: atlas-kitchen-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-payment-api-openapi.yml
- filename: atlas-kitchen-profile-api-openapi.yml
  format: yaml
  label: Atlas Profile API
  slug: atlas-kitchen-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-profile-api-openapi.yml
- filename: atlas-kitchen-sign-in-api-openapi.yml
  format: yaml
  label: Atlas Sign in API
  slug: atlas-kitchen-sign-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-sign-in-api-openapi.yml
- filename: atlas-kitchen-stocks-api-openapi.yml
  format: yaml
  label: Atlas Stocks API
  slug: atlas-kitchen-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-stocks-api-openapi.yml
- filename: atlas-kitchen-tables-api-openapi.yml
  format: yaml
  label: Atlas Tables API
  slug: atlas-kitchen-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-tables-api-openapi.yml
- filename: atlas-kitchen-timeslots-api-openapi.yml
  format: yaml
  label: Atlas Timeslots API
  slug: atlas-kitchen-timeslots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-timeslots-api-openapi.yml
- filename: atlas-kitchen-users-api-openapi.yml
  format: yaml
  label: Atlas Users API
  slug: atlas-kitchen-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-users-api-openapi.yml
- filename: atlas-kitchen-orders-api-openapi.yml
  format: yaml
  label: Atlas Orders API
  slug: atlas-kitchen-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlas-kitchen/openapi/atlas-kitchen-orders-api-openapi.yml
consequence_counts:
  physical: 4
  read: 31
  write: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Atlas Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /cart/order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /orders/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /outlets/{outlet_id}/channels/{channel_id}/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment_intents
operation_count: 54
overview: 'Atlas exposes 54 API operations that an AI agent could call, of which 23 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 31 read, 19 write, and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Atlas
provider_slug: atlas-kitchen
slug: atlas-kitchen-agentic-access
source_filename: atlas-kitchen-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: generated\nsource: openapi/atlas-kitchen-accounts-openapi.yml, openapi/atlas-kitchen-admin-openapi.yml,\n  openapi/atlas-kitchen-storefront-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 54\n  by_action_class:\n    acting: 23\n    connected: 31\n  by_consequence:\n    write: 19\n    read: 31\n    physical: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /request_otp\n  method: post\n  operationId: requestLoginCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /signup\n  method: post\n  operationId: signUp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /login\n  method: post\n  operationId: logIn\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /profile\n  method: get\n  operationId: getProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profile\n  method: patch\n  operationId: updateProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /addresses\n  method: get\n  operationId: listAddresses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /addresses\n  method: post\n  operationId: addAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /addresses/{id}\n  method: patch\n  operationId: updateAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /addresses/{id}\n  method: delete\n  operationId: deleteAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders\n  method: get\n  operationId: listOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /point_balance\n  method: get\n  operationId: getPointBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /point_history\n  method: get\n  operationId: getPointHistory\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /promotions\n  method: get\n  operationId: listWalletPromotions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands\n  method: get\n  operationId: adminListBrands\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brands/{id}\n  method: get\n  operationId: getBrand\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outlets\n  method: get\n  operationId: adminListOutlets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outlets/{id}\n  method: get\n  operationId: getOutlet\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /menus\n  method: get\n  operationId: adminListMenus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /menus\n  method: post\n  operationId: upsertMenu\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /menus/{id}\n  method: get\n  operationId: getMenu\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outlets/{outlet_id}/channels/{channel_id}/timeslots\n  method: get\n  operationId: adminGetTimeslots\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outlets/{outlet_id}/orders\n  method: get\n  operationId: listOutletOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outlets/{outlet_id}/channels/{channel_id}/orders\n  method: post\n  operationId: adminCreateOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/{id}\n  method: get\n  operationId: getOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /orders/{id}\n  method: patch\n  operationId: updateOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/identifier/{identifier}\n  method: get\n  operationId: getOrderByIdentifier\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/sync\n  method: post\n  operationId: syncUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /outlets/{outlet_id}/serving_dates/{serving_date}/stocks\n\
  \  method: get\n  operationId: adminGetStocks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outlets/{outlet_id}/tables\n  method: get\n  operationId: listTables\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /carts\n  method: post\n  operationId: createPosCart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cash_vouchers\n  method: get\n  operationId: listCashVouchers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cash_vouchers\n\
  \  method: post\n  operationId: createCashVoucher\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cash_vouchers/{id}\n  method: get\n  operationId: getCashVoucher\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channel\n  method: get\n  operationId: getChannel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /announcements\n  method: get\n  operationId: listAnnouncements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /banners\n  method:\
  \ get\n  operationId: listBanners\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /popups\n  method: get\n  operationId: listPopups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outlets/{outlet_id}/serving_dates/{serving_date}/menus\n  method: get\n  operationId: listMenus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outlets/{outlet_id}/serving_dates/{serving_date}/stocks\n  method: get\n  operationId: getStocks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outlets/{outlet_id}/serving_dates/{serving_date}/timeslots\n  method: get\n  operationId: getTimeslots\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outlets/{outlet_id}/serving_dates/{serving_date}/availabilities\n  method: get\n  operationId: getAvailabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cart\n  method: post\n  operationId: createCart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cart\n  method: patch\n  operationId: updateCart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cart/payment_breakdown\n  method: get\n  operationId: getPaymentBreakdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cart/validation\n  method: post\n  operationId: validateCart\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cart/items\n  method: post\n  operationId: addCartItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cart/items/{id}\n  method: patch\n  operationId: updateCartItem\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cart/items/{id}\n  method: delete\n  operationId: removeCartItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cart/promo\n  method: put\n  operationId: applyPromo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cart/promo\n  method: delete\n  operationId: clearPromo\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cart/points\n  method: put\n  operationId: togglePoints\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cart/delivery_outlets\n  method: get\n  operationId: listDeliveryOutlets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cart/order\n  method: post\n  operationId: createOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment_intents\n  method: post\n  operationId: createPaymentIntent\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/atlas-kitchen/agentic-access/atlas-kitchen-agentic-access.yml
summary_line: 54 operations · 23 acting
tags:
- Company
- Restaurant
- Point-of-Sale
- Online Ordering
- Food and Beverage
- Loyalty
- Webhook
- Singapore
---
