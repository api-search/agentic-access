---
acting_count: 47
action_class_counts:
  acting: 47
  connected: 27
api_specs:
- filename: bold-commerce-customers-api-openapi.yml
  format: yaml
  label: Bold Commerce Customers API
  slug: bold-commerce-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bold-commerce/openapi/bold-commerce-customers-api-openapi.yml
- filename: bold-commerce-shops-api-openapi.yml
  format: yaml
  label: Bold Commerce Shops API
  slug: bold-commerce-shops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bold-commerce/openapi/bold-commerce-shops-api-openapi.yml
- filename: bold-commerce-subscriptions-api-openapi.yml
  format: yaml
  label: Bold Commerce Subscriptions API
  slug: bold-commerce-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bold-commerce/openapi/bold-commerce-subscriptions-api-openapi.yml
- filename: bold-commerce-convertible-adjustments-api-openapi.yml
  format: yaml
  label: Bold Commerce Convertible Adjustments API
  slug: bold-commerce-convertible-adjustments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bold-commerce/openapi/bold-commerce-convertible-adjustments-api-openapi.yml
- filename: bold-commerce-future-orders-api-openapi.yml
  format: yaml
  label: Bold Commerce Future Orders API
  slug: bold-commerce-future-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bold-commerce/openapi/bold-commerce-future-orders-api-openapi.yml
- filename: bold-commerce-payment-methods-api-openapi.yml
  format: yaml
  label: Bold Commerce Payment Methods API
  slug: bold-commerce-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bold-commerce/openapi/bold-commerce-payment-methods-api-openapi.yml
- filename: bold-commerce-subscription-adjustments-api-openapi.yml
  format: yaml
  label: Bold Commerce Subscription Adjustments API
  slug: bold-commerce-subscription-adjustments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bold-commerce/openapi/bold-commerce-subscription-adjustments-api-openapi.yml
- filename: bold-commerce-subscription-groups-api-openapi.yml
  format: yaml
  label: Bold Commerce Subscription Groups API
  slug: bold-commerce-subscription-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bold-commerce/openapi/bold-commerce-subscription-groups-api-openapi.yml
- filename: bold-commerce-subscription-line-items-api-openapi.yml
  format: yaml
  label: Bold Commerce Subscription Line Items API
  slug: bold-commerce-subscription-line-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bold-commerce/openapi/bold-commerce-subscription-line-items-api-openapi.yml
- filename: bold-commerce-subscription-orders-api-openapi.yml
  format: yaml
  label: Bold Commerce Subscription Orders API
  slug: bold-commerce-subscription-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bold-commerce/openapi/bold-commerce-subscription-orders-api-openapi.yml
- filename: bold-commerce-webhook-events-api-openapi.yml
  format: yaml
  label: Bold Commerce Webhook Events API
  slug: bold-commerce-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bold-commerce/openapi/bold-commerce-webhook-events-api-openapi.yml
- filename: bold-commerce-webhook-subscriptions-api-openapi.yml
  format: yaml
  label: Bold Commerce Webhook Subscriptions API
  slug: bold-commerce-webhook-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bold-commerce/openapi/bold-commerce-webhook-subscriptions-api-openapi.yml
- filename: bold-commerce-webhook-topics-api-openapi.yml
  format: yaml
  label: Bold Commerce Webhook Topics API
  slug: bold-commerce-webhook-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bold-commerce/openapi/bold-commerce-webhook-topics-api-openapi.yml
