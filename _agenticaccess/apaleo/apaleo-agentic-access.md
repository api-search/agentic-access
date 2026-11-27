---
acting_count: 74
action_class_counts:
  acting: 74
  connected: 50
api_specs:
- filename: apaleo-booking-api-openapi.yml
  format: yaml
  label: apaleo Booking API
  slug: apaleo-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apaleo/openapi/apaleo-booking-api-openapi.yml
- filename: apaleo-authorization-api-openapi.yml
  format: yaml
  label: apaleo Authorization API
  slug: apaleo-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apaleo/openapi/apaleo-authorization-api-openapi.yml
- filename: apaleo-authorizationactions-api-openapi.yml
  format: yaml
  label: apaleo Authorization Actions API
  slug: apaleo-authorizationactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apaleo/openapi/apaleo-authorizationactions-api-openapi.yml
- filename: apaleo-block-api-openapi.yml
  format: yaml
  label: apaleo Block API
  slug: apaleo-block-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apaleo/openapi/apaleo-block-api-openapi.yml
- filename: apaleo-blockactions-api-openapi.yml
  format: yaml
  label: apaleo Block Actions API
  slug: apaleo-blockactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apaleo/openapi/apaleo-blockactions-api-openapi.yml
- filename: apaleo-group-api-openapi.yml
  format: yaml
  label: apaleo Group API
  slug: apaleo-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apaleo/openapi/apaleo-group-api-openapi.yml
- filename: apaleo-groupactions-api-openapi.yml
  format: yaml
  label: apaleo Group Actions API
  slug: apaleo-groupactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apaleo/openapi/apaleo-groupactions-api-openapi.yml
- filename: apaleo-offer-api-openapi.yml
  format: yaml
  label: apaleo Offer API
  slug: apaleo-offer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apaleo/openapi/apaleo-offer-api-openapi.yml
- filename: apaleo-paymentaccountactions-api-openapi.yml
  format: yaml
  label: apaleo Payment Account Actions API
  slug: apaleo-paymentaccountactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apaleo/openapi/apaleo-paymentaccountactions-api-openapi.yml
- filename: apaleo-reservation-api-openapi.yml
  format: yaml
  label: apaleo Reservation API
  slug: apaleo-reservation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apaleo/openapi/apaleo-reservation-api-openapi.yml
- filename: apaleo-reservationactions-api-openapi.yml
  format: yaml
  label: apaleo Reservation Actions API
  slug: apaleo-reservationactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apaleo/openapi/apaleo-reservationactions-api-openapi.yml
- filename: apaleo-types-api-openapi.yml
  format: yaml
  label: apaleo Types API
  slug: apaleo-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apaleo/openapi/apaleo-types-api-openapi.yml
- filename: apaleo-payment-account-api-openapi.yml
  format: yaml
  label: apaleo Payment Account API
  slug: apaleo-payment-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apaleo/openapi/apaleo-payment-account-api-openapi.yml
