---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 20
api_specs:
- filename: fleetwire-account-api-openapi.yml
  format: yaml
  label: Fleetwire Account API
  slug: fleetwire-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetwire/openapi/fleetwire-account-api-openapi.yml
- filename: fleetwire-bookings-api-openapi.yml
  format: yaml
  label: Fleetwire Bookings API
  slug: fleetwire-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetwire/openapi/fleetwire-bookings-api-openapi.yml
- filename: fleetwire-catalog-api-openapi.yml
  format: yaml
  label: Fleetwire Catalog API
  slug: fleetwire-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetwire/openapi/fleetwire-catalog-api-openapi.yml
- filename: fleetwire-customers-api-openapi.yml
  format: yaml
  label: Fleetwire Customers API
  slug: fleetwire-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetwire/openapi/fleetwire-customers-api-openapi.yml
- filename: fleetwire-listings-api-openapi.yml
  format: yaml
  label: Fleetwire Listings API
  slug: fleetwire-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetwire/openapi/fleetwire-listings-api-openapi.yml
- filename: fleetwire-partner-api-charges-api-openapi.yml
  format: yaml
  label: 'Fleetwire Partner API: Charges API'
  slug: fleetwire-partner-api-charges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetwire/openapi/fleetwire-partner-api-charges-api-openapi.yml
- filename: fleetwire-partner-api-companies-api-openapi.yml
  format: yaml
  label: 'Fleetwire Partner API: Companies API'
  slug: fleetwire-partner-api-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetwire/openapi/fleetwire-partner-api-companies-api-openapi.yml
- filename: fleetwire-partner-api-vehicles-and-rentals-api-openapi.yml
  format: yaml
  label: 'Fleetwire Partner API: Vehicles and rentals API'
  slug: fleetwire-partner-api-vehicles-and-rentals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetwire/openapi/fleetwire-partner-api-vehicles-and-rentals-api-openapi.yml
- filename: fleetwire-partnerapicharges-api-openapi.yml
  format: yaml
  label: Fleetwire Partner API Charges API
  slug: fleetwire-partnerapicharges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetwire/openapi/fleetwire-partnerapicharges-api-openapi.yml
- filename: fleetwire-partnerapicompanies-api-openapi.yml
  format: yaml
  label: Fleetwire Partner API Companies API
  slug: fleetwire-partnerapicompanies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetwire/openapi/fleetwire-partnerapicompanies-api-openapi.yml
- filename: fleetwire-partnerapivehiclesandrentals-api-openapi.yml
  format: yaml
  label: Fleetwire Partner API Vehicles And Rentals API
  slug: fleetwire-partnerapivehiclesandrentals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetwire/openapi/fleetwire-partnerapivehiclesandrentals-api-openapi.yml
- filename: fleetwire-quotes-api-openapi.yml
  format: yaml
  label: Fleetwire Quotes API
  slug: fleetwire-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetwire/openapi/fleetwire-quotes-api-openapi.yml
- filename: fleetwire-webhooks-api-openapi.yml
  format: yaml
  label: Fleetwire Webhooks API
  slug: fleetwire-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetwire/openapi/fleetwire-webhooks-api-openapi.yml
consequence_counts:
  physical: 4
  read: 20
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Fleetwire Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /partners/v1/companies/{company_id}/charges
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /partners/v1/companies/{company_id}/charges/{external_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/bookings/{b_id}/charges
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v2/bookings/{b_id}/charges/{charge_id}
operation_count: 36
overview: 'Fleetwire exposes 36 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read, 12 write, and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Fleetwire
provider_slug: fleetwire
slug: fleetwire-agentic-access
source_filename: fleetwire-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: generated\nsource: openapi/fleetwire-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 36\n  by_action_class:\n    connected: 20\n    acting: 16\n  by_consequence:\n    read: 20\n    write: 12\n    physical: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v2/me\n  method: get\n  operationId: account_getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/company/{company}\n  method: get\n  operationId: account_getCompanyCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/listings\n\
  \  method: get\n  operationId: listings_getListings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/listings/{l_id}\n  method: get\n  operationId: listings_getListingsLId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/listings/availability\n  method: get\n  operationId: listings_getListingsAvailability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/listings/{l_id}/daily-pricing\n  method: get\n  operationId: listings_getListingsLIdDailyPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/listings/{l_id}/daily-pricing\n  method: put\n  operationId:\
  \ listings_putListingsLIdDailyPricing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/listings/{l_id}/daily-pricing\n  method: delete\n  operationId: listings_deleteListingsLIdDailyPricing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/listings/{l_id}/unavailability\n  method: post\n  operationId: listings_postListingsLIdUnavailability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/listings/{l_id}/unavailability/{b_id}\n  method: put\n  operationId: listings_putListingsLIdUnavailabilityBId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/listings/{l_id}/unavailability/{b_id}\n  method: delete\n  operationId: listings_deleteListingsLIdUnavailabilityBId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/customers\n  method: get\n  operationId: customers_getCustomers\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/customers\n  method: post\n  operationId: customers_postCustomers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/customers/{id}\n  method: get\n  operationId: customers_getCustomersId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/customers/{id}\n  method: put\n  operationId: customers_putCustomersId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n  \
  \    - abnormal\n      - high-value\n    audit: required\n- path: /v2/quote\n  method: post\n  operationId: quotes_postQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/bookings\n  method: get\n  operationId: bookings_getBookings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/bookings/{b_id}/status\n  method: put\n  operationId: bookings_putBookingsBIdStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v2/bookings/{b_id}/charges\n  method: get\n  operationId: bookings_getBookingsBIdCharges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/bookings/{b_id}/charges\n  method: post\n  operationId: bookings_postBookingsBIdCharges\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/bookings/{b_id}/charges/{charge_id}\n  method: delete\n  operationId: bookings_deleteBookingsBIdChargesChargeId\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n \
  \   escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/webhooks/events\n  method: get\n  operationId: webhooks_getWebhooksEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/webhooks\n  method: get\n  operationId: webhooks_getWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/webhooks\n  method: post\n  operationId: webhooks_postWebhooks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/webhooks/{id}\n  method: get\n  operationId: webhooks_getWebhooksId\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/webhooks/{id}\n  method: put\n  operationId: webhooks_putWebhooksId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/webhooks/{id}\n  method: delete\n  operationId: webhooks_deleteWebhooksId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/webhooks/{id}/deliveries\n  method: get\n  operationId: webhooks_getWebhooksIdDeliveries\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/extras\n  method: get\n  operationId: catalog_getExtras\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coupons\n  method: get\n  operationId: catalog_getCoupons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partners/v1/companies\n  method: get\n  operationId: partnerApiCompanies_partnerListCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partners/v1/companies/{company_id}/vehicles\n  method: get\n  operationId: partnerApiVehiclesAndRentals_partnerListVehicles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partners/v1/companies/{company_id}/rentals\n  method: get\n  operationId: partnerApiVehiclesAndRentals_partnerFindRental\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partners/v1/companies/{company_id}/charges\n  method: post\n  operationId: partnerApiCharges_partnerSendCharge\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partners/v1/companies/{company_id}/charges/{external_id}\n  method: get\n  operationId: partnerApiCharges_partnerGetCharge\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partners/v1/companies/{company_id}/charges/{external_id}\n  method: patch\n  operationId: partnerApiCharges_partnerUpdateCharge\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/fleetwire/agentic-access/fleetwire-agentic-access.yml
summary_line: 36 operations · 16 acting
tags:
- Company
- Booking
- Rentals
- Fleet Management
- Software-as-a-Service
---
