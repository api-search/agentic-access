---
acting_count: 48
action_class_counts:
  acting: 48
  connected: 31
api_specs:
- filename: foldlaundry-com-addresses-api-openapi.yml
  format: yaml
  label: Fold Laundry Addresses API
  slug: foldlaundry-com-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foldlaundry-com/openapi/foldlaundry-com-addresses-api-openapi.yml
- filename: foldlaundry-com-auth-api-openapi.yml
  format: yaml
  label: Fold Laundry Auth API
  slug: foldlaundry-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foldlaundry-com/openapi/foldlaundry-com-auth-api-openapi.yml
- filename: foldlaundry-com-b2b-api-openapi.yml
  format: yaml
  label: Fold Laundry B2B API
  slug: foldlaundry-com-b2b-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foldlaundry-com/openapi/foldlaundry-com-b2b-api-openapi.yml
- filename: foldlaundry-com-claims-api-openapi.yml
  format: yaml
  label: Fold Laundry Claims API
  slug: foldlaundry-com-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foldlaundry-com/openapi/foldlaundry-com-claims-api-openapi.yml
- filename: foldlaundry-com-cleaning-api-openapi.yml
  format: yaml
  label: Fold Laundry Cleaning API
  slug: foldlaundry-com-cleaning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foldlaundry-com/openapi/foldlaundry-com-cleaning-api-openapi.yml
- filename: foldlaundry-com-credits-api-openapi.yml
  format: yaml
  label: Fold Laundry Credits API
  slug: foldlaundry-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foldlaundry-com/openapi/foldlaundry-com-credits-api-openapi.yml
- filename: foldlaundry-com-driver-api-openapi.yml
  format: yaml
  label: Fold Laundry Driver API
  slug: foldlaundry-com-driver-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foldlaundry-com/openapi/foldlaundry-com-driver-api-openapi.yml
- filename: foldlaundry-com-markets-api-openapi.yml
  format: yaml
  label: Fold Laundry Markets API
  slug: foldlaundry-com-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foldlaundry-com/openapi/foldlaundry-com-markets-api-openapi.yml
- filename: foldlaundry-com-notifications-api-openapi.yml
  format: yaml
  label: Fold Laundry Notifications API
  slug: foldlaundry-com-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foldlaundry-com/openapi/foldlaundry-com-notifications-api-openapi.yml
- filename: foldlaundry-com-orders-api-openapi.yml
  format: yaml
  label: Fold Laundry Orders API
  slug: foldlaundry-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foldlaundry-com/openapi/foldlaundry-com-orders-api-openapi.yml
- filename: foldlaundry-com-photos-api-openapi.yml
  format: yaml
  label: Fold Laundry Photos API
  slug: foldlaundry-com-photos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foldlaundry-com/openapi/foldlaundry-com-photos-api-openapi.yml
- filename: foldlaundry-com-promos-api-openapi.yml
  format: yaml
  label: Fold Laundry Promos API
  slug: foldlaundry-com-promos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foldlaundry-com/openapi/foldlaundry-com-promos-api-openapi.yml
- filename: foldlaundry-com-quotes-api-openapi.yml
  format: yaml
  label: Fold Laundry Quotes API
  slug: foldlaundry-com-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foldlaundry-com/openapi/foldlaundry-com-quotes-api-openapi.yml
- filename: foldlaundry-com-recurring-api-openapi.yml
  format: yaml
  label: Fold Laundry Recurring API
  slug: foldlaundry-com-recurring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foldlaundry-com/openapi/foldlaundry-com-recurring-api-openapi.yml
- filename: foldlaundry-com-referrals-api-openapi.yml
  format: yaml
  label: Fold Laundry Referrals API
  slug: foldlaundry-com-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foldlaundry-com/openapi/foldlaundry-com-referrals-api-openapi.yml
- filename: foldlaundry-com-users-api-openapi.yml
  format: yaml
  label: Fold Laundry Users API
  slug: foldlaundry-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foldlaundry-com/openapi/foldlaundry-com-users-api-openapi.yml
