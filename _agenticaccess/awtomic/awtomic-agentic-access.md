---
acting_count: 38
action_class_counts:
  acting: 38
  connected: 20
api_specs:
- filename: awtomic-bundles-api-openapi.yml
  format: yaml
  label: Awtomic Bundles API
  slug: awtomic-bundles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awtomic/openapi/awtomic-bundles-api-openapi.yml
- filename: awtomic-customers-api-openapi.yml
  format: yaml
  label: Awtomic Customers API
  slug: awtomic-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awtomic/openapi/awtomic-customers-api-openapi.yml
- filename: awtomic-moments-api-openapi.yml
  format: yaml
  label: Awtomic Moments API
  slug: awtomic-moments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awtomic/openapi/awtomic-moments-api-openapi.yml
- filename: awtomic-selling-plan-groups-api-openapi.yml
  format: yaml
  label: Awtomic Selling plan groups API
  slug: awtomic-selling-plan-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awtomic/openapi/awtomic-selling-plan-groups-api-openapi.yml
- filename: awtomic-subscriptions-api-openapi.yml
  format: yaml
  label: Awtomic Subscriptions API
  slug: awtomic-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awtomic/openapi/awtomic-subscriptions-api-openapi.yml
- filename: awtomic-webhooks-api-openapi.yml
  format: yaml
  label: Awtomic Webhooks API
  slug: awtomic-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awtomic/openapi/awtomic-webhooks-api-openapi.yml
