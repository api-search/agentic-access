---
acting_count: 83
action_class_counts:
  acting: 83
  connected: 125
api_specs:
- filename: gingr-invoices-api-openapi.yml
  format: yaml
  label: Gingr Invoices API
  slug: gingr-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gingr/openapi/gingr-invoices-api-openapi.yml
- filename: gingr-payments-api-openapi.yml
  format: yaml
  label: Gingr Payments API
  slug: gingr-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gingr/openapi/gingr-payments-api-openapi.yml
- filename: gingr-pets-api-openapi.yml
  format: yaml
  label: Gingr Pets API
  slug: gingr-pets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gingr/openapi/gingr-pets-api-openapi.yml
- filename: gingr-booking-type-rates-api-openapi.yml
  format: yaml
  label: Gingr Booking Type Rates API
  slug: gingr-booking-type-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gingr/openapi/gingr-booking-type-rates-api-openapi.yml
- filename: gingr-bookings-api-openapi.yml
  format: yaml
  label: Gingr Bookings API
  slug: gingr-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gingr/openapi/gingr-bookings-api-openapi.yml
- filename: gingr-card-on-file-api-openapi.yml
  format: yaml
  label: Gingr Card On File API
  slug: gingr-card-on-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gingr/openapi/gingr-card-on-file-api-openapi.yml
- filename: gingr-config-api-openapi.yml
  format: yaml
  label: Gingr Config API
  slug: gingr-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gingr/openapi/gingr-config-api-openapi.yml
- filename: gingr-group-classes-api-openapi.yml
  format: yaml
  label: Gingr Group Classes API
  slug: gingr-group-classes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gingr/openapi/gingr-group-classes-api-openapi.yml
- filename: gingr-parents-api-openapi.yml
  format: yaml
  label: Gingr Parents API
  slug: gingr-parents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gingr/openapi/gingr-parents-api-openapi.yml
- filename: gingr-payment-api-openapi.yml
  format: yaml
  label: Gingr Payment API
  slug: gingr-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gingr/openapi/gingr-payment-api-openapi.yml
- filename: gingr-precheck-api-openapi.yml
  format: yaml
  label: Gingr Precheck API
  slug: gingr-precheck-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gingr/openapi/gingr-precheck-api-openapi.yml
- filename: gingr-upload-api-openapi.yml
  format: yaml
  label: Gingr Upload API
  slug: gingr-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gingr/openapi/gingr-upload-api-openapi.yml
