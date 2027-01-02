---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 17
api_specs:
- filename: getlabs-appointment-api-openapi.yml
  format: yaml
  label: Getlabs Appointment API
  slug: getlabs-appointment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlabs/openapi/getlabs-appointment-api-openapi.yml
- filename: getlabs-appointment-group-api-openapi.yml
  format: yaml
  label: Getlabs Appointment Group API
  slug: getlabs-appointment-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlabs/openapi/getlabs-appointment-group-api-openapi.yml
- filename: getlabs-appointment-requests-api-openapi.yml
  format: yaml
  label: Getlabs Appointment Requests API
  slug: getlabs-appointment-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlabs/openapi/getlabs-appointment-requests-api-openapi.yml
- filename: getlabs-availability-api-openapi.yml
  format: yaml
  label: Getlabs Availability API
  slug: getlabs-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlabs/openapi/getlabs-availability-api-openapi.yml
- filename: getlabs-cancellation-reasons-api-openapi.yml
  format: yaml
  label: Getlabs Cancellation Reasons API
  slug: getlabs-cancellation-reasons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlabs/openapi/getlabs-cancellation-reasons-api-openapi.yml
- filename: getlabs-file-api-openapi.yml
  format: yaml
  label: Getlabs File API
  slug: getlabs-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlabs/openapi/getlabs-file-api-openapi.yml
- filename: getlabs-investigation-api-openapi.yml
  format: yaml
  label: Getlabs Investigation API
  slug: getlabs-investigation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlabs/openapi/getlabs-investigation-api-openapi.yml
- filename: getlabs-lab-order-details-api-openapi.yml
  format: yaml
  label: Getlabs Lab Order Details API
  slug: getlabs-lab-order-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlabs/openapi/getlabs-lab-order-details-api-openapi.yml
- filename: getlabs-oauth-api-openapi.yml
  format: yaml
  label: Getlabs OAuth API
  slug: getlabs-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlabs/openapi/getlabs-oauth-api-openapi.yml
- filename: getlabs-patient-api-openapi.yml
  format: yaml
  label: Getlabs Patient API
  slug: getlabs-patient-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlabs/openapi/getlabs-patient-api-openapi.yml
- filename: getlabs-payment-api-openapi.yml
  format: yaml
  label: Getlabs Payment API
  slug: getlabs-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlabs/openapi/getlabs-payment-api-openapi.yml
- filename: getlabs-product-api-openapi.yml
  format: yaml
  label: Getlabs Product API
  slug: getlabs-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlabs/openapi/getlabs-product-api-openapi.yml
- filename: getlabs-service-area-api-openapi.yml
  format: yaml
  label: Getlabs Service Area API
  slug: getlabs-service-area-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getlabs/openapi/getlabs-service-area-api-openapi.yml
consequence_counts:
  physical: 3
  read: 17
  write: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Getlabs Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/appointment/{appointmentId}/lab-order-details
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v2/appointment/{appointmentId}/lab-order-details/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/payment/setup
operation_count: 38
overview: 'Getlabs exposes 38 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read, 18 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Getlabs
provider_slug: getlabs
slug: getlabs-agentic-access
source_filename: getlabs-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: generated\nsource: openapi/getlabs-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 38\n  by_action_class:\n    acting: 21\n    connected: 17\n  by_consequence:\n    write: 18\n    read: 17\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v2/oauth/token\n  method: post\n  operationId: Oauth_Token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/availability\n  method: get\n  operationId: Availability_List\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/appointment\n  method: get\n  operationId: Appointment_List\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/appointment\n  method: post\n  operationId: Appointment_Create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/appointment/{id}\n  method: get\n  operationId: Appointment_Read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/appointment/{id}\n  method: patch\n  operationId: Appointment_Update\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/appointment/{id}/rebook\n  method: patch\n  operationId: Appointment_Rebook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/appointment/{id}/redraw\n  method: post\n  operationId: Appointment_Redraw\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/appointment/{id}/cancel\n\
  \  method: patch\n  operationId: Appointment_Cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/appointment/{id}/collected-data\n  method: get\n  operationId: Appointment_ReadCollectedData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/appointment/{id}/reschedules\n  method: get\n  operationId: Appointment_ReadReschedules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/appointment/external-id/{id}\n  method: get\n  operationId: Appointment_ReadByExternalId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/appointment/{id}/products\n  method: patch\n  operationId: Appointment_UpdateProducts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/appointment-group/{id}\n  method: get\n  operationId: AppointmentGroup_Read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/appointment-group/{id}\n  method: patch\n  operationId: AppointmentGroup_AddAppointments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v2/appointment-group\n  method: post\n  operationId: AppointmentGroup_Book\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/appointment-group/{id}/cancel\n  method: patch\n  operationId: AppointmentGroup_CancelGroupAppointments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/appointment-group/{id}/rebook\n  method: patch\n  operationId: AppointmentGroup_RebookGroupAppointments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/appointment/{appointmentId}/lab-order-details\n  method: post\n  operationId: AppointmentLabOrder_Create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/appointment/{appointmentId}/lab-order-details/{id}\n  method: delete\n  operationId: AppointmentLabOrder_Delete\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/patient\n  method: post\n  operationId: Patient_Create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/patient/{id}\n  method: get\n  operationId: Patient_Read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/patient/{id}\n  method: patch\n  operationId: Patient_Update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v2/patient/external-id/{id}\n  method: get\n  operationId: Patient_ReadByExternalId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/appointment-requests/{id}\n  method: get\n  operationId: AppointmentRequest_Read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/appointment-requests/{id}\n  method: patch\n  operationId: AppointmentRequest_Update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/appointment-requests\n  method: post\n  operationId: AppointmentRequest_Create\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/appointment-requests\n  method: get\n  operationId: AppointmentRequest_List\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/appointment-requests/{id}/cancel\n  method: patch\n  operationId: AppointmentRequest_Cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/file\n  method: post\n  operationId: File_Create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/cancellation-reason\n  method: get\n  operationId: CancellationReasons_List\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/service-area\n  method: get\n  operationId: list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/service-area/zip-code/{zipCode}\n  method: get\n  operationId: read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/payment/setup\n  method: post\n  operationId: create setup intent\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/product\n  method: get\n  operationId: Product_List\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/product/external-id/{id}\n  method: get\n  operationId: Product_ReadByExternalId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/investigations/appointment/{appointmentId}\n  method: get\n  operationId: Investigation_ReadByAppointment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/investigations\n\
  \  method: post\n  operationId: Investigation_Create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/getlabs/agentic-access/getlabs-agentic-access.yml
summary_line: 38 operations · 21 acting
tags:
- Company
- Healthcare
- Diagnostics
- At-Home Services
---
