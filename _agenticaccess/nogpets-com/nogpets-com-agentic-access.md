---
acting_count: 32
action_class_counts:
  acting: 32
  connected: 23
api_specs:
- filename: nogpets-com-account-api-openapi.yml
  format: yaml
  label: NogPets Account API
  slug: nogpets-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nogpets-com/openapi/nogpets-com-account-api-openapi.yml
- filename: nogpets-com-booking-api-openapi.yml
  format: yaml
  label: NogPets Booking API
  slug: nogpets-com-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nogpets-com/openapi/nogpets-com-booking-api-openapi.yml
- filename: nogpets-com-business-api-openapi.yml
  format: yaml
  label: NogPets Business API
  slug: nogpets-com-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nogpets-com/openapi/nogpets-com-business-api-openapi.yml
- filename: nogpets-com-directory-api-openapi.yml
  format: yaml
  label: NogPets Directory API
  slug: nogpets-com-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nogpets-com/openapi/nogpets-com-directory-api-openapi.yml
- filename: nogpets-com-run-api-openapi.yml
  format: yaml
  label: NogPets Run API
  slug: nogpets-com-run-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nogpets-com/openapi/nogpets-com-run-api-openapi.yml
- filename: nogpets-com-services-api-openapi.yml
  format: yaml
  label: NogPets Services API
  slug: nogpets-com-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nogpets-com/openapi/nogpets-com-services-api-openapi.yml
- filename: nogpets-com-shop-api-openapi.yml
  format: yaml
  label: NogPets Shop API
  slug: nogpets-com-shop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nogpets-com/openapi/nogpets-com-shop-api-openapi.yml
consequence_counts:
  physical: 5
  read: 23
  safety-critical: 1
  write: 26
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: NogPets Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/business/resources/{resourceId}/pause
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/bookings/{bookingId}/pay
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/business/bookings/{bookingId}/payment-link
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/business/invoices
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/orders/quote
operation_count: 55
overview: 'NogPets exposes 55 API operations that an AI agent could call, of which 32 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read, 26 write, 5 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: NogPets
provider_slug: nogpets-com
slug: nogpets-com-agentic-access
source_filename: nogpets-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/nogpets-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 55\n  by_action_class:\n    connected: 23\n    acting: 32\n  by_consequence:\n    read: 23\n    write: 26\n    physical: 5\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/services\n  method: get\n  operationId: listServices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/coverage\n  method: get\n  operationId: checkCoverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/quote\n  method: post\n  operationId: getQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/availability\n  method: post\n  operationId: findTimes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me\n  method: get\n  operationId: myProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - profile\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pets\n  method: get\n  operationId: listPets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - pets\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pets\n  method: post\n  operationId: addPet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    scope:\n    - pets\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/addresses\n  method: get\n  operationId: listAddresses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - addresses\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/addresses\n  method: post\n  operationId: addAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - addresses\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookings\n  method: get\n  operationId: listBookings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    scope:\n    - bookings:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bookings\n  method: post\n  operationId: book\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - bookings:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookings/{bookingId}\n  method: get\n  operationId: getBooking\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - bookings:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bookings/{bookingId}/times\n  method: post\n  operationId: rescheduleTimes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - bookings:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookings/{bookingId}/reschedule\n  method: post\n  operationId: rescheduleBooking\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - bookings:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookings/{bookingId}/cancel\n  method: post\n  operationId: cancelBooking\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - bookings:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookings/{bookingId}/pay\n  method: post\n  operationId: payBooking\n  x-agentic-access:\n  \
  \  action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - bookings:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/products\n  method: get\n  operationId: browseShop\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orders/quote\n  method: post\n  operationId: quoteOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orders\n  method: post\n  operationId:\
  \ buy\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - orders:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/directory\n  method: get\n  operationId: findPetBusinesses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signup-drafts\n  method: post\n  operationId: prepareBusinessSignup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/business/applications\n  method: get\n  operationId:\
  \ getSignupStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - business:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/business/applications\n  method: post\n  operationId: startBusinessSignup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - business:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/business/applications/{applicationId}/services\n  method: post\n  operationId: addBusinessServices\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - business:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/business/applications/{applicationId}/area\n  method: post\n  operationId: setServiceArea\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - business:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/business/applications/{applicationId}/resources\n  method: post\n  operationId: addResources\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - business:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/business/applications/{applicationId}/hours\n  method: post\n  operationId: setOperatingHours\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    scope:\n    - business:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/business/applications/{applicationId}/staff\n  method: post\n  operationId: inviteStaff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - business:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/business/applications/{applicationId}/payfast\n  method: post\n  operationId: connectPayfast\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - business:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/business/applications/{applicationId}/submit\n  method: post\n  operationId: submitBusinessForReview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - business:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/business/overview\n  method: get\n  operationId: businessOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - business:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/business/bookings\n  method: get\n  operationId: listBusinessBookings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - business:manage\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/business/bookings\n  method: post\n  operationId: createBookingForClient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - business:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/business/day-plan\n  method: get\n  operationId: getDayPlan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - business:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/business/next-booking\n  method: get\n  operationId: nextBooking\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - business:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/business/services\n  method: get\n  operationId:\
  \ listBusinessServices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - business:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/business/times\n  method: post\n  operationId: findBusinessTimes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - business:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/business/clients\n  method: get\n  operationId: findClient\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - business:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/business/clients/{clientId}\n  method: get\n  operationId: getClient\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - business:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/business/clients/{clientId}/notes\n\
  \  method: post\n  operationId: addClientNote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - business:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/business/earnings\n  method: get\n  operationId: earningsSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - business:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/business/payouts\n  method: get\n  operationId: listPayouts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - business:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/business/unpaid\n  method: get\n  operationId: listUnpaidBookings\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    scope:\n    - business:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/business/prices\n  method: post\n  operationId: updatePrices\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - business:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/business/hours\n  method: post\n  operationId: setBusinessHours\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - business:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/business/time-off\n  method: post\n  operationId: addTimeOff\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - business:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/business/time-off/{timeOffId}/remove\n  method: post\n  operationId: removeTimeOff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - business:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/business/area\n  method: post\n  operationId: updateServiceArea\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - business:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/business/resources/{resourceId}/pause\n  method: post\n  operationId: pauseResource\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - business:manage\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/business/resources/{resourceId}/resume\n  method: post\n  operationId: resumeResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - business:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/business/bookings/{bookingId}/repeat\n \
  \ method: post\n  operationId: bookRepeat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - business:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/business/bookings/{bookingId}/payment-link\n  method: post\n  operationId: sendPaymentLink\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - business:manage\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/business/invoices\n  method: post\n  operationId: createInvoiceLink\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n\
  \    scope:\n    - business:manage\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/business/bookings/{bookingId}/reschedule\n  method: post\n  operationId: rescheduleBusinessBooking\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - business:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/business/bookings/{bookingId}/cancel\n  method: post\n  operationId: cancelBusinessBooking\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - business:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n  \
  \    human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/nogpets-com/agentic-access/nogpets-com-agentic-access.yml
summary_line: 55 operations · 32 acting · 1 human-in-the-loop
tags:
- Grooming
- Dog Walks
- Pet Sitting
- Pet Services
- WhatsApp Booking
- South Africa
---