consequence_counts:
  physical: 7
  read: 27
  write: 40
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Bold Commerce Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/alternative_payments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/alternative_payments/{payment_public_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/next_order_datetime
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/payment_method_email
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/recover
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/shipping_address
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/skip
operation_count: 74
overview: 'Bold Commerce exposes 74 API operations that an AI agent could call, of which 47 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 27 read, 40 write, and 7 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Bold Commerce
provider_slug: bold-commerce
slug: bold-commerce-agentic-access
source_filename: bold-commerce-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/bold-commerce-convertible-adjustments-api-openapi.yml, openapi/bold-commerce-customers-api-openapi.yml,\n  openapi/bold-commerce-future-orders-api-openapi.yml, openapi/bold-commerce-payment-methods-api-openapi.yml,\n  openapi/bold-commerce-shops-api-openapi.yml, openapi/bold-commerce-subscription-adjustments-api-openapi.yml,\n  openapi/bold-commerce-subscription-groups-api-openapi.yml, openapi/bold-commerce-subscription-line-items-api-openapi.yml,\n  openapi/bold-commerce-subscription-orders-api-openapi.yml, openapi/bold-commerce-subscriptions-api-openapi.yml,\n  openapi/bold-commerce-webhook-events-api-openapi.yml, openapi/bold-commerce-webhook-subscriptions-api-openapi.yml,\n  openapi/bold-commerce-webhook-topics-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n\
  \  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 74\n  by_action_class:\n    acting: 47\n    connected: 27\n  by_consequence:\n    write: 40\n    read: 27\n    physical: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /subscriptions/v1/shops/{shop_identifier}/convertible_adjustment_groups\n  method: post\n  operationId: CreateConvertibleAdjustmentGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/convertible_adjustment_groups/{adjustment_id}/items\n  method: post\n  operationId: CreateConvertibleAdjustmentGroupItems\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/convertible_adjustment_groups/{adjustment_id}/items\n  method: delete\n  operationId: DeleteConvertibleAdjustmentGroupItems\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/convertible_adjustment_groups/{adjustment_id}\n  method: delete\n  operationId: DeleteConvertibleAdjustmentGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/convertible_adjustment_groups/{adjustment_id}\n  method: put\n  operationId: UpdateConvertibleAdjustmentGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/convertible_adjustment_groups/{adjustment_id}/items/{adjustment_item_id}\n  method: delete\n  operationId: DeleteConvertibleAdjustmentGroupItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/convertible_adjustment_groups/{adjustment_id}/items/{adjustment_item_id}\n\
  \  method: put\n  operationId: UpdateConvertibleAdjustmentGroupItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/customers\n  method: get\n  operationId: ListCustomers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/v1/shops/{shop_identifier}/customers/{customer_id}\n  method: get\n  operationId: GetCustomer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/v1/shops/{shop_identifier}/customers/{customer_id}\n  method: put\n  operationId: UpdateCustomer\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/customers/{customer_id}/addresses\n  method: get\n  operationId: ListCustomerAddresses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/v1/shops/{shop_identifier}/customers/{customer_id}/addresses\n  method: post\n  operationId: CreateCustomerAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/customers/{customer_id}/addresses/{address_id}\n\
  \  method: put\n  operationId: UpdateCustomerAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/customers/{customer_id}/addresses/{address_id}\n  method: delete\n  operationId: DeleteCustomerAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/customers/{customer_id}/subscriptions\n  method: get\n  operationId: ListCustomerSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/v1/shops/{shop_identifier}/future_orders\n  method: get\n  operationId: ListFutureOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/future_orders\n  method: get\n  operationId: ListFutureOrdersBySubscriptionID\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/payment_method\n  method: get\n  operationId: GetPaymentMethod\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/payment_method_email\n\
  \  method: post\n  operationId: TriggerUpdatePaymentMethodEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/payment_methods\n  method: get\n  operationId: ListPaymentMethods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/alternative_payments\n  method: get\n  operationId: ListAlternativePaymentMethods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/alternative_payments\n  method: post\n  operationId: CreateAlternativePaymentMethods\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/alternative_payments/{payment_public_id}\n  method: delete\n  operationId: DeleteAlternativePaymentMethod\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/shop\n  method: get\n  operationId: GetShopInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/adjustments\n  method: post\n  operationId: CreateSubscriptionAdjustments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/adjustments\n  method: get\n  operationId: ListSubscriptionAdjustments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/adjustments\n  method: delete\n  operationId: DeleteSubscriptionAdjustments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/adjustments/{adjustment_id}\n  method: get\n  operationId: GetSubscriptionAdjustmentByID\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/adjustments/{adjustment_id}\n  method: delete\n  operationId: DeleteSubscriptionAdjustmentByID\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/selection_options\n  method: get\n  operationId: ListSelectionOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/v1/shops/{shop_identifier}/subscription_groups\n  method: get\n  operationId: ListSubscriptionGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/v1/shops/{shop_identifier}/subscription_groups\n  method: post\n  operationId: CreateSubscriptionGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n \
  \     max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/subscription_groups/{group_id}\n  method: get\n  operationId: GetSubscriptionGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/v1/shops/{shop_identifier}/subscription_groups/{group_id}\n  method: put\n  operationId: UpdateSubscriptionGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/subscription_groups/{group_id}\n  method: delete\n  operationId: DeleteSubscriptionGroup\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/subscription_groups/{group_id}/selection_options/{selection_option_id}\n  method: delete\n  operationId: DeleteSelectionOptionByID\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/subscription_groups/{group_id}/selection_options\n  method: delete\n  operationId: DeleteSelectionOptionByFilter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/subscription_groups/{group_id}/selection_options\n  method: post\n  operationId: AddSelectionOptionsByPlatformIDs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/products_swap\n  method: put\n  operationId: SwapLineItems\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/line_items\n  method: patch\n  operationId: UpdateLineItems\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/line_items/{line_item_id}\n  method: delete\n  operationId: DeleteLineItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/line_items/{line_item_id}\n  method: get\n  operationId:\
  \ GetLineItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/line_items/{line_item_id}/products_swap\n  method: get\n  operationId: ListSwappableProductsByLineItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/line_items/{line_item_id}/attributes\n  method: post\n  operationId: CreateLineItemAttributes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/line_items/{line_item_id}/attributes\n\
  \  method: patch\n  operationId: UpdateLineItemAttributes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/line_items/{line_item_id}/prepaid_metadata\n  method: post\n  operationId: CreateLineItemPrepaidMetadata\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/line_items/{line_item_id}/prepaid_metadata\n  method: patch\n  operationId: UpdateLineItemPrepaidMetadata\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/orders\n  method: get\n  operationId: ListOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/orders/{order_id}\n  method: get\n  operationId: GetOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/next_order_datetime\n  method: put\n  operationId: UpdateNextOrderDatetime\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/recover\n  method: put\n  operationId: UnskipPreviouslySkippedOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/skip\n  method: put\n  operationId: SkipSubscriptionOrder\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/subscriptions\n  method: get\n  operationId: ListSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/v1/shops/{shop_identifier}/subscriptions\n  method: post\n  operationId: CreateSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/discount_code\n\
  \  method: put\n  operationId: UpdateDiscountCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/discount_code\n  method: delete\n  operationId: RemoveDiscountCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}\n  method: get\n  operationId: GetSubscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}\n  method: put\n  operationId: UpdateSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}\n  method: patch\n  operationId: PartialUpdateSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/intervals\n  method: get\n  operationId: ListSubscriptionIntervals\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/interval/{subscription_interval_id}\n  method: put\n  operationId: UpdateSubscriptionInterval\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/line_items\n  method: post\n  operationId: CreateLineItems\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/shipping_address\n  method: post\n  operationId: UpdateSubscriptionShippingAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/activate\n  method: post\n  operationId: ReactivateSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/cancel\n\
  \  method: post\n  operationId: CancelSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/subscriptions/{subscription_id}/pause\n  method: post\n  operationId: PauseSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/webhooks/events\n  method: get\n  operationId: ListWebhookEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /subscriptions/v1/shops/{shop_identifier}/webhooks/events/{webhook_event_id}\n  method: get\n  operationId: GetWebhookEvent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/v1/shops/{shop_identifier}/webhooks/subscriptions\n  method: get\n  operationId: ListWebhookSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/v1/shops/{shop_identifier}/webhooks/subscriptions\n  method: post\n  operationId: CreateWebhookSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/webhooks/subscriptions/{webhook_subscription_id}\n\
  \  method: get\n  operationId: GetWebhookSubscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/v1/shops/{shop_identifier}/webhooks/subscriptions/{webhook_subscription_id}\n  method: put\n  operationId: UpdateWebhookSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/webhooks/subscriptions/{webhook_subscription_id}\n  method: delete\n  operationId: DeleteWebhookSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n   \
  \   triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/v1/shops/{shop_identifier}/webhooks/topics\n  method: get\n  operationId: ListWebhookTopics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/bold-commerce/agentic-access/bold-commerce-agentic-access.yml
summary_line: 74 operations · 47 acting
tags:
- E-Commerce
- Subscription
- Checkout
- Pricing
- Headless Commerce
- Shopify
---
