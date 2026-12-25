---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 11
api_specs:
- filename: planwire-io-account-api-openapi.yml
  format: yaml
  label: PlanWire Account API
  slug: planwire-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planwire-io/openapi/planwire-io-account-api-openapi.yml
- filename: planwire-io-applications-api-openapi.yml
  format: yaml
  label: PlanWire Applications API
  slug: planwire-io-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planwire-io/openapi/planwire-io-applications-api-openapi.yml
- filename: planwire-io-councils-api-openapi.yml
  format: yaml
  label: PlanWire Councils API
  slug: planwire-io-councils-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planwire-io/openapi/planwire-io-councils-api-openapi.yml
- filename: planwire-io-system-api-openapi.yml
  format: yaml
  label: PlanWire System API
  slug: planwire-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planwire-io/openapi/planwire-io-system-api-openapi.yml
- filename: planwire-io-webhooks-api-openapi.yml
  format: yaml
  label: PlanWire Webhooks API
  slug: planwire-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planwire-io/openapi/planwire-io-webhooks-api-openapi.yml
consequence_counts:
  read: 11
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PlanWire Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'PlanWire exposes 15 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PlanWire
provider_slug: planwire-io
slug: planwire-io-agentic-access
source_filename: planwire-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/planwire-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    acting: 4\n    connected: 11\n  by_consequence:\n    write: 4\n    read: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/account/rotate-key\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/applications\n  method: get\n  operationId: listApplications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/applications/nearby\n  method: get\n  operationId: nearbyApplications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/applications/intelligence-signals\n  method: get\n  operationId: applicationIntelligenceSignals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/applications/{id}\n  method: get\n  operationId: getApplication\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/applications/refresh-batches\n  method: post\n  operationId: createApplicationRefreshBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/applications/refresh-batches/{batchId}\n  method: get\n  operationId: getApplicationRefreshBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/applications/{id}/refresh\n  method: post\n  operationId: refreshApplication\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/councils\n  method: get\n  operationId: listCouncils\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{id}/missed\n  method: get\n  operationId: listMissedWebhookDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/{id}/events\n  method: get\n  operationId: recoverWebhookEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: healthCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/applications/ref/{council}/{reference}\n  method: get\n  operationId: getApplicationByReference\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/planwire-io/agentic-access/planwire-io-agentic-access.yml
summary_line: 15 operations · 4 acting
tags:
- Company
- Planning Data
- Property Data
- PropTech
- United Kingdom
- Local Government
- Webhooks
- Real Estate
---
