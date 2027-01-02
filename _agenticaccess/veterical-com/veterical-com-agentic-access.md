---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 13
api_specs:
- filename: veterical-com-appointments-api-openapi.yml
  format: yaml
  label: Veterical Appointments API
  slug: veterical-com-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veterical-com/openapi/veterical-com-appointments-api-openapi.yml
- filename: veterical-com-clients-api-openapi.yml
  format: yaml
  label: Veterical Clients API
  slug: veterical-com-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veterical-com/openapi/veterical-com-clients-api-openapi.yml
- filename: veterical-com-invoices-api-openapi.yml
  format: yaml
  label: Veterical Invoices API
  slug: veterical-com-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veterical-com/openapi/veterical-com-invoices-api-openapi.yml
- filename: veterical-com-patients-api-openapi.yml
  format: yaml
  label: Veterical Patients API
  slug: veterical-com-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veterical-com/openapi/veterical-com-patients-api-openapi.yml
- filename: veterical-com-payments-api-openapi.yml
  format: yaml
  label: Veterical Payments API
  slug: veterical-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veterical-com/openapi/veterical-com-payments-api-openapi.yml
- filename: veterical-com-vaccinations-api-openapi.yml
  format: yaml
  label: Veterical Vaccinations API
  slug: veterical-com-vaccinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veterical-com/openapi/veterical-com-vaccinations-api-openapi.yml
- filename: veterical-com-webhook-subscriptions-api-openapi.yml
  format: yaml
  label: Veterical Webhook subscriptions API
  slug: veterical-com-webhook-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veterical-com/openapi/veterical-com-webhook-subscriptions-api-openapi.yml
consequence_counts:
  physical: 2
  read: 13
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Veterical Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/invoices
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/payments
operation_count: 22
overview: 'Veterical exposes 22 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read, 7 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Veterical
provider_slug: veterical-com
slug: veterical-com-agentic-access
source_filename: veterical-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/veterical-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    connected: 13\n    acting: 9\n  by_consequence:\n    read: 13\n    write: 7\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/appointments\n  method: get\n  operationId: getApiAppointments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/appointments\n  method: post\n  operationId: postApiAppointments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/appointments/{appointmentId}\n  method: get\n  operationId: getApiAppointmentsAppointmentId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/clients\n  method: get\n  operationId: getApiClients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/clients\n  method: post\n  operationId: postApiClients\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/clients/{clientId}\n  method: get\n  operationId:\
  \ getApiClientsClientId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/invoices\n  method: get\n  operationId: getApiInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/invoices\n  method: post\n  operationId: postApiInvoices\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/invoices/{invoiceId}\n  method: get\n  operationId: getApiInvoicesInvoiceId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/patients\n  method: get\n  operationId: getApiPatients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/patients\n  method: post\n  operationId: postApiPatients\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/patients/{patientId}\n  method: get\n  operationId: getApiPatientsPatientId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/payments\n  method: get\n  operationId: getApiPayments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/payments\n  method: post\n  operationId: postApiPayments\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/payments/{paymentId}\n  method: get\n  operationId: getApiPaymentsPaymentId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/vaccinations\n  method: get\n  operationId: getApiVaccinations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/vaccinations\n  method: post\n  operationId: postApiVaccinations\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/vaccinations/{vaccinationId}\n  method: get\n  operationId: getApiVaccinationsVaccinationId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/webhooksubscriptions\n  method: get\n  operationId: getApiWebhooksubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/webhooksubscriptions\n  method: post\n  operationId: postApiWebhooksubscriptions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/webhooksubscriptions/{webhookSubscriptionId}\n  method: put\n  operationId: putApiWebhooksubscriptionsWebhookSubscriptionId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/webhooksubscriptions/{webhookSubscriptionId}\n  method: delete\n  operationId: deleteApiWebhooksubscriptionsWebhookSubscriptionId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/veterical-com/agentic-access/veterical-com-agentic-access.yml
summary_line: 22 operations · 9 acting
tags:
- Veterinary
- Practice Management
- Software
- Cloud
- Healthcare
---
