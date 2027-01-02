---
acting_count: 32
action_class_counts:
  acting: 32
  connected: 31
api_specs:
- filename: fullclass-io-bookings-api-openapi.yml
  format: yaml
  label: FullClass Bookings API
  slug: fullclass-io-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-bookings-api-openapi.yml
- filename: fullclass-io-configuration-api-openapi.yml
  format: yaml
  label: FullClass Configuration API
  slug: fullclass-io-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-configuration-api-openapi.yml
- filename: fullclass-io-courses-api-openapi.yml
  format: yaml
  label: FullClass Courses API
  slug: fullclass-io-courses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-courses-api-openapi.yml
- filename: fullclass-io-customers-api-openapi.yml
  format: yaml
  label: FullClass Customers API
  slug: fullclass-io-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-customers-api-openapi.yml
- filename: fullclass-io-diagnostics-api-openapi.yml
  format: yaml
  label: FullClass Diagnostics API
  slug: fullclass-io-diagnostics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-diagnostics-api-openapi.yml
- filename: fullclass-io-events-api-openapi.yml
  format: yaml
  label: FullClass Events API
  slug: fullclass-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-events-api-openapi.yml
- filename: fullclass-io-gift-cards-api-openapi.yml
  format: yaml
  label: FullClass Gift Cards API
  slug: fullclass-io-gift-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-gift-cards-api-openapi.yml
- filename: fullclass-io-memberships-api-openapi.yml
  format: yaml
  label: FullClass Memberships API
  slug: fullclass-io-memberships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-memberships-api-openapi.yml
- filename: fullclass-io-promo-codes-api-openapi.yml
  format: yaml
  label: FullClass Promo Codes API
  slug: fullclass-io-promo-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-promo-codes-api-openapi.yml
- filename: fullclass-io-referrals-api-openapi.yml
  format: yaml
  label: FullClass Referrals API
  slug: fullclass-io-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-referrals-api-openapi.yml
- filename: fullclass-io-waitlists-api-openapi.yml
  format: yaml
  label: FullClass Waitlists API
  slug: fullclass-io-waitlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-waitlists-api-openapi.yml
- filename: fullclass-io-webhooks-api-openapi.yml
  format: yaml
  label: FullClass Webhooks API
  slug: fullclass-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-webhooks-api-openapi.yml
