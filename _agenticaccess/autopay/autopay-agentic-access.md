---
acting_count: 15
action_class_counts:
  acting: 15
  connected: 15
api_specs:
- filename: autopay-accounting-api-openapi.yml
  format: yaml
  label: Autopay Accounting API
  slug: autopay-accounting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autopay/openapi/autopay-accounting-api-openapi.yml
- filename: autopay-booking-api-openapi.yml
  format: yaml
  label: Autopay Booking API
  slug: autopay-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autopay/openapi/autopay-booking-api-openapi.yml
- filename: autopay-customer-club-api-openapi.yml
  format: yaml
  label: Autopay Customer Club API
  slug: autopay-customer-club-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autopay/openapi/autopay-customer-club-api-openapi.yml
- filename: autopay-fleet-api-openapi.yml
  format: yaml
  label: Autopay Fleet API
  slug: autopay-fleet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autopay/openapi/autopay-fleet-api-openapi.yml
- filename: autopay-parking-api-openapi.yml
  format: yaml
  label: Autopay Parking API
  slug: autopay-parking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autopay/openapi/autopay-parking-api-openapi.yml
- filename: autopay-payment-api-openapi.yml
  format: yaml
  label: Autopay Payment API
  slug: autopay-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autopay/openapi/autopay-payment-api-openapi.yml
- filename: autopay-permit-api-openapi.yml
  format: yaml
  label: Autopay Permit API
  slug: autopay-permit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autopay/openapi/autopay-permit-api-openapi.yml
- filename: autopay-statistics-api-openapi.yml
  format: yaml
  label: Autopay Statistics API
  slug: autopay-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autopay/openapi/autopay-statistics-api-openapi.yml
- filename: autopay-status-api-openapi.yml
  format: yaml
  label: Autopay Status API
  slug: autopay-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autopay/openapi/autopay-status-api-openapi.yml
- filename: autopay-vehicle-api-openapi.yml
  format: yaml
  label: Autopay Vehicle API
  slug: autopay-vehicle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autopay/openapi/autopay-vehicle-api-openapi.yml
consequence_counts:
  physical: 1
  read: 15
  safety-critical: 3
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: Autopay Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /fleet/v2/vehicles/disable_payments
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /payment/v1/manual_stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /permit/v3/end_user_permit/{permit_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment/v1/connect_parking
operation_count: 30
overview: 'Autopay exposes 30 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read, 11 write, 1 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Autopay
provider_slug: autopay
slug: autopay-agentic-access
source_filename: autopay-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/autopay-accounting-api-openapi.yml, openapi/autopay-booking-api-openapi.yml,\n  openapi/autopay-customer-club-api-openapi.yml, openapi/autopay-fleet-api-openapi.yml, openapi/autopay-parking-api-openapi.yml,\n  openapi/autopay-payment-api-openapi.yml, openapi/autopay-permit-api-openapi.yml, openapi/autopay-statistics-api-openapi.yml,\n  openapi/autopay-status-api-openapi.yml, openapi/autopay-vehicle-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 30\n  by_action_class:\n    connected: 15\n    acting: 15\n  by_consequence:\n    read: 15\n    write: 11\n    safety-critical: 3\n    physical: 1\n  human_in_the_loop_required: 3\noperations:\n- path: /accounting/v1/invoices\n\
  \  method: get\n  operationId: getAccountingV1Invoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /booking/v3/permit_definitions\n  method: get\n  operationId: getBookingV3PermitDefinitions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - permit_booking\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /booking/v3/availability\n  method: get\n  operationId: getBookingV3Availability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - permit_booking\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /booking/v3/{id}/status\n  method: get\n  operationId: getBookingV3ByIdStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - permit_booking\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /booking/v3/\n  method: post\n  operationId: postBookingV3\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - permit_booking\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking/v3/{id}\n  method: put\n  operationId: putBookingV3ById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - permit_booking\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /booking/v3/{id}\n  method: delete\n  operationId: deleteBookingV3ById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - permit_booking\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer_club/v2/join\n  method: post\n  operationId: postCustomerClubV2Join\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - customer_club\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customer_club/v2/status/{registrationId}\n  method: get\n  operationId: getCustomerClubV2StatusByRegistrationId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - customer_club\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer_club/v2/leave/{registration_id}\n  method: delete\n  operationId: deleteCustomerClubV2LeaveByRegistrationId\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - customer_club\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fleet/v2/vehicles\n  method: get\n  operationId: getFleetV2Vehicles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fleet/v2/vehicles\n  method: post\n  operationId: postFleetV2Vehicles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fleet/v2/vehicles\n  method: delete\n  operationId: deleteFleetV2Vehicles\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fleet/v2/vehicles/detach\n  method: post\n  operationId: postFleetV2VehiclesDetach\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fleet/v2/services\n  method: get\n  operationId: getFleetV2Services\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fleet/v2/services/by_updated_at\n  method: get\n  operationId: getFleetV2ServicesByUpdatedAt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fleet/v2/vehicles/services\n  method: get\n  operationId: getFleetV2VehiclesServices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fleet/v2/vehicles/disable_payments\n  method: post\n  operationId: postFleetV2VehiclesDisablePayments\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /parking/product/{parkingSessionId}\n  method: put\n  operationId: putParkingProductByParkingSessionId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment/v1/connect_parking\n  method: post\n  operationId: postPaymentV1ConnectParking\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment/v1/manual_stop\n  method: post\n  operationId: postPaymentV1ManualStop\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /permit/v3/tenant_permit_allocations\n\
  \  method: get\n  operationId: getPermitV3TenantPermitAllocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /permit/v3/tenant_issued_permits\n  method: get\n  operationId: getPermitV3TenantIssuedPermits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /permit/v3/end_user_permit\n  method: post\n  operationId: postPermitV3EndUserPermit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /permit/v3/end_user_permit/{permit_id}\n  method: put\n  operationId: putPermitV3EndUserPermitByPermitId\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /permit/v3/end_user_permit/{permit_id}\n  method: delete\n  operationId: deletePermitV3EndUserPermitByPermitId\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /statistics/v1/parking\n  method: get\n  operationId: getStatisticsV1Parking\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status/v1/zone/{zone_code}\n  method: get\n  operationId: getStatusV1ZoneByZoneCode\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - zone_status\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status/v1/zone_details/{zone_code}\n  method: get\n  operationId: getStatusV1ZoneDetailsByZoneCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - zone_status\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vehicle/v1/permit\n  method: get\n  operationId: getVehicleV1Permit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/autopay/agentic-access/autopay-agentic-access.yml
summary_line: 30 operations · 15 acting · 3 human-in-the-loop
tags:
- Parking
- Parking Payments
- Fleet Management
- Permits
- Parking Operators
- Norway
---