consequence_counts:
  physical: 10
  read: 125
  safety-critical: 1
  write: 72
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Gingr Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/config/disabled-dates
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/bookings/{bookingId}/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/config/refund-reasons
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/invoices/{invoiceId}/refund-items
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/parents/{parentId}/parent-packages
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/payments/charge
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/payments/deposits/{depositId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/payments/deposits/{depositId}/refund
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/payments/invoices/{invoiceId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/payments/invoices/{invoiceId}/refund
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/payments/void-items
operation_count: 208
overview: 'Gingr exposes 208 API operations that an AI agent could call, of which 83 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 125 read, 72 write, 10 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Gingr
provider_slug: gingr
slug: gingr-agentic-access
source_filename: gingr-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/gingr-booking-type-rates-api-openapi.yml, openapi/gingr-bookings-api-openapi.yml,\n  openapi/gingr-card-on-file-api-openapi.yml, openapi/gingr-config-api-openapi.yml, openapi/gingr-group-classes-api-openapi.yml,\n  openapi/gingr-invoices-api-openapi.yml, openapi/gingr-parents-api-openapi.yml, openapi/gingr-payment-api-openapi.yml,\n  openapi/gingr-payments-api-openapi.yml, openapi/gingr-pets-api-openapi.yml, openapi/gingr-precheck-api-openapi.yml,\n  openapi/gingr-upload-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 208\n  by_action_class:\n    acting: 83\n    connected: 125\n  by_consequence:\n    write: 72\n    read: 125\n    physical: 10\n    safety-critical: 1\n\
  \  human_in_the_loop_required: 1\noperations:\n- path: /v1/config/booking-types/{bookingTypeId}/rates\n  method: post\n  operationId: BookingTypeRatesCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/config/booking-type-rates\n  method: get\n  operationId: BookingTypeRatesList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bookings/available-specialists\n  method: get\n  operationId: AvailableSpecialists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bookings/next-available-specialists\n  method: get\n  operationId: nextAvailableSpecialists\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bookings/{bookingId}/feeding-administration-status\n  method: get\n  operationId: v1BookingFeedingAdministrationStatusList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bookings/{bookingId}/feeding-administration-status\n  method: put\n  operationId: v1BookingFeedingAdministrationStatusSave\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookings/{bookingId}/medication-administration-status\n  method: get\n  operationId: v1BookingMedicationAdministrationStatusList\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bookings/{bookingId}/medication-administration-status\n  method: put\n  operationId: v1BookingMedicationAdministrationStatusSave\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookings/{bookingId}/belongings\n  method: post\n  operationId: v1CreateBookingBelonging\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookings/{bookingId}/belongings/{belongingId}\n  method: put\n \
  \ operationId: v1UpdateBookingBelonging\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookings/{bookingId}/belongings/{belongingId}\n  method: delete\n  operationId: v1DeleteBookingBelonging\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookings/{bookingId}/check-in\n  method: post\n  operationId: v1BookingCheckIn\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookings/estimates\n  method: get\n  operationId: v1BookingsEstimates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bookings\n  method: get\n  operationId: v1BookingsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bookings\n  method: post\n  operationId: v1CreateBooking\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookings/{bookingId}\n  method: get\n  operationId: v1BookingDetails\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bookings/{bookingId}\n  method: put\n  operationId: v1UpdateBooking\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookings/available-lodgings\n  method: get\n  operationId: BookingsAvailableLodgings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bookings/{bookingId}/services\n  method: put\n  operationId: v1BookingAddService\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookings/last-service-duration\n  method: get\n  operationId: V1BookingsLastServiceDuration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bookings/booking-estimate\n  method: post\n  operationId: v1BookingGenerateEstimate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookings/{bookingId}/cancel\n  method: put\n  operationId: V1BookingsCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookings/{bookingId}/estimate\n  method: get\n  operationId: BookingEstimate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bookings/{bookingId}/precheck\n  method: get\n  operationId: v1BookingPrecheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bookings/{bookingId}/precheck\n  method: post\n  operationId: v1BookingsSubmitPrecheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookings/{bookingId}/checkout\n  method: post\n  operationId: v1BookingCheckout\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookings/{bookingId}/accept\n  method: post\n  operationId: v1BookingAccept\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookings/{bookingId}/wait-list\n  method: post\n  operationId: v1BookingMoveToWaitList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookings/{bookingId}/booking-services/{bookingServiceId}\n  method: delete\n  operationId: BookingServiceDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookings/{bookingId}/booking-service-options/{bookingServiceOptionId}\n  method: delete\n  operationId: DeleteBookingServiceOption\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookings/{bookingId}/booking-services/{bookingServiceId}/complete\n  method: post\n  operationId:\
  \ v1BookingServiceComplete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookings/{bookingId}/booking-service-options/{bookingServiceOptionId}/complete\n  method: post\n  operationId: v1BookingCompleteServiceOption\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookings/validate-capacity\n  method: get\n  operationId: v1bookingsValidateCapacityGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bookings/validate-capacity\n\
  \  method: post\n  operationId: v1bookingsValidateCapacity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookings/validate-forms\n  method: get\n  operationId: BookingsValidateForms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bookings/validate-immunizations\n  method: get\n  operationId: BookingsValidateImmunizations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bookings/validate-agreements\n  method: get\n  operationId: V1BookingsValidateAgreements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bookings/validate-prior-bookings\n  method: get\n  operationId: BookingsValidatePriorBookings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bookings/deposits\n  method: get\n  operationId: BookingsDeposits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bookings/validate-evaluations\n  method: get\n  operationId: V1BookingsValidateEvaluations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bookings/default-rates\n  method: get\n  operationId: V1BookingsDefaultRates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/bookings/standing-bookings/pets/{petId}\n  method: get\n  operationId: StandingBookingsListByPetId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bookings/standing-bookings/{standingBookingId}/cancel\n  method: post\n  operationId: StandingBookingsCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookings/standing-bookings/{standingBookingId}\n  method: delete\n  operationId: v1DeleteStandingBooking\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/card-on-file\n  method: post\n  operationId: cardOnFileGenerateUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/config/account-codes\n  method: get\n  operationId: v1ConfigAccountCodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/agreement-templates\n  method: get\n  operationId: v1configAgreementTemplatesList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/areas\n  method: get\n  operationId: getAreasList\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/areas\n  method: post\n  operationId: createArea\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/config/belonging-areas\n  method: get\n  operationId: getBelongingAreasList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/belonging-types\n  method: get\n  operationId: v1ListBelongingTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/booking-categories\n\
  \  method: get\n  operationId: listBookingCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/booking-categories/{bookingCategoryId}\n  method: get\n  operationId: getBookingCategoryDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/booking-types\n  method: get\n  operationId: ConfigBookingTypesList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/booking-types/{bookingTypeId}\n  method: get\n  operationId: ConfigBookingTypesDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/breeds\n  method: get\n  operationId:\
  \ ConfigBreedsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/breeds\n  method: post\n  operationId: v1ConfigBreedsCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/config/breeds/{breedId}\n  method: get\n  operationId: V1ConfigBreedsDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/clear-cache\n  method: delete\n  operationId: v1ClearCache\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/config/cancellation-reasons\n  method: get\n  operationId: CancellationReasonList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/cancellation-reasons\n  method: post\n  operationId: CancellationReasonCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/config/deposit-dates\n  method: get\n  operationId: V1ConfigDepositDatesList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/disabled-dates\n\
  \  method: get\n  operationId: DisabledDatesList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/disabled-dates\n  method: post\n  operationId: v1ConfigDisabledDatesCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/config/feeding-schedules\n  method: get\n  operationId: FeedingSchedulesList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/feeding-methods\n  method: get\n  operationId: FeedingMethodsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/feeding-types\n  method: get\n  operationId: FeedingTypesList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/feeding-amounts\n  method: get\n  operationId: feedingAmountsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/feeding-units\n  method: get\n  operationId: FeedingUnitsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/booking-form\n  method: get\n  operationId: V1ConfigBookingForm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/config/pet-form\n  method: get\n  operationId: V1ConfigPetForm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/parent-form\n  method: get\n  operationId: v1ConfigParentForm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/hours/recurring\n  method: get\n  operationId: v1ConfigHoursRecurring\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/hours/specific-date\n  method: get\n  operationId: V1ConfigHoursSpecificDate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/immunization-types\n  method: get\n  operationId: V1ConfigImmunizationTypes\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/locations/{locationId}\n  method: get\n  operationId: v1LocationDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/locations\n  method: get\n  operationId: V1ConfigLocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/locations-pilot\n  method: get\n  operationId: v1ConfigLocationsPilot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/lodgings\n  method: get\n  operationId: v1ConfigLodgingsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/medication-amounts\n  method: get\n  operationId: MedicationAmountsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/medication-schedules\n  method: get\n  operationId: MedicationSchedulesList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/medication-types\n  method: get\n  operationId: MedicationTypesList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/medication-units\n  method: get\n  operationId: MedicationUnitsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/config/membership-types\n  method: get\n  operationId: v1ConfigMembershipTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/membership-types/{membershipTypeId}\n  method: get\n  operationId: v1ConfigMembershipTypeDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/open-item-types\n  method: get\n  operationId: v1ConfigOpenItemTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/open-item-types/{itemId}\n  method: put\n  operationId: v1ConfigOpenItemTypesUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/config/organization-groups\n  method: get\n  operationId: v1ConfigOrganizationGroupsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/package-types\n  method: get\n  operationId: getConfigPackageTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/package-types/{packageTypeId}\n  method: get\n  operationId: getConfigPackageTypeDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/payment-methods\n  method: get\n  operationId: V1ConfigPaymentMethods\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/promotion-types\n  method: get\n  operationId: v1ConfigPromotionTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/promotion-types\n  method: post\n  operationId: v1ConfigPromotionTypesStore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/config/promotion-types/{promotionTypeId}\n  method: get\n  operationId: v1ConfigPromotionTypeShow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/referral-sources\n\
  \  method: get\n  operationId: ReferralSourcesList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/referral-sources\n  method: post\n  operationId: ReferralSourcesCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/config/refund-reasons\n  method: get\n  operationId: RefundReasonsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/refund-reasons\n  method: post\n  operationId: RefundReasonsCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/config/regions\n  method: get\n  operationId: v1ConfigRegions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/report-card-form\n  method: get\n  operationId: ReportCardForm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/retail-types\n  method: get\n  operationId: v1ConfigRetailTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/retail-types/{retailTypeId}\n  method: get\n  operationId: v1ConfigRetailTypesDetail\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/reward-points\n  method: get\n  operationId: ConfigRewardPointsConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/service-options\n  method: get\n  operationId: v1ConfigServiceOptionsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/service-options/{serviceOptionId}\n  method: delete\n  operationId: v1ConfigServiceOptionsDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/config/service-types\n  method: get\n  operationId: v1ConfigServiceTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/service-types/{serviceTypeId}\n  method: get\n  operationId: v1ConfigServiceTypesDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/service-type-rates\n  method: get\n  operationId: V1ConfigServiceTypeRates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/species\n  method: get\n  operationId: v1ConfigSpeciesList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/species\n\
  \  method: post\n  operationId: v1ConfigSpeciesCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/config/tax-rates\n  method: get\n  operationId: V1ConfigTaxRates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/temperament-types\n  method: get\n  operationId: v1ConfigTemperamentTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/temperament-types\n  method: post\n  operationId: v1ConfigTemperamentTypesCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/config/vets\n  method: get\n  operationId: ConfigVetsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config/vets\n  method: post\n  operationId: VetsAdd\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/config/vets/{vetId}\n  method: put\n  operationId: v1VetsUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (58 KB total) ---\n# Full source: https://artifacts.apis.io/gingr/agentic-access/gingr-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/gingr/agentic-access/gingr-agentic-access.yml
summary_line: 208 operations · 83 acting · 1 human-in-the-loop
tags:
- Pet Care
- Pet Daycare
- Boarding
- Grooming
- Vertical SaaS
- Scheduling
- Payments
---