consequence_counts:
  physical: 18
  read: 31
  safety-critical: 2
  write: 28
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Fold Laundry Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /auth/logout
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /notifications/templates/{triggerKey}/toggle
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /auth/otp/request
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /cleaning/orders/{id}/intake
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /cleaning/orders/{id}/itemize
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /cleaning/orders/{id}/quote
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /cleaning/orders/{id}/quote/send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /cleaning/orders/{id}/ready
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /cleaning/orders/{id}/start-processing
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /credits/apply
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /notifications/test-send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/preview-price
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/{id}/apply
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /orders/{id}/apply
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/{id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/{id}/photos
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders/{id}/schedule
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /quotes/{orderId}/approve
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /quotes/{orderId}/decline
operation_count: 79
overview: 'Fold Laundry exposes 79 API operations that an AI agent could call, of which 48 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 31 read, 28 write, 18 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Fold Laundry
provider_slug: foldlaundry-com
slug: foldlaundry-com-agentic-access
source_filename: foldlaundry-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/foldlaundry-com-addresses-api-openapi.yml, openapi/foldlaundry-com-auth-api-openapi.yml,\n  openapi/foldlaundry-com-b2b-api-openapi.yml, openapi/foldlaundry-com-claims-api-openapi.yml,\n  openapi/foldlaundry-com-cleaning-api-openapi.yml, openapi/foldlaundry-com-credits-api-openapi.yml,\n  openapi/foldlaundry-com-driver-api-openapi.yml, openapi/foldlaundry-com-markets-api-openapi.yml,\n  openapi/foldlaundry-com-notifications-api-openapi.yml, openapi/foldlaundry-com-orders-api-openapi.yml,\n  openapi/foldlaundry-com-photos-api-openapi.yml, openapi/foldlaundry-com-promos-api-openapi.yml,\n  openapi/foldlaundry-com-quotes-api-openapi.yml, openapi/foldlaundry-com-recurring-api-openapi.yml,\n  openapi/foldlaundry-com-referrals-api-openapi.yml, openapi/foldlaundry-com-users-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point\
  \ for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 79\n  by_action_class:\n    connected: 31\n    acting: 48\n  by_consequence:\n    read: 31\n    write: 28\n    physical: 18\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /addresses\n  method: get\n  operationId: getAddresses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /addresses\n  method: post\n  operationId: postAddresses\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /addresses/{id}\n  method: patch\n  operationId: patchAddressesById\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /addresses/{id}\n  method: delete\n  operationId: deleteAddressesById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /healthz\n  method: get\n  operationId: getHealthz\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/signup\n  method: post\n  operationId: postAuthSignup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n  \
  \    max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/login\n  method: post\n  operationId: postAuthLogin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/otp/request\n  method: post\n  operationId: postAuthOtpRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/otp/verify\n  method: post\n  operationId: postAuthOtpVerify\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/refresh\n  method: post\n  operationId: postAuthRefresh\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/logout\n  method: post\n  operationId: postAuthLogout\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /auth/me\n\
  \  method: get\n  operationId: getAuthMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /b2b/me\n  method: get\n  operationId: getB2bMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /b2b/{accountId}\n  method: get\n  operationId: getB2bByAccountId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /b2b/{accountId}/orders\n  method: get\n  operationId: getB2bByAccountIdOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /b2b/{accountId}/invoices\n  method: get\n  operationId: getB2bByAccountIdInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /b2b/{accountId}/rates\n  method: get\n  operationId: getB2bByAccountIdRates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /b2b/{accountId}/members\n  method: post\n  operationId: postB2bByAccountIdMembers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /b2b/{accountId}/members/{userId}\n  method: delete\n  operationId: deleteB2bByAccountIdMembersByUserId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n   \
  \   triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /claims\n  method: get\n  operationId: getClaims\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /claims\n  method: post\n  operationId: postClaims\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /claims/{id}\n  method: get\n  operationId: getClaimsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /claims/{id}/comment\n  method: post\n  operationId: postClaimsByIdComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /claims/{id}/dispose\n  method: post\n  operationId: postClaimsByIdDispose\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /claims/admin/all\n  method: get\n  operationId: getClaimsAdminAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cleaning/orders/{id}/intake\n  method: post\n  operationId: postCleaningOrdersByIdIntake\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n    \
  \  max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cleaning/orders/{id}/itemize\n  method: post\n  operationId: postCleaningOrdersByIdItemize\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cleaning/orders/{id}/quote\n  method: post\n  operationId: postCleaningOrdersByIdQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /cleaning/orders/{id}/quote/send\n  method: post\n  operationId: postCleaningOrdersByIdQuoteSend\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cleaning/orders/{id}/start-processing\n  method: post\n  operationId: postCleaningOrdersByIdStartProcessing\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cleaning/orders/{id}/ready\n  method: post\n\
  \  operationId: postCleaningOrdersByIdReady\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /credits/balance\n  method: get\n  operationId: getCreditsBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /credits/ledger\n  method: get\n  operationId: getCreditsLedger\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /credits/apply\n  method: post\n  operationId: postCreditsApply\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /credits/issue\n  method: post\n  operationId: postCreditsIssue\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /driver/manifest\n  method: get\n  operationId: getDriverManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /driver/pickups/{id}/start\n  method: post\n  operationId: postDriverPickupsByIdStart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /driver/pickups/{id}/complete\n  method: post\n  operationId: postDriverPickupsByIdComplete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /driver/deliveries/{id}/start\n  method: post\n  operationId: postDriverDeliveriesByIdStart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /driver/deliveries/{id}/complete\n  method: post\n  operationId: postDriverDeliveriesByIdComplete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /driver/admin/pickups/{id}/assign\n  method: post\n  operationId: postDriverAdminPickupsByIdAssign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /driver/admin/deliveries/{id}/assign\n  method: post\n  operationId: postDriverAdminDeliveriesByIdAssign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /markets\n  method: get\n  operationId: getMarkets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /markets\n  method: post\n  operationId: postMarkets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /markets/{code}/neighborhoods\n  method: get\n  operationId: getMarketsByCodeNeighborhoods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /markets/{code}/windows\n  method: get\n  operationId: getMarketsByCodeWindows\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /notifications/templates\n  method: get\n  operationId: getNotificationsTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /notifications/templates/{triggerKey}\n  method: get\n  operationId: getNotificationsTemplatesByTriggerKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /notifications/templates/{triggerKey}\n  method: put\n  operationId: putNotificationsTemplatesByTriggerKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /notifications/templates/{triggerKey}/toggle\n\
  \  method: patch\n  operationId: patchNotificationsTemplatesByTriggerKeyToggle\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /notifications/test-send\n  method: post\n  operationId: postNotificationsTestSend\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /notifications/recent\n  method: get\n  operationId: getNotificationsRecent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders\n  method: get\n  operationId: getOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders\n  method: post\n  operationId: postOrders\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/preview-price\n  method: post\n  operationId: postOrdersPreviewPrice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /orders/{id}\n  method: get\n  operationId: getOrdersById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/{id}/schedule\n  method: post\n  operationId: postOrdersByIdSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/{id}/cancel\n  method: post\n  operationId: postOrdersByIdCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/admin/all\n  method: get\n  operationId: getOrdersAdminAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/{id}/photos\n  method: get\n  operationId: getOrdersByIdPhotos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/{id}/photos\n  method: post\n  operationId: postOrdersByIdPhotos\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/{id}/apply\n  method: post\n  operationId:\
  \ postOrdersByIdApply\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/{id}/apply\n  method: delete\n  operationId: deleteOrdersByIdApply\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /promos\n  method: get\n  operationId: getPromos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /promos\n  method:\
  \ post\n  operationId: postPromos\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /promos/{id}\n  method: patch\n  operationId: patchPromosById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /promos/validate\n  method: post\n  operationId: postPromosValidate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quotes/{orderId}\n  method: get\n  operationId: getQuotesByOrderId\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quotes/{orderId}/approve\n  method: post\n  operationId: postQuotesByOrderIdApprove\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /quotes/{orderId}/decline\n  method: post\n  operationId: postQuotesByOrderIdDecline\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recurring\n  method: get\n  operationId: getRecurring\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recurring\n  method: post\n  operationId: postRecurring\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recurring/{id}\n  method: patch\n  operationId: patchRecurringById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recurring/{id}/pause\n  method: post\n  operationId: postRecurringByIdPause\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recurring/{id}/skip\n  method: post\n  operationId: postRecurringByIdSkip\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recurring/admin/materialize\n  method: post\n  operationId: postRecurringAdminMaterialize\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /referrals/me\n  method: get\n  operationId: getReferralsMe\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users\n  method: get\n  operationId: getUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{id}\n  method: get\n  operationId: getUsersById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/foldlaundry-com/agentic-access/foldlaundry-com-agentic-access.yml
summary_line: 79 operations · 48 acting · 2 human-in-the-loop
tags:
- Laundry
- On-Demand
- Delivery
- Los Angeles
- San Francisco
- Services
---