consequence_counts:
  physical: 11
  read: 31
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: FullClass Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /bookings/ideal/return
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /courses/ideal/return
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /courses/{id}/checkout-attempt
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /events/{id}/checkout-attempt
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /events/{id}/hold
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /events/{id}/hold/{holdId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /events/{id}/hold/{holdId}/extend
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /giftcards/ideal/return
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /memberships/purchase
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /memberships/verify/confirm
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /memberships/verify/link
operation_count: 63
overview: 'FullClass exposes 63 API operations that an AI agent could call, of which 32 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 31 read, 21 write, and 11 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FullClass
provider_slug: fullclass-io
slug: fullclass-io-agentic-access
source_filename: fullclass-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/fullclass-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 63\n  by_action_class:\n    connected: 31\n    acting: 32\n  by_consequence:\n    read: 31\n    write: 21\n    physical: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /events\n  method: get\n  operationId: listEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - events:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /categories\n  method: get\n  operationId: listCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - events:read\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /instructors\n  method: get\n  operationId: listInstructors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - events:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /appointments\n  method: get\n  operationId: listAppointmentClasses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - events:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /appointments/{classId}/slots\n  method: get\n  operationId: listAppointmentSlots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - events:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /appointments/{classId}/hold\n  method: post\n  operationId: holdAppointment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    -\
  \ bookings:write\n    - events:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tenant/config\n  method: get\n  operationId: getTenantConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - events:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prefill\n  method: post\n  operationId: exchangePrefillToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - events:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /address/suggest\n  method: post\n  operationId: suggestVisitAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n   \
  \ subject: required\n    scope:\n    - events:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /address/resolve\n  method: post\n  operationId: resolveVisitAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - events:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /events/{id}\n  method: get\n  operationId: getEvent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - events:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events/{id}/waivers\n  method: get\n  operationId: getEventWaivers\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    scope:\n    - events:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events/{id}/waivers/on-file\n  method: post\n  operationId: checkEventWaiversOnFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - bookings:write\n    - events:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /events/{id}/approval\n  method: post\n  operationId: checkEventApproval\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - bookings:write\n    - events:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /events/{id}/terms\n  method: get\n  operationId:\
  \ getEventTerms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - events:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events/{id}/addons\n  method: get\n  operationId: getEventAddons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - events:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events/{id}/hold\n  method: post\n  operationId: acquireSeatHold\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - bookings:write\n    - events:read\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /events/{id}/hold/{holdId}/extend\n  method: post\n  operationId: extendSeatHold\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - bookings:write\n    - events:read\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /events/{id}/hold/{holdId}\n  method: delete\n  operationId: releaseSeatHold\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - bookings:write\n    - events:read\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /events/{id}/waitlist\n  method: post\n  operationId: joinEventWaitlist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    scope:\n    - bookings:write\n    - events:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /events/{id}/checkout-attempt\n  method: post\n  operationId: recordEventCheckoutAttempt\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - bookings:write\n    - events:read\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /courses\n  method: get\n  operationId: listCourses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - events:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /courses/{id}\n  method:\
  \ get\n  operationId: getCourse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - events:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /courses/{id}/waivers\n  method: get\n  operationId: getCourseWaivers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - events:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /courses/{id}/terms\n  method: get\n  operationId: getCourseTerms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - events:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /courses/{id}/quote\n  method: post\n  operationId: quoteCourse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - bookings:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /courses/{id}/approval\n  method: post\n  operationId: checkCourseApproval\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - bookings:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /courses/{id}/checkout-attempt\n  method: post\n  operationId: recordCourseCheckoutAttempt\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - bookings:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /courses/{id}/bookings\n  method: post\n\
  \  operationId: createCourseBooking\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - bookings:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /courses/ideal/return\n  method: post\n  operationId: settleCourseIdealPurchase\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - bookings:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /courses/{id}/waitlist\n  method: post\n  operationId: joinCourseWaitlist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - bookings:write\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /course-purchases/{id}\n  method: get\n  operationId: getCoursePurchase\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - bookings:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /course-purchases\n  method: get\n  operationId: listCoursePurchases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - bookings:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bookings\n  method: get\n  operationId: listBookings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - bookings:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bookings\n  method: post\n  operationId: createBooking\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - bookings:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bookings/ideal/return\n  method: post\n  operationId: settleBookingIdealPurchase\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - bookings:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bookings/{id}\n  method: get\n  operationId: getBooking\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - bookings:read\n    token:\n      max-ttl: 3600\n  \
  \  audit: none\n- path: /bookings/{id}/cancel\n  method: post\n  operationId: cancelBooking\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - bookings:cancel\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /giftcards\n  method: post\n  operationId: createGiftCard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - giftcards:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /giftcards/ideal/return\n  method: post\n  operationId: settleGiftCardIdealPurchase\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - giftcards:write\n\
  \    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /giftcards/pricing\n  method: get\n  operationId: getGiftCardPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - bookings:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /giftcards/passes/{id}\n  method: get\n  operationId: getClassPassProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - bookings:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /giftcards/{code}\n  method: get\n  operationId: getGiftCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - giftcards:read\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /giftcards/by-id/{id}\n  method: get\n  operationId: getGiftCardById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - giftcards:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /giftcards/{code}/validate\n  method: get\n  operationId: validateGiftCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - bookings:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /memberships/plans\n  method: get\n  operationId: listMembershipPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - events:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /memberships/purchase\n  method: post\n  operationId: purchaseMembership\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - bookings:write\n\
  \    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /memberships/verify/start\n  method: post\n  operationId: startMembershipVerify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - bookings:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /memberships/verify/confirm\n  method: post\n  operationId: confirmMembershipVerify\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - bookings:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /memberships/verify/link\n  method: post\n  operationId: confirmMembershipLink\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - bookings:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /memberships/verify/device\n  method: post\n  operationId: resumeMembershipDevice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - bookings:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /memberships/cover\n  method: post\n  operationId:\
  \ coverMembership\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - bookings:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /promocodes/{code}\n  method: get\n  operationId: validatePromoCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - bookings:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /referrals/link/{token}\n  method: get\n  operationId: validateReferralLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - bookings:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers\n  method: get\n  operationId: listCustomers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    scope:\n    - customers:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers\n  method: post\n  operationId: registerCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - customers:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers/{id}\n  method: get\n  operationId: getCustomer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - customers:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /waitlist-offers\n  method: get\n  operationId: listWaitlistOffers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - waitlist:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n\
  \  method: get\n  operationId: listWebhookSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - webhooks:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: post\n  operationId: createWebhookSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - webhooks:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/events\n  method: get\n  operationId: listWebhookEventTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - webhooks:manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{id}\n  method: delete\n  operationId: deleteWebhookSubscription\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    scope:\n    - webhooks:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /client-error\n  method: post\n  operationId: reportClientError\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/fullclass-io/agentic-access/fullclass-io-agentic-access.yml
summary_line: 63 operations · 32 acting
tags:
- Company
- Booking
- Scheduling
- Classes
- Studio
- Event
- Payments
- Gift Cards
- Membership
- MCP
- Webhook
---
