---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 8
api_specs:
- filename: substrateai-com-eligibility-checks-api-openapi.yml
  format: yaml
  label: Substrate AI Eligibility Checks API
  slug: substrateai-com-eligibility-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/substrateai-com/openapi/substrateai-com-eligibility-checks-api-openapi.yml
- filename: substrateai-com-encounters-api-openapi.yml
  format: yaml
  label: Substrate AI Encounters API
  slug: substrateai-com-encounters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/substrateai-com/openapi/substrateai-com-encounters-api-openapi.yml
- filename: substrateai-com-prescreens-api-openapi.yml
  format: yaml
  label: Substrate AI Prescreens API
  slug: substrateai-com-prescreens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/substrateai-com/openapi/substrateai-com-prescreens-api-openapi.yml
- filename: substrateai-com-webhook-settings-api-openapi.yml
  format: yaml
  label: Substrate AI Webhook Settings API
  slug: substrateai-com-webhook-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/substrateai-com/openapi/substrateai-com-webhook-settings-api-openapi.yml
consequence_counts:
  physical: 2
  read: 8
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Substrate AI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/prescreens
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/webhook_settings/test_delivery
operation_count: 13
overview: 'Substrate AI exposes 13 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 3 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Substrate AI
provider_slug: substrateai-com
slug: substrateai-com-agentic-access
source_filename: substrateai-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/substrateai-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 8\n    acting: 5\n  by_consequence:\n    read: 8\n    write: 3\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/encounters\n  method: get\n  operationId: listEncounters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - encounters:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/encounters\n  method: post\n  operationId: createEncounters\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - encounters:write\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/encounters/{id}\n  method: get\n  operationId: getEncounter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - encounters:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/eligibility_checks\n  method: get\n  operationId: listEligibilityChecks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - eligibility:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/eligibility_checks/{id}\n  method: get\n  operationId: getEligibilityCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - eligibility:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/encounters/{encounter_id}/actions/{type}\n\
  \  method: post\n  operationId: requestEncounterAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - encounters:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/encounters/{encounter_id}/actions/{type}\n  method: get\n  operationId: getEncounterAction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - encounters:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/prescreens\n  method: post\n  operationId: createPrescreen\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - prescreens:write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/prescreens\n  method: get\n  operationId: listPrescreens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - prescreens:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/prescreens/{id}\n  method: get\n  operationId: getPrescreen\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - prescreens:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhook_settings\n  method: get\n  operationId: getWebhookSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhook_settings\n  method: patch\n  operationId: updateWebhookSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook_settings/test_delivery\n  method: post\n  operationId: sendWebhookTestDelivery\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/substrateai-com/agentic-access/substrateai-com-agentic-access.yml
summary_line: 13 operations · 5 acting
tags:
- Healthcare
- Revenue Cycle Management
- Claims
- Eligibility
- Payers
- MCP
- A2A
- Agent-Native
- AI Agents
- Webhook
---