consequence_counts:
  physical: 6
  read: 20
  safety-critical: 3
  write: 29
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: Awtomic Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /customers/{customerId}/overrides
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /customers/{customerId}/subscriptions/{subscriptionId}/disable-autorenew
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /subscriptions/{subscriptionId}/overrides
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /customers/{customerId}/subscriptions/{subscriptionId}/order-now
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /customers/{customerId}/subscriptions/{subscriptionId}/origin-order/fulfillments/{fulfillmentId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /customers/{customerId}/subscriptions/{subscriptionId}/payment-method
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /customers/{customerId}/subscriptions/{subscriptionId}/send-customer-payment-email
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /customers/{customerId}/subscriptions/{subscriptionId}/skip
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /subscriptions/{subscriptionId}/lines/{subscriptionLineId}/reduce-prepaid-plan
operation_count: 58
overview: 'Awtomic exposes 58 API operations that an AI agent could call, of which 38 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read, 29 write, 6 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Awtomic
provider_slug: awtomic
slug: awtomic-agentic-access
source_filename: awtomic-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: generated\nsource: openapi/awtomic-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 58\n  by_action_class:\n    connected: 20\n    acting: 38\n  by_consequence:\n    read: 20\n    write: 29\n    safety-critical: 3\n    physical: 6\n  human_in_the_loop_required: 3\noperations:\n- path: /bundles/{bundleId}\n  method: get\n  operationId: getBundle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers/{customerId}\n  method: get\n  operationId: getCustomer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /customers/{customerId}/address\n  method: get\n  operationId: getCustomerAddresses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers/{customerId}/addresses\n  method: post\n  operationId: postCustomerAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers/{customerId}/addresses/{addressId}\n  method: put\n  operationId: putCustomerAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /customers/{customerId}/overrides\n  method: post\n  operationId: postCustomerSetOverrides\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /customers/{customerId}/payment-methods\n  method: get\n  operationId: getCustomerPaymentMethods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers/{customerId}/subscriptions\n  method: get\n  operationId: getCustomerSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers/{customerId}/subscriptions/{subscriptionId}\n  method: get\n  operationId:\
  \ getCustomerSubscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers/{customerId}/subscriptions/{subscriptionId}/add-bab\n  method: post\n  operationId: postSubscriptionBundle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers/{customerId}/subscriptions/{subscriptionId}/available-selling-plans\n  method: get\n  operationId: getAvailableSellingPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers/{customerId}/subscriptions/{subscriptionId}/billing-attempt-retries\n  method: get\n  operationId: getBillingAttemptRetries\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers/{customerId}/subscriptions/{subscriptionId}/billing-attempts\n  method: get\n  operationId: getBillingAttempts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers/{customerId}/subscriptions/{subscriptionId}/cancel\n  method: post\n  operationId: postSubscriptionCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers/{customerId}/subscriptions/{subscriptionId}/custom-attributes\n  method: put\n  operationId: putSubscriptionCustomAttributes\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers/{customerId}/subscriptions/{subscriptionId}/delete-discounts\n  method: post\n  operationId: deleteDiscountFromSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers/{customerId}/subscriptions/{subscriptionId}/delivery-method\n  method: post\n  operationId: postSubscriptionDeliveryMethod\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers/{customerId}/subscriptions/{subscriptionId}/disable-autorenew\n  method: post\n  operationId: postSubscriptionDisableAutorenew\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /customers/{customerId}/subscriptions/{subscriptionId}/discount\n  method: post\n  operationId: postSubscriptionAddDiscount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers/{customerId}/subscriptions/{subscriptionId}/discount-codes/{discountCode}\n\
  \  method: post\n  operationId: postSubscriptionAddDiscountCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers/{customerId}/subscriptions/{subscriptionId}/fail\n  method: post\n  operationId: postSubscriptionFail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers/{customerId}/subscriptions/{subscriptionId}/frequency\n  method: post\n  operationId: postSubscriptionFrequency\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers/{customerId}/subscriptions/{subscriptionId}/frequency\n  method: get\n  operationId: getSubscriptionFrequencyPreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers/{customerId}/subscriptions/{subscriptionId}/lines\n  method: post\n  operationId: postSubscriptionLines\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers/{customerId}/subscriptions/{subscriptionId}/next-billing-date\n  method: post\n  operationId: postSubscriptionNextBillingDate\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers/{customerId}/subscriptions/{subscriptionId}/order-now\n  method: post\n  operationId: postSubscriptionOrderNow\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers/{customerId}/subscriptions/{subscriptionId}/origin-order\n  method: get\n  operationId: getSubscriptionOriginOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /customers/{customerId}/subscriptions/{subscriptionId}/origin-order/fulfillments\n  method: get\n  operationId: getFulfillments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers/{customerId}/subscriptions/{subscriptionId}/origin-order/fulfillments/{fulfillmentId}\n  method: post\n  operationId: postFulfillment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers/{customerId}/subscriptions/{subscriptionId}/pause\n  method: post\n  operationId: postSubscriptionPause\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers/{customerId}/subscriptions/{subscriptionId}/payment-method\n  method: put\n  operationId: putSubscriptionPaymentMethod\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers/{customerId}/subscriptions/{subscriptionId}/reactivate\n  method: post\n  operationId: postSubscriptionReactivate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /customers/{customerId}/subscriptions/{subscriptionId}/send-customer-payment-email\n  method: post\n  operationId: postSendCustomerPaymentEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers/{customerId}/subscriptions/{subscriptionId}/shipping-options\n  method: post\n  operationId: getSubscriptionShippingOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers/{customerId}/subscriptions/{subscriptionId}/skip\n  method: post\n  operationId: postSubscriptionSkip\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers/{customerId}/subscriptions/{subscriptionId}/swap-product-for-bab\n  method: post\n  operationId: postSubscriptionSwapProductForBundle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers/{customerId}/subscriptions/{subscriptionId}/update-customer\n  method: put\n  operationId: putCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /moments/{momentId}/trigger\n  method: post\n  operationId: triggerCustomMoment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shops/selling-plan-groups\n  method: get\n  operationId: getSellingPlanGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shops/selling-plan-groups/{sellingPlanGroupId}\n  method: get\n  operationId: getSellingPlanGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shops/selling-plan-groups/{sellingPlanGroupId}/products\n\
  \  method: put\n  operationId: putSellingPlanGroupProducts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions\n  method: get\n  operationId: getSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/{subscriptionId}/clear-needs-review\n  method: put\n  operationId: putSubscriptionClearNeedsReview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/{subscriptionId}/delivery-address\n\
  \  method: put\n  operationId: putSubscriptionDeliveryAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/{subscriptionId}/delivery-price\n  method: put\n  operationId: putSubscriptionDeliveryPrice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/{subscriptionId}/lines/{subscriptionLineId}/extend-prepaid-plan\n  method: put\n  operationId: postSubscriptionExtendPrepaidPlan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/{subscriptionId}/lines/{subscriptionLineId}/reduce-prepaid-plan\n  method: put\n  operationId: postSubscriptionReducePrepaidPlan\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/{subscriptionId}/lines/{subscriptionLineId}/skip-shuffle-product\n  method: put\n  operationId: skipBundleUpcomingProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n   \
  \   triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/{subscriptionId}/lines/{subscriptionLineId}/unskip-shuffle-product\n  method: put\n  operationId: unskipBundleUpcomingProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/{subscriptionId}/lines/{subscriptionLineId}/upcoming-products\n  method: get\n  operationId: getBundleUpcomingProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/{subscriptionId}/max-cycles\n  method: put\n  operationId: putSubscriptionMaxCycles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/{subscriptionId}/overrides\n  method: post\n  operationId: postSubscriptionSetOverrides\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /subscriptions/{subscriptionId}/total-successful-billing-count\n  method: get\n  operationId: getTotalSuccessfulBillingCount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: get\n  operationId: getWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{webhookId}\n  method: put\n  operationId: updateWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{webhookId}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{webhookId}/calls\n  method: get\n  operationId: getWebhookCalls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/awtomic/agentic-access/awtomic-agentic-access.yml
summary_line: 58 operations · 38 acting · 3 human-in-the-loop
tags:
- Company
- Wine
- Subscription
- E-Commerce
- Shopify
---