consequence_counts:
  physical: 19
  read: 50
  write: 55
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: apaleo Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /booking/v0-nsfw/authorization-actions/{authorizationId}/expire-payment-link
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /booking/v0-nsfw/authorizations/by-link
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /booking/v0-nsfw/authorizations/by-payment-account
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /booking/v0-nsfw/payment-account-actions/{paymentAccountId}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /booking/v0-nsfw/payment-account-actions/{paymentAccountId}/commit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /booking/v0-nsfw/payment-account-actions/{paymentAccountId}/expire-payment-link
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /booking/v0-nsfw/payment-account-actions/{paymentAccountId}/fail
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /booking/v0-nsfw/payment-account-actions/{paymentAccountId}/set-details
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /booking/v0-nsfw/payment-accounts/by-authorization
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /booking/v0-nsfw/payment-accounts/by-link
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /booking/v0-nsfw/payment-accounts/by-pci-credit-card-token
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /booking/v0-nsfw/payment-accounts/by-pci-transaction-id-token
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /booking/v0-nsfw/payment-accounts/by-stored-payment-method
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /booking/v0-nsfw/payment-accounts/by-terminal
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /booking/v0-nsfw/reservation-actions/{id}/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /booking/v1/reservation-actions/{id}/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /finance/v1/folio-actions/{folioId}/charges
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /finance/v1/folios/{folioId}/payments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /finance/v1/invoices
operation_count: 124
overview: 'apaleo exposes 124 API operations that an AI agent could call, of which 74 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 50 read, 55 write, and 19 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: apaleo
provider_slug: apaleo
slug: apaleo-agentic-access
source_filename: apaleo-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/apaleo-authorization-api-openapi.yml, openapi/apaleo-authorizationactions-api-openapi.yml,\n  openapi/apaleo-availability-api-openapi.yml, openapi/apaleo-block-api-openapi.yml, openapi/apaleo-blockactions-api-openapi.yml,\n  openapi/apaleo-booking-api-openapi.yml, openapi/apaleo-finance-api-openapi.yml, openapi/apaleo-group-api-openapi.yml,\n  openapi/apaleo-groupactions-api-openapi.yml, openapi/apaleo-inventory-api-openapi.yml, openapi/apaleo-offer-api-openapi.yml,\n  openapi/apaleo-payment-account-api-openapi.yml, openapi/apaleo-paymentaccountactions-api-openapi.yml,\n  openapi/apaleo-rate-plan-api-openapi.yml, openapi/apaleo-reservation-api-openapi.yml, openapi/apaleo-reservationactions-api-openapi.yml,\n  openapi/apaleo-settings-api-openapi.yml, openapi/apaleo-types-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting\
  \ point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 124\n  by_action_class:\n    acting: 74\n    connected: 50\n  by_consequence:\n    physical: 19\n    write: 55\n    read: 50\n  human_in_the_loop_required: 0\noperations:\n- path: /booking/v0-nsfw/authorizations/by-link\n  method: post\n  operationId: BookingAuthorizationsBy-linkPost\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - admin\n    - authorizations.manage\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking/v0-nsfw/authorizations/by-terminal\n  method: post\n  operationId: BookingAuthorizationsBy-terminalPost\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: write\n    subject: required\n    scope:\n    - admin\n    - authorizations.manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking/v0-nsfw/authorizations/by-payment-account\n  method: post\n  operationId: BookingAuthorizationsBy-payment-accountPost\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - admin\n    - authorizations.manage\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking/v0-nsfw/authorizations/by-authorization\n  method: post\n  operationId: BookingAuthorizationsBy-authorizationPost\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    scope:\n    - admin\n    - authorizations.manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking/v0-nsfw/authorizations/{id}\n  method: get\n  operationId: BookingAuthorizationsByIdGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - admin\n    - authorizations.manage\n    - authorizations.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /booking/v0-nsfw/authorizations\n  method: get\n  operationId: BookingAuthorizationsGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - admin\n    - authorizations.manage\n    - authorizations.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /booking/v0-nsfw/authorization-actions/{authorizationId}/cancel\n\
  \  method: put\n  operationId: BookingAuthorization-actionsByAuthorizationIdCancelPut\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    - authorizations.manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking/v0-nsfw/authorization-actions/{authorizationId}/refresh\n  method: put\n  operationId: BookingAuthorization-actionsByAuthorizationIdRefreshPut\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    - authorizations.manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking/v0-nsfw/authorization-actions/{authorizationId}/commit\n  method: put\n \
  \ operationId: BookingAuthorization-actionsByAuthorizationIdCommitPut\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    - payments.admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking/v0-nsfw/authorization-actions/{authorizationId}/fail\n  method: put\n  operationId: BookingAuthorization-actionsByAuthorizationIdFailPut\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    - payments.admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking/v0-nsfw/authorization-actions/{authorizationId}/expire-payment-link\n  method: put\n  operationId: BookingAuthorization-actionsByAuthorizationIdExpire-payment-linkPut\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - admin\n    - authorizations.manage\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /availability/v1/units\n  method: get\n  operationId: AvailabilityGetUnits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /availability/v1/unit-groups\n  method: get\n  operationId: AvailabilityGetUnitGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /availability/v1/services\n  method: get\n  operationId: AvailabilityGetServices\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /booking/v0-nsfw/blocks\n  method: post\n  operationId: BookingBlocksPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    - blocks.create\n    - reservations.manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking/v0-nsfw/blocks\n  method: get\n  operationId: BookingBlocksGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - admin\n    - blocks.read\n    - reservations.manage\n    - reservations.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /booking/v0-nsfw/blocks/$count\n  method: get\n  operationId: BookingBlocks$countGet\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    scope:\n    - admin\n    - blocks.read\n    - reservations.manage\n    - reservations.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /booking/v0-nsfw/blocks/{id}\n  method: get\n  operationId: BookingBlocksByIdGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - admin\n    - blocks.read\n    - reservations.manage\n    - reservations.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /booking/v0-nsfw/blocks/{id}\n  method: delete\n  operationId: BookingBlocksByIdDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    - blocks.manage\n    - reservations.manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking/v0-nsfw/blocks/{id}\n\
  \  method: head\n  operationId: BookingBlocksByIdHead\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - admin\n    - blocks.read\n    - reservations.manage\n    - reservations.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /booking/v0-nsfw/blocks/{id}\n  method: patch\n  operationId: BookingBlocksByIdPatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    - blocks.manage\n    - reservations.manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking/v0-nsfw/blocks/{id}/offers\n  method: get\n  operationId: BookingBlocksByIdOffersGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - admin\n    - blocks.manage\n    - offers.read\n\
  \    - reservations.manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /booking/v0-nsfw/block-actions/{id}/confirm\n  method: put\n  operationId: BookingBlock-actionsByIdConfirmPut\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    - blocks.manage\n    - reservations.manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking/v0-nsfw/block-actions/{id}/set-to-optional\n  method: put\n  operationId: BookingBlock-actionsByIdSet-to-optionalPut\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    - blocks.manage\n    - reservations.manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /booking/v0-nsfw/block-actions/{id}/cutoff-optional\n  method: put\n  operationId: BookingBlock-actionsByIdCutoff-optionalPut\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    - blocks.manage\n    - reservations.manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking/v0-nsfw/block-actions/{id}/start-optional\n  method: put\n  operationId: BookingBlock-actionsByIdStart-optionalPut\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    - blocks.manage\n    - reservations.manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking/v0-nsfw/block-actions/{id}/release\n\
  \  method: put\n  operationId: BookingBlock-actionsByIdReleasePut\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    - blocks.manage\n    - reservations.manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking/v0-nsfw/block-actions/{id}/cancel\n  method: put\n  operationId: BookingBlock-actionsByIdCancelPut\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    - blocks.manage\n    - reservations.manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking/v0-nsfw/block-actions/{id}/wash\n  method: put\n  operationId: BookingBlock-actionsByIdWashPut\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    - blocks.manage\n    - reservations.manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking/v0-nsfw/block-actions/{id}/amend\n  method: put\n  operationId: BookingBlock-actionsByIdAmendPut\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    - blocks.manage\n    - reservations.manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking/v1/bookings\n  method: post\n  operationId: BookingCreateBooking\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking/v1/bookings\n  method: get\n  operationId: BookingGetBookings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /booking/v1/bookings/{id}\n  method: get\n  operationId: BookingGetBookingById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /booking/v1/bookings/{id}\n  method: patch\n  operationId: BookingPatchBooking\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking/v1/reservations\n\
  \  method: get\n  operationId: BookingGetReservations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /booking/v1/reservations/{id}\n  method: get\n  operationId: BookingGetReservationById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /booking/v1/reservation-actions/{id}/checkin\n  method: put\n  operationId: BookingCheckinReservation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking/v1/reservation-actions/{id}/checkout\n  method: put\n  operationId: BookingCheckoutReservation\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking/v1/blocks\n  method: post\n  operationId: BookingCreateBlock\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking/v1/blocks\n  method: get\n  operationId: BookingGetBlocks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /booking/v1/offers\n  method: get\n  operationId: BookingGetOffers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /finance/v1/folios\n  method: get\n  operationId: FinanceGetFolios\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /finance/v1/folios\n  method: post\n  operationId: FinanceCreateFolio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finance/v1/folios/{id}\n  method: get\n  operationId: FinanceGetFolioById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /finance/v1/folio-actions/{folioId}/charges\n  method: post\n  operationId: FinancePostCharge\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finance/v1/folios/{folioId}/payments\n  method: get\n  operationId: FinanceGetPayments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /finance/v1/folios/{folioId}/payments\n  method: post\n  operationId: FinanceCreatePayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finance/v1/invoices\n\
  \  method: get\n  operationId: FinanceGetInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /finance/v1/invoices\n  method: post\n  operationId: FinanceCreateInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking/v0-nsfw/groups\n  method: post\n  operationId: BookingGroupsPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    - groups.create\n    - reservations.manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /booking/v0-nsfw/groups\n  method: get\n  operationId: BookingGroupsGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - admin\n    - groups.read\n    - reservations.manage\n    - reservations.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /booking/v0-nsfw/groups/{id}\n  method: get\n  operationId: BookingGroupsByIdGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - admin\n    - groups.read\n    - reservations.manage\n    - reservations.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /booking/v0-nsfw/groups/{id}\n  method: patch\n  operationId: BookingGroupsByIdPatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    - groups.manage\n    - reservations.manage\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking/v0-nsfw/groups/{id}\n  method: delete\n  operationId: BookingGroupsByIdDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    - groups.manage\n    - reservations.manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking/v0-nsfw/groups/{id}\n  method: head\n  operationId: BookingGroupsByIdHead\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - admin\n    - groups.read\n    - reservations.manage\n    - reservations.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /booking/v0-nsfw/groups/$count\n  method: get\n  operationId: BookingGroups$countGet\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - admin\n    - groups.read\n    - reservations.manage\n    - reservations.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /booking/v0-nsfw/groups/{id}/reservations\n  method: post\n  operationId: BookingGroupsByIdReservationsPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    - groups.manage\n    - reservations.manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking/v0-nsfw/group-actions/{id}/set-commercial-status\n  method: put\n  operationId: BookingGroup-actionsByIdSet-commercial-statusPut\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - admin\n    - groups.manage\n  \
  \  - reservations.manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /inventory/v1/properties\n  method: get\n  operationId: InventoryGetProperties\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /inventory/v1/properties\n  method: post\n  operationId: InventoryCreateProperty\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /inventory/v1/properties/{id}\n  method: get\n  operationId: InventoryGetPropertyById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /inventory/v1/units\n  method: get\n  operationId: InventoryGetUnits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /inventory/v1/units\n  method: post\n  operationId: InventoryCreateUnit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /inventory/v1/unit-groups\n  method: get\n  operationId: InventoryGetUnitGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /inventory/v1/unit-groups\n  method: post\n  operationId: InventoryCreateUnitGroup\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking/v0-nsfw/offers\n  method: get\n  operationId: BookingOffersGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - admin\n    - offers.read\n    - reservations.manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /booking/v0-nsfw/rate-plan-offers\n  method: get\n  operationId: BookingRate-plan-offersGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - admin\n    - offers.read\n    - reservations.manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /booking/v0-nsfw/service-offers\n  method: get\n  operationId: BookingService-offersGet\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    scope:\n    - admin\n    - offers.read\n    - reservations.manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /booking/v0-nsfw/offer-index\n  method: get\n  operationId: BookingOffer-indexGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - admin\n    - offer-index.read\n    - offers.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /booking/v0-nsfw/offer-index-bulk\n  method: get\n  operationId: BookingOffer-index-bulkGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - admin\n    - offer-index.read\n    - offers.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /booking/v0-nsfw/payment-accounts/by-terminal\n  method: post\n  operationId: BookingPayment-accountsBy-terminalPost\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n\
  \    - admin\n    - payment-accounts.manage\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking/v0-nsfw/payment-accounts/by-link\n  method: post\n  operationId: BookingPayment-accountsBy-linkPost\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - admin\n    - payment-accounts.manage\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking/v0-nsfw/payment-accounts/by-authorization\n  method: post\n  operationId: BookingPayment-accountsBy-authorizationPost\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n   \
  \ subject: required\n    scope:\n    - admin\n    - payment-accounts.manage\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking/v0-nsfw/payment-accounts/by-stored-payment-method\n  method: post\n  operationId: BookingPayment-accountsBy-stored-payment-methodPost\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - admin\n    - payment-accounts.manage\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking/v0-nsfw/payment-accounts/{id}\n  method: get\n  operationId: BookingPayment-accountsByIdGet\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    scope:\n    - admin\n    - payment-accounts.manage\n    - payment-accounts.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /booking/v0-nsfw/payment-accounts\n  method: get\n  operationId: BookingPayment-accountsGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - admin\n    - payment-accounts.manage\n    - payment-accounts.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /booking/v0-nsfw/payment-accounts/by-pci-transaction-id-token\n  method: post\n  operationId: BookingPayment-accountsBy-pci-transaction-id-tokenPost\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - captcha-protection\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /booking/v0-nsfw/payment-accounts/by-pci-credit-card-token\n  method: post\n  operationId: BookingPayment-accountsBy-pci-credit-card-tokenPost\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - admin\n    - payment-accounts.manage\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking/v0-nsfw/payment-account-actions/{paymentAccountId}/commit\n  method: put\n  operationId: BookingPayment-account-actionsByPaymentAccountIdCommitPut\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - admin\n    - payments.admin\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking/v0-nsfw/payment-account-actions/{paymentAccountId}/set-details\n  method: put\n  operationId: BookingPayment-account-actionsByPaymentAccountIdSet-detailsPut\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - admin\n    - payments.admin\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking/v0-nsfw/payment-account-actions/{paymentAccountId}/fail\n  method: put\n  operationId: BookingPayment-account-actionsByPaymentAccountIdFailPut\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - admin\n    - payments.admin\n \
  \   audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking/v0-nsfw/payment-account-actions/{paymentAccountId}/cancel\n  method: put\n  operationId: BookingPayment-account-actionsByPaymentAccountIdCancelPut\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - admin\n    - payment-accounts.manage\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking/v0-nsfw/payment-account-actions/{paymentAccountId}/expire-payment-link\n  method: put\n  operationId: BookingPayment-account-actionsByPaymentAccountIdExpire-payment-linkPut\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - admin\n    - payment-accounts.manage\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rateplan/v1/rate-plans\n  method: get\n  operationId: RateplanGetRatePlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rateplan/v1/rate-plans\n  method: post\n  operationId: RateplanCreateRatePlan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (46 KB\
  \ total) ---\n# Full source: https://artifacts.apis.io/apaleo/agentic-access/apaleo-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/apaleo/agentic-access/apaleo-agentic-access.yml
summary_line: 124 operations · 74 acting
tags:
- Hospitality
- PMS
- Property Management
- Hotels
- API-First
---
