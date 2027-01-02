---
acting_count: 23
action_class_counts:
  acting: 23
  connected: 21
api_specs:
- filename: passlet-io-connection-api-openapi.yml
  format: yaml
  label: Passlet Connection API
  slug: passlet-io-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passlet-io/openapi/passlet-io-connection-api-openapi.yml
- filename: passlet-io-passes-api-openapi.yml
  format: yaml
  label: Passlet Passes API
  slug: passlet-io-passes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passlet-io/openapi/passlet-io-passes-api-openapi.yml
- filename: passlet-io-projects-api-openapi.yml
  format: yaml
  label: Passlet Projects API
  slug: passlet-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passlet-io/openapi/passlet-io-projects-api-openapi.yml
- filename: passlet-io-scans-api-openapi.yml
  format: yaml
  label: Passlet Scans API
  slug: passlet-io-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passlet-io/openapi/passlet-io-scans-api-openapi.yml
- filename: passlet-io-template-versions-api-openapi.yml
  format: yaml
  label: Passlet Template Versions API
  slug: passlet-io-template-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passlet-io/openapi/passlet-io-template-versions-api-openapi.yml
- filename: passlet-io-templates-api-openapi.yml
  format: yaml
  label: Passlet Templates API
  slug: passlet-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passlet-io/openapi/passlet-io-templates-api-openapi.yml
- filename: passlet-io-webhook-events-api-openapi.yml
  format: yaml
  label: Passlet Webhook Events API
  slug: passlet-io-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passlet-io/openapi/passlet-io-webhook-events-api-openapi.yml
- filename: passlet-io-webhooks-api-openapi.yml
  format: yaml
  label: Passlet Webhooks API
  slug: passlet-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passlet-io/openapi/passlet-io-webhooks-api-openapi.yml
consequence_counts:
  physical: 2
  read: 21
  safety-critical: 1
  write: 20
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Passlet Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/passes/{id}/links/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/passes/{id}/notifications
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/webhooks/endpoints/{id}/test
operation_count: 44
overview: 'Passlet exposes 44 API operations that an AI agent could call, of which 23 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read, 20 write, 2 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Passlet
provider_slug: passlet-io
slug: passlet-io-agentic-access
source_filename: passlet-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/passlet-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 44\n  by_action_class:\n    connected: 21\n    acting: 23\n  by_consequence:\n    read: 21\n    write: 20\n    safety-critical: 1\n    physical: 2\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/connection\n  method: get\n  operationId: getV1Connection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/passes\n  method: get\n  operationId: getV1Passes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/passes\n  method: post\n  operationId: postV1Passes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/passes/{id}\n  method: get\n  operationId: getV1PassesId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/passes/{id}\n  method: patch\n  operationId: patchV1PassesId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/passes/{id}/email\n  method: post\n  operationId: postV1PassesIdEmail\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/passes/{id}/emails\n  method: get\n  operationId: getV1PassesIdEmails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/passes/{id}/links/revoke\n  method: post\n  operationId: postV1PassesIdLinksRevoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/passes/{id}/notifications\n  method: get\n  operationId: getV1PassesIdNotifications\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/passes/{id}/notifications\n  method: post\n  operationId: postV1PassesIdNotifications\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/passes/{id}/notifications/{notificationId}\n  method: delete\n  operationId: deleteV1PassesIdNotificationsNotificationId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/passes/{id}/notifications/{notificationId}\n\
  \  method: get\n  operationId: getV1PassesIdNotificationsNotificationId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/passes/{id}/void\n  method: post\n  operationId: postV1PassesIdVoid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/passes/batch\n  method: post\n  operationId: postV1PassesBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/passes/batch/void\n  method: post\n  operationId: postV1PassesBatchVoid\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects\n  method: get\n  operationId: getV1Projects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects\n  method: post\n  operationId: postV1Projects\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{id}\n  method: delete\n  operationId: deleteV1ProjectsId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{id}\n  method: get\n  operationId: getV1ProjectsId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{id}\n  method: patch\n  operationId: patchV1ProjectsId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{id}/broadcasts\n  method: get\n  operationId: getV1ProjectsIdBroadcasts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/projects/{id}/broadcasts\n  method: post\n  operationId: postV1ProjectsIdBroadcasts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{id}/broadcasts/{broadcastId}\n  method: delete\n  operationId: deleteV1ProjectsIdBroadcastsBroadcastId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{id}/broadcasts/{broadcastId}\n  method: get\n  operationId: getV1ProjectsIdBroadcastsBroadcastId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{id}/stats\n  method: get\n  operationId: getV1ProjectsIdStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/scans\n  method: get\n  operationId: getV1Scans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/scans/{id}\n  method: get\n  operationId: getV1ScansId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/template-versions\n  method: get\n  operationId: getV1TemplateVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/template-versions/{id}\n  method: get\n  operationId: getV1TemplateVersionsId\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/templates\n  method: get\n  operationId: getV1Templates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/templates/{id}/published-version\n  method: get\n  operationId: getV1TemplatesIdPublishedVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/templates/{id}/published-version/variables-schema\n  method: get\n  operationId: getV1TemplatesIdPublishedVersionVariablesSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/deliveries\n  method: get\n  operationId: getV1WebhooksDeliveries\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/deliveries/{id}/redeliver\n  method: post\n  operationId: postV1WebhooksDeliveriesIdRedeliver\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/endpoints\n  method: get\n  operationId: getV1WebhooksEndpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/endpoints\n  method: post\n  operationId: postV1WebhooksEndpoints\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/endpoints/{id}\n  method: delete\n  operationId: deleteV1WebhooksEndpointsId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/endpoints/{id}\n  method: get\n  operationId: getV1WebhooksEndpointsId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/endpoints/{id}\n  method: patch\n  operationId: patchV1WebhooksEndpointsId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/endpoints/{id}/test\n  method: post\n  operationId: postV1WebhooksEndpointsIdTest\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/triggers/{eventType}\n  method: post\n  operationId: postV1WebhooksTriggersEventType\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/triggers/{id}\n  method: delete\n  operationId: deleteV1WebhooksTriggersId\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/zapier/subscriptions\n  method: post\n  operationId: postV1WebhooksZapierSubscriptions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/zapier/subscriptions/{id}\n  method: delete\n  operationId: deleteV1WebhooksZapierSubscriptionsId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/passlet-io/agentic-access/passlet-io-agentic-access.yml
summary_line: 44 operations · 23 acting · 1 human-in-the-loop
tags:
- Company
- Apple Wallet
- Google Wallet
- Digital Passes
- Loyalty
- Ticketing
- Webhook
- MCP
---
