---
acting_count: 20
action_class_counts:
  acting: 20
  connected: 9
api_specs:
- filename: augment-api-key-api-openapi.yml
  format: yaml
  label: Augment API Key API
  slug: augment-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augment/openapi/augment-api-key-api-openapi.yml
- filename: augment-carrier-management-api-openapi.yml
  format: yaml
  label: Augment Carrier Management API
  slug: augment-carrier-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augment/openapi/augment-carrier-management-api-openapi.yml
- filename: augment-carrier-support-api-openapi.yml
  format: yaml
  label: Augment Carrier Support API
  slug: augment-carrier-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augment/openapi/augment-carrier-support-api-openapi.yml
- filename: augment-load-management-api-openapi.yml
  format: yaml
  label: Augment Load Management API
  slug: augment-load-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augment/openapi/augment-load-management-api-openapi.yml
- filename: augment-webhook-endpoints-api-openapi.yml
  format: yaml
  label: Augment Webhook Endpoints API
  slug: augment-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augment/openapi/augment-webhook-endpoints-api-openapi.yml
- filename: augment-webhook-event-subscriptions-api-openapi.yml
  format: yaml
  label: Augment Webhook Event Subscriptions API
  slug: augment-webhook-event-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augment/openapi/augment-webhook-event-subscriptions-api-openapi.yml
- filename: augment-csv-imports-api-openapi.yml
  format: yaml
  label: Augment CSV Imports API
  slug: augment-csv-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augment/openapi/augment-csv-imports-api-openapi.yml
- filename: augment-facility-management-api-openapi.yml
  format: yaml
  label: Augment Facility Management API
  slug: augment-facility-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augment/openapi/augment-facility-management-api-openapi.yml
- filename: augment-purchase-order-management-api-openapi.yml
  format: yaml
  label: Augment Purchase Order Management API
  slug: augment-purchase-order-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augment/openapi/augment-purchase-order-management-api-openapi.yml
- filename: augment-quote-management-api-openapi.yml
  format: yaml
  label: Augment Quote Management API
  slug: augment-quote-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augment/openapi/augment-quote-management-api-openapi.yml
consequence_counts:
  physical: 1
  read: 9
  write: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Augment Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/purchase-orders
operation_count: 29
overview: 'Augment exposes 29 API operations that an AI agent could call, of which 20 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read, 19 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Augment
provider_slug: augment
slug: augment-agentic-access
source_filename: augment-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/augment-api-key-api-openapi.yml, openapi/augment-carrier-management-api-openapi.yml,\n  openapi/augment-carrier-support-api-openapi.yml, openapi/augment-csv-imports-api-openapi.yml,\n  openapi/augment-facility-management-api-openapi.yml, openapi/augment-load-management-api-openapi.yml,\n  openapi/augment-purchase-order-management-api-openapi.yml, openapi/augment-quote-management-api-openapi.yml,\n  openapi/augment-webhook-endpoints-api-openapi.yml, openapi/augment-webhook-event-subscriptions-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 29\n  by_action_class:\n    acting: 20\n    connected: 9\n  by_consequence:\n    write: 19\n    read: 9\n    physical: 1\n  human_in_the_loop_required:\
  \ 0\noperations:\n- path: /v2/auth-check\n  method: post\n  operationId: verifyApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/carriers\n  method: post\n  operationId: createOrUpdateCarrier\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/carriers\n  method: get\n  operationId: getCarrierByIdentifier\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/carriers/bulk\n  method: post\n  operationId: bulkUpsertCarriers\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/carriers/{carrierId}\n  method: get\n  operationId: getCarrierById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/carriers/{carrierId}\n  method: delete\n  operationId: archiveCarrier\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/carrier-issues/external-ref\n  method: post\n  operationId: reportCarrierIssueExternalId\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/csv-imports\n  method: post\n  operationId: createCsvImport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/facilities\n  method: post\n  operationId: upsertFacility\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/facilities/bulk\n  method: post\n  operationId: bulkUpsertFacilities\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/loads\n  method: get\n  operationId: getLoad\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/loads\n  method: post\n  operationId: createOrUpdateLoad\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/loads\n  method: patch\n  operationId: patchLoad\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/loads/tracking\n  method: post\n  operationId: addTrackingEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/purchase-orders\n  method: get\n  operationId: getPurchaseOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/purchase-orders\n  method: post\n  operationId: createPurchaseOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rates/quote\n  method: post\n  operationId: createRateQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/webhook-endpoints\n  method: get\n  operationId: listWebhookEndpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/webhook-endpoints\n  method: post\n  operationId: createWebhookEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/webhook-endpoints/{webhookEndpointId}\n  method: get\n  operationId: getWebhookEndpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/webhook-endpoints/{webhookEndpointId}\n  method: patch\n  operationId: updateWebhookEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/webhook-endpoints/{webhookEndpointId}\n  method: delete\n  operationId: deleteWebhookEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/webhook-event-types\n  method: get\n  operationId: listWebhookEventTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/webhook-subscriptions\n  method: get\n  operationId: listWebhookSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/webhook-subscriptions\n  method: post\n  operationId: createWebhookSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/webhook-subscriptions/{subscriptionId}\n  method: get\n  operationId:\
  \ getWebhookSubscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/webhook-subscriptions/{subscriptionId}\n  method: patch\n  operationId: updateWebhookSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/webhook-subscriptions/{subscriptionId}\n  method: delete\n  operationId: deleteWebhookSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/webhook-subscriptions/{subscriptionId}/test\n\
  \  method: post\n  operationId: testWebhookSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/augment/agentic-access/augment-agentic-access.yml
summary_line: 29 operations · 20 acting
tags:
- Company
- Logistics
- Freight
- Supply Chain
- Transportation
- Webhook
- Artificial Intelligence
- Automation
---
