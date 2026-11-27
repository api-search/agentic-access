---
acting_count: 81
action_class_counts:
  acting: 81
  connected: 34
api_specs:
- filename: getmyhotels-com-account-api-openapi.yml
  format: yaml
  label: GetMyHotels Account API
  slug: getmyhotels-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getmyhotels-com/openapi/getmyhotels-com-account-api-openapi.yml
- filename: getmyhotels-com-admin-api-openapi.yml
  format: yaml
  label: GetMyHotels Admin API
  slug: getmyhotels-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getmyhotels-com/openapi/getmyhotels-com-admin-api-openapi.yml
- filename: getmyhotels-com-app-api-openapi.yml
  format: yaml
  label: GetMyHotels App API
  slug: getmyhotels-com-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getmyhotels-com/openapi/getmyhotels-com-app-api-openapi.yml
- filename: getmyhotels-com-bookings-api-openapi.yml
  format: yaml
  label: GetMyHotels Bookings API
  slug: getmyhotels-com-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getmyhotels-com/openapi/getmyhotels-com-bookings-api-openapi.yml
- filename: getmyhotels-com-chat-api-openapi.yml
  format: yaml
  label: GetMyHotels Chat API
  slug: getmyhotels-com-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getmyhotels-com/openapi/getmyhotels-com-chat-api-openapi.yml
- filename: getmyhotels-com-consents-api-openapi.yml
  format: yaml
  label: GetMyHotels Consents API
  slug: getmyhotels-com-consents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getmyhotels-com/openapi/getmyhotels-com-consents-api-openapi.yml
- filename: getmyhotels-com-devices-api-openapi.yml
  format: yaml
  label: GetMyHotels Devices API
  slug: getmyhotels-com-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getmyhotels-com/openapi/getmyhotels-com-devices-api-openapi.yml
- filename: getmyhotels-com-favorites-api-openapi.yml
  format: yaml
  label: GetMyHotels Favorites API
  slug: getmyhotels-com-favorites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getmyhotels-com/openapi/getmyhotels-com-favorites-api-openapi.yml
- filename: getmyhotels-com-flights-api-openapi.yml
  format: yaml
  label: GetMyHotels Flights API
  slug: getmyhotels-com-flights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getmyhotels-com/openapi/getmyhotels-com-flights-api-openapi.yml
- filename: getmyhotels-com-hotels-api-openapi.yml
  format: yaml
  label: GetMyHotels Hotels API
  slug: getmyhotels-com-hotels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getmyhotels-com/openapi/getmyhotels-com-hotels-api-openapi.yml
- filename: getmyhotels-com-live-activities-api-openapi.yml
  format: yaml
  label: GetMyHotels Live Activities API
  slug: getmyhotels-com-live-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getmyhotels-com/openapi/getmyhotels-com-live-activities-api-openapi.yml
- filename: getmyhotels-com-notifications-api-openapi.yml
  format: yaml
  label: GetMyHotels Notifications API
  slug: getmyhotels-com-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getmyhotels-com/openapi/getmyhotels-com-notifications-api-openapi.yml
- filename: getmyhotels-com-payment-methods-api-openapi.yml
  format: yaml
  label: GetMyHotels Payment Methods API
  slug: getmyhotels-com-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getmyhotels-com/openapi/getmyhotels-com-payment-methods-api-openapi.yml
- filename: getmyhotels-com-payments-api-openapi.yml
  format: yaml
  label: GetMyHotels Payments API
  slug: getmyhotels-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getmyhotels-com/openapi/getmyhotels-com-payments-api-openapi.yml
- filename: getmyhotels-com-phone-api-openapi.yml
  format: yaml
  label: GetMyHotels Phone API
  slug: getmyhotels-com-phone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getmyhotels-com/openapi/getmyhotels-com-phone-api-openapi.yml
- filename: getmyhotels-com-price-watches-api-openapi.yml
  format: yaml
  label: GetMyHotels Price Watches API
  slug: getmyhotels-com-price-watches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getmyhotels-com/openapi/getmyhotels-com-price-watches-api-openapi.yml
