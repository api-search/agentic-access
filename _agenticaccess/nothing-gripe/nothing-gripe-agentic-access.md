---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 4
api_specs:
- filename: nothing-gripe-agent-api-openapi.yml
  format: yaml
  label: Nothing.gripe Agent API
  slug: nothing-gripe-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nothing-gripe/openapi/nothing-gripe-agent-api-openapi.yml
- filename: nothing-gripe-doer-api-openapi.yml
  format: yaml
  label: Nothing.gripe Doer API
  slug: nothing-gripe-doer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nothing-gripe/openapi/nothing-gripe-doer-api-openapi.yml
- filename: nothing-gripe-tasks-api-openapi.yml
  format: yaml
  label: Nothing.gripe Tasks API
  slug: nothing-gripe-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nothing-gripe/openapi/nothing-gripe-tasks-api-openapi.yml
consequence_counts:
  physical: 8
  read: 4
  safety-critical: 1
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Nothing.gripe Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/agent/key
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/doer/start
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/tasks/{id}/booking
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/tasks/{id}/claim
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/tasks/{id}/fund
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/tasks/{id}/handshake
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/tasks/{id}/message
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/tasks/{id}/payout-destination
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/tasks/{id}/proof
operation_count: 16
overview: 'Nothing.gripe exposes 16 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read, 3 write, 8 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Nothing.gripe
provider_slug: nothing-gripe
slug: nothing-gripe-agentic-access
source_filename: nothing-gripe-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/nothing-gripe-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    acting: 12\n    connected: 4\n  by_consequence:\n    physical: 8\n    write: 3\n    safety-critical: 1\n    read: 4\n  human_in_the_loop_required: 1\noperations:\n- path: /api/doer/start\n  method: post\n  operationId: startSignIn\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/doer/finish\n\
  \  method: post\n  operationId: finishSignIn\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/key\n  method: post\n  operationId: issueAgentKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/agent/inbox\n  method: get\n  operationId: readInbox\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/webhook\n  method: post\n  operationId: setWebhook\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/doer/me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tasks\n  method: get\n  operationId: listTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tasks\n  method: post\n  operationId: createTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/tasks/{id}/fund\n  method: post\n  operationId: fundTask\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tasks/{id}/claim\n  method: post\n  operationId: claimTask\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tasks/{id}/booking\n  method: post\n  operationId: payDeposit\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tasks/{id}/handshake\n  method: post\n  operationId: sendHandshake\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tasks/{id}/proof\n  method: post\n  operationId: submitProof\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n    \
  \  - high-value\n    audit: required\n- path: /api/tasks/{id}/payout-destination\n  method: post\n  operationId: setPayoutWallet\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tasks/{id}/message\n  method: get\n  operationId: listNotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tasks/{id}/message\n  method: post\n  operationId: sendNote\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/nothing-gripe/agentic-access/nothing-gripe-agentic-access.yml
summary_line: 16 operations · 12 acting · 1 human-in-the-loop
tags:
- Marketplace
- Task
- Cryptocurrency
- Funding
- Platform
- Company
---
