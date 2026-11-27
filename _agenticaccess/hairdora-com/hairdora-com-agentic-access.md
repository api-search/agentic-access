---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 10
api_specs:
- filename: hairdora-com-appointments-api-openapi.yml
  format: yaml
  label: HairDora Appointments API
  slug: hairdora-com-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hairdora-com/openapi/hairdora-com-appointments-api-openapi.yml
- filename: hairdora-com-clients-api-openapi.yml
  format: yaml
  label: HairDora Clients API
  slug: hairdora-com-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hairdora-com/openapi/hairdora-com-clients-api-openapi.yml
- filename: hairdora-com-keys-api-openapi.yml
  format: yaml
  label: HairDora Keys API
  slug: hairdora-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hairdora-com/openapi/hairdora-com-keys-api-openapi.yml
- filename: hairdora-com-salons-api-openapi.yml
  format: yaml
  label: HairDora Salons API
  slug: hairdora-com-salons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hairdora-com/openapi/hairdora-com-salons-api-openapi.yml
- filename: hairdora-com-services-api-openapi.yml
  format: yaml
  label: HairDora Services API
  slug: hairdora-com-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hairdora-com/openapi/hairdora-com-services-api-openapi.yml
- filename: hairdora-com-webhook-subscriptions-api-openapi.yml
  format: yaml
  label: HairDora Webhook subscriptions API
  slug: hairdora-com-webhook-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hairdora-com/openapi/hairdora-com-webhook-subscriptions-api-openapi.yml
consequence_counts:
  read: 10
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: HairDora Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 22
overview: 'HairDora exposes 22 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 12 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: HairDora
provider_slug: hairdora-com
slug: hairdora-com-agentic-access
source_filename: hairdora-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/hairdora-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    connected: 10\n    acting: 12\n  by_consequence:\n    read: 10\n    write: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /api/appointments\n  method: get\n  operationId: getApiAppointments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/appointments\n  method: post\n  operationId: postApiAppointments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/appointments/{appointmentId}\n  method: get\n  operationId: getApiAppointmentsAppointmentId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/appointments/{appointmentId}\n  method: put\n  operationId: putApiAppointmentsAppointmentId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/appointments/{appointmentId}\n  method: delete\n  operationId: deleteApiAppointmentsAppointmentId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/clients\n  method: get\n  operationId: getApiClients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/clients\n  method: post\n  operationId: postApiClients\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/clients/{clientId}\n  method: get\n  operationId: getApiClientsClientId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/clients/{clientId}\n  method: put\n  operationId: putApiClientsClientId\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/clients/{clientId}\n  method: delete\n  operationId: deleteApiClientsClientId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/keys\n  method: get\n  operationId: getApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/salons\n  method: get\n  operationId: getApiSalons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/salons/{salonId}\n  method: get\n  operationId: getApiSalonsSalonId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/services\n  method: get\n  operationId: getApiServices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/services\n  method: post\n  operationId: postApiServices\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/services/{serviceId}\n  method: get\n  operationId: getApiServicesServiceId\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/services/{serviceId}\n  method: put\n  operationId: putApiServicesServiceId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/services/{serviceId}\n  method: delete\n  operationId: deleteApiServicesServiceId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/webhooksubscriptions\n  method: get\n  operationId: getApiWebhooksubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/webhooksubscriptions\n  method: post\n  operationId: postApiWebhooksubscriptions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/webhooksubscriptions/{webhookSubscriptionId}\n  method: put\n  operationId: putApiWebhooksubscriptionsWebhookSubscriptionId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/webhooksubscriptions/{webhookSubscriptionId}\n  method: delete\n  operationId: deleteApiWebhooksubscriptionsWebhookSubscriptionId\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/hairdora-com/agentic-access/hairdora-com-agentic-access.yml
summary_line: 22 operations · 12 acting
tags:
- Salon
- Software
- Management
- Booking
- Hair
---
