---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 13
api_specs:
- filename: cbgc-io-account-api-openapi.yml
  format: yaml
  label: Christian Background Checks Partner API Account API
  slug: cbgc-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cbgc-io/openapi/cbgc-io-account-api-openapi.yml
- filename: cbgc-io-checks-api-openapi.yml
  format: yaml
  label: Christian Background Checks Partner API Checks API
  slug: cbgc-io-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cbgc-io/openapi/cbgc-io-checks-api-openapi.yml
- filename: cbgc-io-clients-api-openapi.yml
  format: yaml
  label: Christian Background Checks Partner API Clients API
  slug: cbgc-io-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cbgc-io/openapi/cbgc-io-clients-api-openapi.yml
- filename: cbgc-io-connect-api-openapi.yml
  format: yaml
  label: Christian Background Checks Partner API Connect API
  slug: cbgc-io-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cbgc-io/openapi/cbgc-io-connect-api-openapi.yml
- filename: cbgc-io-products-api-openapi.yml
  format: yaml
  label: Christian Background Checks Partner API Products API
  slug: cbgc-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cbgc-io/openapi/cbgc-io-products-api-openapi.yml
- filename: cbgc-io-settings-api-openapi.yml
  format: yaml
  label: Christian Background Checks Partner API Settings API
  slug: cbgc-io-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cbgc-io/openapi/cbgc-io-settings-api-openapi.yml
consequence_counts:
  physical: 5
  read: 13
  safety-critical: 1
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Christian Background Checks Partner API Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /clients/{clientRef}/products/{level}/billing
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /clients/{clientRef}/checks
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /clients/{clientRef}/checks/batch
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /clients/{clientRef}/checks/{checkRef}/remind
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /clients/{clientRef}/checks/{checkRef}/replay-webhook
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /settings/webhook-test
operation_count: 29
overview: 'Christian Background Checks Partner API exposes 29 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read, 10 write, 5 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Christian Background Checks Partner API
provider_slug: cbgc-io
slug: cbgc-io-agentic-access
source_filename: cbgc-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/cbgc-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 29\n  by_action_class:\n    acting: 16\n    connected: 13\n  by_consequence:\n    write: 10\n    read: 13\n    safety-critical: 1\n    physical: 5\n  human_in_the_loop_required: 1\noperations:\n- path: /clients\n  method: post\n  operationId: CreateClient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients\n  method: get\n  operationId: ListClients\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/{clientRef}\n  method: get\n  operationId: GetClient\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/{clientRef}/brand\n  method: put\n  operationId: SetClientBrand\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/{clientRef}/settings\n  method: get\n  operationId: GetClientSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/{clientRef}/settings\n  method: put\n  operationId: UpdateClientSettings\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products\n  method: get\n  operationId: ListProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/{clientRef}/products\n  method: get\n  operationId: ListClientProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/{level}/billing\n  method: put\n  operationId: SetProductBilling\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/{clientRef}/products/{level}/billing\n  method: put\n  operationId: SetClientProductBilling\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/{clientRef}/products/{level}/billing\n  method: delete\n  operationId: ResetClientProductBilling\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /clients/{clientRef}/checks/batch\n  method: post\n  operationId: OrderBatch\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /batches/{batchId}\n  method: get\n  operationId: GetBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status\n  method: get\n  operationId: CheckApiKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /settings\n  method: get\n  operationId: GetSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /settings\n  method: put\n  operationId: UpdateSettings\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /settings/webhook-secret\n  method: post\n  operationId: RotateWebhookSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /settings/webhook-test\n  method: post\n  operationId: TestWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /settings/webhook-deliveries\n  method: get\n  operationId: ListWebhookDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connect/sessions\n  method: post\n  operationId: CreateConnectSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connect/sessions/{sessionId}\n  method: get\n  operationId: GetConnectSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/{clientRef}/checks\n  method: post\n  operationId: OrderCheck\n  x-agentic-access:\n    action-class: acting\n  \
  \  consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/{clientRef}/checks\n  method: get\n  operationId: ListChecks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/{clientRef}/checks/lookup\n  method: post\n  operationId: LookupChecks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/{clientRef}/checks/{checkRef}\n  method: patch\n  operationId: UpdateCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/{clientRef}/checks/{checkRef}\n  method: get\n  operationId: GetCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients/{clientRef}/checks/{checkRef}/cancel\n  method: post\n  operationId: CancelCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/{clientRef}/checks/{checkRef}/remind\n  method: post\n  operationId: RemindApplicant\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n\
  \      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/{clientRef}/checks/{checkRef}/replay-webhook\n  method: post\n  operationId: ReplayWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/cbgc-io/agentic-access/cbgc-io-agentic-access.yml
summary_line: 29 operations · 16 acting · 1 human-in-the-loop
tags:
- Background Checks
- Screening
- Churches
- Ministry
- Volunteer Management
- Compliance
- Webhooks
- MCP
---
