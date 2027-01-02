---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 17
api_specs:
- filename: infrafabric-io-public-api-openapi.yml
  format: yaml
  label: InfraFabric Public API
  slug: infrafabric-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infrafabric-io/openapi/infrafabric-io-public-api-openapi.yml
- filename: infrafabric-io-test-requires-key-api-openapi.yml
  format: yaml
  label: InfraFabric Test, requires key API
  slug: infrafabric-io-test-requires-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infrafabric-io/openapi/infrafabric-io-test-requires-key-api-openapi.yml
- filename: infrafabric-io-trace-api-openapi.yml
  format: yaml
  label: InfraFabric Trace API
  slug: infrafabric-io-trace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infrafabric-io/openapi/infrafabric-io-trace-api-openapi.yml
consequence_counts:
  read: 17
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: InfraFabric Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 21
overview: 'InfraFabric exposes 21 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: InfraFabric
provider_slug: infrafabric-io
slug: infrafabric-io-agentic-access
source_filename: infrafabric-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/infrafabric-io-if-trace-private-api-openapi.yml, openapi/infrafabric-io-if-trace-public-api-openapi.yml,\n  openapi/infrafabric-io-if-trace-sandbox-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 17\n    acting: 4\n  by_consequence:\n    read: 17\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /trace/private/v1/tenants/{tenant}/projects/{project}/environments/{environment}/exports.zip\n  method: get\n  operationId: exportReceipts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - trace.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /trace/private/v1/tenants/{tenant}/projects/{project}/environments/{environment}/histories/{history_id}\n  method: get\n  operationId: getHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - trace.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trace/private/v1/tenants/{tenant}/projects/{project}/environments/{environment}/histories/{history_id}/entries\n  method: get\n  operationId: listEntries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - trace.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trace/private/v1/tenants/{tenant}/projects/{project}/environments/{environment}/histories/{history_id}/entries/{position}/proof\n  method: get\n  operationId: getProof\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - trace.read\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /trace/private/v1/tenants/{tenant}/projects/{project}/environments/{environment}/lists/histories\n  method: get\n  operationId: listHistories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - trace.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trace/private/v1/tenants/{tenant}/projects/{project}/environments/{environment}/lists/projects\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - trace.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trace/private/v1/tenants/{tenant}/projects/{project}/environments/{environment}/operations\n  method: get\n  operationId: findOperation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - trace.issue\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /trace/private/v1/tenants/{tenant}/projects/{project}/environments/{environment}/operations\n  method: post\n  operationId: submit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - trace.issue\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /trace/private/v1/tenants/{tenant}/projects/{project}/environments/{environment}/operations/{operation_id}\n  method: get\n  operationId: getOperation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - trace.issue\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trace/private/v1/tenants/{tenant}/projects/{project}/environments/{environment}/receipts/{receipt_id}\n  method: get\n  operationId: getReceipt\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    scope:\n    - trace.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trace/private/v1/tenants/{tenant}/projects/{project}/environments/{environment}/receipts/{receipt_id}/verify\n  method: post\n  operationId: verifyReceipt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - trace.read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /trace/private/v1/tenants/{tenant}/projects/{project}/environments/{environment}/whoami\n  method: get\n  operationId: whoami\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trace/v1/keys\n  method: get\n  operationId: getTrustList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trace/v1/receipts/verify\n  method: post\n  operationId: verifyPublicReceipt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /trace/v1/receipts/{id}\n  method: get\n  operationId: getPublicReceipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trace/private/v1/tenants/{tenant}/projects/{project}/environments/{environment}/histories/{history_id}\n  method: get\n  operationId: getHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - trace.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /trace/private/v1/tenants/{tenant}/projects/{project}/environments/{environment}/histories/{history_id}/entries\n  method: get\n  operationId: listEntries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - trace.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trace/private/v1/tenants/{tenant}/projects/{project}/environments/{environment}/receipts/{receipt_id}\n  method: get\n  operationId: getReceipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - trace.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trace/private/v1/tenants/{tenant}/projects/{project}/environments/{environment}/receipts/{receipt_id}/verify\n  method: post\n  operationId: verifyReceipt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - trace.read\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /trace/private/v1/tenants/{tenant}/projects/{project}/environments/{environment}/statuses/{kind}/{ref}\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - trace.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trace/private/v1/tenants/{tenant}/projects/{project}/environments/{environment}/whoami\n  method: get\n  operationId: whoami\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/infrafabric-io/agentic-access/infrafabric-io-agentic-access.yml
summary_line: 21 operations · 4 acting
tags:
- Company
- Artificial Intelligence
- AI Governance
- Verification
- Cryptography
- Post-Quantum Cryptography
- Audit Trails
- MCP
- Agents
---
