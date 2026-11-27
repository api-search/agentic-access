---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 17
api_specs:
- filename: peeve-ai-analytics-api-openapi.yml
  format: yaml
  label: Peeve Analytics API
  slug: peeve-ai-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peeve-ai/openapi/peeve-ai-analytics-api-openapi.yml
- filename: peeve-ai-ask-api-openapi.yml
  format: yaml
  label: Peeve Ask API
  slug: peeve-ai-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peeve-ai/openapi/peeve-ai-ask-api-openapi.yml
- filename: peeve-ai-configuration-api-openapi.yml
  format: yaml
  label: Peeve Configuration API
  slug: peeve-ai-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peeve-ai/openapi/peeve-ai-configuration-api-openapi.yml
- filename: peeve-ai-contacts-api-openapi.yml
  format: yaml
  label: Peeve Contacts API
  slug: peeve-ai-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peeve-ai/openapi/peeve-ai-contacts-api-openapi.yml
- filename: peeve-ai-hand-offs-api-openapi.yml
  format: yaml
  label: Peeve Hand Offs API
  slug: peeve-ai-hand-offs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peeve-ai/openapi/peeve-ai-hand-offs-api-openapi.yml
- filename: peeve-ai-leads-api-openapi.yml
  format: yaml
  label: Peeve Leads API
  slug: peeve-ai-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peeve-ai/openapi/peeve-ai-leads-api-openapi.yml
- filename: peeve-ai-meetings-api-openapi.yml
  format: yaml
  label: Peeve Meetings API
  slug: peeve-ai-meetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peeve-ai/openapi/peeve-ai-meetings-api-openapi.yml
- filename: peeve-ai-sessions-api-openapi.yml
  format: yaml
  label: Peeve Sessions API
  slug: peeve-ai-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peeve-ai/openapi/peeve-ai-sessions-api-openapi.yml
- filename: peeve-ai-users-api-openapi.yml
  format: yaml
  label: Peeve Users API
  slug: peeve-ai-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peeve-ai/openapi/peeve-ai-users-api-openapi.yml
- filename: peeve-ai-webhooks-api-openapi.yml
  format: yaml
  label: Peeve Webhooks API
  slug: peeve-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peeve-ai/openapi/peeve-ai-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 17
  safety-critical: 2
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Peeve Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /v1/contacts/{id}/token
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/kill-switch
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/webhooks/{id}/test
operation_count: 31
overview: 'Peeve exposes 31 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read, 11 write, 1 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Peeve
provider_slug: peeve-ai
slug: peeve-ai-agentic-access
source_filename: peeve-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/peeve-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 31\n  by_action_class:\n    connected: 17\n    acting: 14\n  by_consequence:\n    read: 17\n    safety-critical: 2\n    write: 11\n    physical: 1\n  human_in_the_loop_required: 2\noperations:\n- path: /v1/sessions\n  method: get\n  operationId: listSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sessions/{id}\n  method: get\n  operationId: getSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/contacts\n  method: get\n  operationId: listContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contacts/{id}\n  method: get\n  operationId: getContact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contacts/{id}/token\n  method: patch\n  operationId: updateContactToken\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/leads\n  method: get\n  operationId: listLeads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /v1/leads/{id}\n  method: get\n  operationId: getLead\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/leads/{id}\n  method: patch\n  operationId: updateLead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/meetings\n  method: get\n  operationId: listMeetings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/handoffs\n  method: get\n  operationId: listHandoffs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/handoffs/{id}\n  method: get\n  operationId: getHandoff\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/handoffs/{id}\n  method: patch\n  operationId: updateHandoff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/satisfaction\n  method: get\n  operationId: listSatisfaction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/guardrails\n  method: get\n  operationId: getGuardrails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/guardrails\n  method: patch\n  operationId: updateGuardrails\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/guardrails/stripe\n  method: get\n  operationId: getStripeGuardrails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/guardrails/stripe\n  method: patch\n  operationId: updateStripeGuardrails\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/kill-switch\n  method: get\n  operationId: getKillSwitchV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/kill-switch\n  method: post\n  operationId: setKillSwitchV1\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/users\n  method: post\n  operationId: pushUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/answer\n  method: post\n  operationId: answer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks\n  method: get\n  operationId: listWebhookEndpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: post\n  operationId: createWebhookEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/webhooks/{id}\n  method: get\n  operationId: getWebhookEndpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/{id}\n  method: patch\n  operationId: updateWebhookEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{id}\n  method: delete\n  operationId: deleteWebhookEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{id}/rotate-secret\n  method: post\n\
  \  operationId: rotateWebhookSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{id}/test\n  method: post\n  operationId: sendWebhookTest\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{id}/deliveries\n  method: get\n  operationId: listWebhookDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/handoffs/{id}/reply\n  method:\
  \ post\n  operationId: replyToHandoff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/peeve-ai/agentic-access/peeve-ai-agentic-access.yml
summary_line: 31 operations · 14 acting · 2 human-in-the-loop
tags:
- AI Customer Support
- Software-as-a-Service
- In‑app Help
- Backend Integration
- Analytics
---