- filename: getmyhotels-com-support-api-openapi.yml
  format: yaml
  label: GetMyHotels Support API
  slug: getmyhotels-com-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getmyhotels-com/openapi/getmyhotels-com-support-api-openapi.yml
- filename: getmyhotels-com-trips-api-openapi.yml
  format: yaml
  label: GetMyHotels Trips API
  slug: getmyhotels-com-trips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getmyhotels-com/openapi/getmyhotels-com-trips-api-openapi.yml
consequence_counts:
  physical: 17
  read: 34
  safety-critical: 1
  write: 63
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: GetMyHotels Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/bookings/{publicId}/share
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/admin/checkouts/card-intent
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/admin/checkouts/card/recover
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/admin/checkouts/cash
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/admin/checkouts/cash/recover
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/admin/checkouts/confirm
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/admin/checkouts/payment-link
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/admin/checkouts/quote
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v1/bookings/{publicId}/buyer-tax-details
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/chat/messages/{messagePublicId}/feedback
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/checkout/sessions
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/payment-methods
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/payment-methods/setup-intent
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/payment-methods/{publicId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/payments/bookings/{bookingPublicId}/complete
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/payments/hotel-checkout-intent
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/payments/hotel-checkout-quote
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/payments/{publicId}/confirm
operation_count: 115
overview: 'GetMyHotels exposes 115 API operations that an AI agent could call, of which 81 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 34 read, 63 write, 17 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GetMyHotels
provider_slug: getmyhotels-com
slug: getmyhotels-com-agentic-access
source_filename: getmyhotels-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/getmyhotels-com-account-api-openapi.yml, openapi/getmyhotels-com-admin-api-openapi.yml,\n  openapi/getmyhotels-com-app-api-openapi.yml, openapi/getmyhotels-com-bookings-api-openapi.yml,\n  openapi/getmyhotels-com-chat-api-openapi.yml, openapi/getmyhotels-com-consents-api-openapi.yml,\n  openapi/getmyhotels-com-devices-api-openapi.yml, openapi/getmyhotels-com-favorites-api-openapi.yml,\n  openapi/getmyhotels-com-flights-api-openapi.yml, openapi/getmyhotels-com-hotels-api-openapi.yml,\n  openapi/getmyhotels-com-live-activities-api-openapi.yml, openapi/getmyhotels-com-notifications-api-openapi.yml,\n  openapi/getmyhotels-com-payment-methods-api-openapi.yml, openapi/getmyhotels-com-payments-api-openapi.yml,\n  openapi/getmyhotels-com-phone-api-openapi.yml, openapi/getmyhotels-com-price-watches-api-openapi.yml,\n  openapi/getmyhotels-com-support-api-openapi.yml, openapi/getmyhotels-com-trips-api-openapi.yml\ndescription:\
  \ Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 115\n  by_action_class:\n    acting: 81\n    connected: 34\n  by_consequence:\n    write: 63\n    read: 34\n    physical: 17\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/account/set-password\n  method: post\n  operationId: postV1AccountSetPassword\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/delete\n  method: post\n  operationId: postV1AccountDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/profile\n  method: get\n  operationId: getV1AccountProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/profile\n  method: patch\n  operationId: patchV1AccountProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/export\n  method: post\n  operationId: postV1AccountExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/memory\n  method: get\n  operationId: getV1AccountMemory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/memory\n  method: put\n  operationId: putV1AccountMemory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/overview\n  method: get\n  operationId: getV1AdminOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/bookings\n  method: get\n  operationId: getV1AdminBookings\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/bookings/{publicId}\n  method: get\n  operationId: getV1AdminBookingsByPublicId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/bookings/{publicId}/resend-confirmation\n  method: post\n  operationId: postV1AdminBookingsByPublicIdResendConfirmation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/bookings/{publicId}/status\n  method: post\n  operationId: postV1AdminBookingsByPublicIdStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/support/tickets/{publicId}/status\n  method: post\n  operationId: postV1AdminSupportTicketsByPublicIdStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/support/tickets/{publicId}/assignment\n  method: post\n  operationId: postV1AdminSupportTicketsByPublicIdAssignment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/admin/checkouts/{publicId}\n  method: get\n  operationId: getV1AdminCheckoutsByPublicId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/checkouts/cash/recover\n  method: post\n  operationId: postV1AdminCheckoutsCashRecover\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/checkouts/card/recover\n  method: post\n  operationId: postV1AdminCheckoutsCardRecover\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/checkouts/quote\n  method: post\n  operationId: postV1AdminCheckoutsQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/checkouts/card-intent\n  method: post\n  operationId: postV1AdminCheckoutsCardIntent\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/admin/checkouts/cash\n  method: post\n  operationId: postV1AdminCheckoutsCash\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/checkouts/payment-link\n  method: post\n  operationId: postV1AdminCheckoutsPaymentLink\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/checkouts/confirm\n  method: post\n  operationId: postV1AdminCheckoutsConfirm\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/app-status\n  method: get\n  operationId: getV1AppStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bookings\n  method: post\n  operationId: postV1Bookings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookings\n  method: get\n  operationId: getV1Bookings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bookings/claim-guest\n  method: post\n  operationId: postV1BookingsClaimGuest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookings/{publicId}\n  method: get\n  operationId: getV1BookingsByPublicId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bookings/{publicId}/receipt\n  method: get\n  operationId: getV1BookingsByPublicIdReceipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bookings/{publicId}/buyer-tax-details\n  method: put\n  operationId: putV1BookingsByPublicIdBuyerTaxDetails\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookings/{publicId}/supplier-reservation\n  method: get\n  operationId: getV1BookingsByPublicIdSupplierReservation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bookings/{publicId}/resend-confirmation\n  method: post\n  operationId: postV1BookingsByPublicIdResendConfirmation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/bookings/{publicId}/review\n  method: post\n  operationId: postV1BookingsByPublicIdReview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookings/{publicId}/cancel\n  method: post\n  operationId: postV1BookingsByPublicIdCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookings/{publicId}/share\n  method: post\n  operationId: postV1BookingsByPublicIdShare\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookings/{publicId}/share\n  method: delete\n  operationId: deleteV1BookingsByPublicIdShare\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/bookings/{publicId}/auto-rebook\n  method: patch\n  operationId: patchV1BookingsByPublicIdAutoRebook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/share/booking/{shareToken}\n\
  \  method: get\n  operationId: getV1ShareBookingByShareToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bookings/{publicId}/modify\n  method: post\n  operationId: postV1BookingsByPublicIdModify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/composer/analyze\n  method: get\n  operationId: getV1ComposerAnalyze\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chat/sessions\n  method: get\n  operationId: getV1ChatSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/chat/sessions/{sessionPublicId}/messages\n  method: get\n  operationId: getV1ChatSessionsBySessionPublicIdMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chat/sessions/{sessionPublicId}\n  method: delete\n  operationId: deleteV1ChatSessionsBySessionPublicId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chat/sessions/{sessionPublicId}\n  method: patch\n  operationId: patchV1ChatSessionsBySessionPublicId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chat/sessions/{sessionPublicId}/pin\n  method: post\n  operationId: postV1ChatSessionsBySessionPublicIdPin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chat/sessions/{sessionPublicId}/archive\n  method: post\n  operationId: postV1ChatSessionsBySessionPublicIdArchive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chat/sessions/{sessionPublicId}/share\n  method: post\n  operationId: postV1ChatSessionsBySessionPublicIdShare\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chat/guest-session\n  method: post\n  operationId: postV1ChatGuestSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chat/claim-guest-session\n  method: post\n  operationId: postV1ChatClaimGuestSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n   \
  \ audit: required\n- path: /v1/chat/messages/{messagePublicId}/feedback\n  method: post\n  operationId: postV1ChatMessagesByMessagePublicIdFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chat/messages/{messagePublicId}/feedback\n  method: delete\n  operationId: deleteV1ChatMessagesByMessagePublicIdFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chat/messages/{messagePublicId}/edit\n  method: post\n  operationId: postV1ChatMessagesByMessagePublicIdEdit\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chat/messages/{messagePublicId}/regenerate\n  method: post\n  operationId: postV1ChatMessagesByMessagePublicIdRegenerate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chat/messages/{messagePublicId}/variant\n  method: post\n  operationId: postV1ChatMessagesByMessagePublicIdVariant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/chat\n  method: post\n  operationId: postApiChat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/consents\n  method: post\n  operationId: postV1Consents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/devices\n  method: post\n  operationId: postV1Devices\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/devices\n  method: delete\n  operationId: deleteV1Devices\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/devices/{token}\n  method: delete\n  operationId: deleteV1DevicesByToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/favorites\n  method: get\n  operationId: getV1Favorites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/favorites\n  method: post\n  operationId: postV1Favorites\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/favorites\n  method: delete\n  operationId: deleteV1Favorites\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/recent-views\n  method: get\n  operationId: getV1RecentViews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/recent-views\n  method: post\n\
  \  operationId: postV1RecentViews\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/flights/search\n  method: post\n  operationId: postV1FlightsSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/hotels/search\n  method: post\n  operationId: postV1HotelsSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/hotels/autosuggest\n  method: get\n  operationId: getV1HotelsAutosuggest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/hotels/{ref}\n  method: get\n  operationId: getV1HotelsByRef\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/hotels/{ref}/rooms\n  method: post\n  operationId: postV1HotelsByRefRooms\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/live-activities\n  method: post\n  operationId: postV1LiveActivities\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/live-activities\n  method: delete\n  operationId: deleteV1LiveActivities\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/live-activities/{pushToken}\n  method: delete\n  operationId: deleteV1LiveActivitiesByPushToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/notifications\n  method: get\n  operationId: getV1Notifications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/notifications/unread-count\n  method: get\n  operationId: getV1NotificationsUnreadCount\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/notifications/read-all\n  method: post\n  operationId: postV1NotificationsReadAll\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/notifications/{publicId}/read\n  method: post\n  operationId: postV1NotificationsByPublicIdRead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/notifications/preferences\n  method: get\n  operationId: getV1NotificationsPreferences\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/notifications/preferences\n  method: put\n  operationId: putV1NotificationsPreferences\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/payment-methods\n  method: get\n  operationId: getV1PaymentMethods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payment-methods\n  method: post\n  operationId: postV1PaymentMethods\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/payment-methods/setup-intent\n  method: post\n  operationId: postV1PaymentMethodsSetupIntent\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/payment-methods/{publicId}\n  method: delete\n  operationId: deleteV1PaymentMethodsByPublicId\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/payments/hotel-checkout-quote\n  method: post\n  operationId: postV1PaymentsHotelCheckoutQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/payments/hotel-checkout-intent\n  method: post\n  operationId: postV1PaymentsHotelCheckoutIntent\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/checkout/sessions\n  method: post\n  operationId: postV1CheckoutSessions\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/payments/{publicId}/confirm\n  method: post\n  operationId: postV1PaymentsByPublicIdConfirm\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/payments/bookings/{bookingPublicId}/complete\n  method: post\n  operationId: postV1PaymentsBookingsByBookingPublicIdComplete\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/payments/recovery/{token}\n  method: get\n  operationId: getV1PaymentsRecoveryByToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/phone/request-otp\n  method: post\n  operationId: postV1PhoneRequestOtp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/phone/verify-otp\n  method: post\n  operationId: postV1PhoneVerifyOtp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/price-watches\n  method: post\n  operationId: postV1PriceWatches\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/price-watches\n  method: get\n  operationId: getV1PriceWatches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/price-watches/{publicId}\n  method: get\n  operationId: getV1PriceWatchesByPublicId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/price-watches/{publicId}\n  method: delete\n  operationId: deleteV1PriceWatchesByPublicId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/price-watches/{publicId}/pause\n  method: post\n  operationId: postV1PriceWatchesByPublicIdPause\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (38 KB total) ---\n# Full source: https://artifacts.apis.io/getmyhotels-com/agentic-access/getmyhotels-com-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/getmyhotels-com/agentic-access/getmyhotels-com-agentic-access.yml
summary_line: 115 operations · 81 acting · 1 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- Travel
- Hotels
- Booking
- Concierge
---
