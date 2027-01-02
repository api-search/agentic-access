---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 10
api_specs:
- filename: currentcrm-io-activity-api-openapi.yml
  format: yaml
  label: Current Activity API
  slug: currentcrm-io-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currentcrm-io/openapi/currentcrm-io-activity-api-openapi.yml
- filename: currentcrm-io-calls-api-openapi.yml
  format: yaml
  label: Current Calls API
  slug: currentcrm-io-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currentcrm-io/openapi/currentcrm-io-calls-api-openapi.yml
- filename: currentcrm-io-me-api-openapi.yml
  format: yaml
  label: Current Me API
  slug: currentcrm-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currentcrm-io/openapi/currentcrm-io-me-api-openapi.yml
- filename: currentcrm-io-numbers-api-openapi.yml
  format: yaml
  label: Current Numbers API
  slug: currentcrm-io-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currentcrm-io/openapi/currentcrm-io-numbers-api-openapi.yml
- filename: currentcrm-io-people-api-openapi.yml
  format: yaml
  label: Current People API
  slug: currentcrm-io-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currentcrm-io/openapi/currentcrm-io-people-api-openapi.yml
- filename: currentcrm-io-prospects-api-openapi.yml
  format: yaml
  label: Current Prospects API
  slug: currentcrm-io-prospects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currentcrm-io/openapi/currentcrm-io-prospects-api-openapi.yml
- filename: currentcrm-io-webhooks-api-openapi.yml
  format: yaml
  label: Current Webhooks API
  slug: currentcrm-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currentcrm-io/openapi/currentcrm-io-webhooks-api-openapi.yml
consequence_counts:
  physical: 2
  read: 10
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Current Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /prospects/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /webhooks/{id}/test
operation_count: 23
overview: 'Current exposes 23 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 11 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Current
provider_slug: currentcrm-io
slug: currentcrm-io-agentic-access
source_filename: currentcrm-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/currentcrm-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 10\n    acting: 13\n  by_consequence:\n    read: 10\n    write: 11\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /me\n  method: get\n  operationId: me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prospects\n  method: get\n  operationId: listProspects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prospects\n  method: post\n  operationId:\
  \ createProspect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /prospects/{id}\n  method: get\n  operationId: getProspect\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prospects/{id}\n  method: patch\n  operationId: updateProspect\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /prospects/{id}/outcomes\n  method: post\n  operationId: logOutcome\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /prospects/{id}/notes\n  method: post\n  operationId: addNote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /prospects/{id}/follow-up\n  method: put\n  operationId: setFollowUp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /prospects/{id}/do-not-contact\n\
  \  method: post\n  operationId: markDoNotContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /prospects/{id}/activity\n  method: get\n  operationId: prospectActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prospects/{id}/people\n  method: get\n  operationId: listPeople\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prospects/{id}/people\n  method: post\n  operationId: addPerson\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /people/{id}\n  method: patch\n  operationId: updatePerson\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /people/{id}/numbers\n  method: post\n  operationId: addNumber\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /numbers/{id}\n  method: patch\n  operationId: updateNumber\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /activity\n  method: get\n  operationId: listActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calls\n  method: get\n  operationId: listCalls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calls/{id}\n  method: get\n  operationId: getCall\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n \
  \ method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}/test\n  method: post\n  operationId: testWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}/new-secret\n  method: post\n  operationId: rollWebhookSecret\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{id}\n  method: delete\n\
  \  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/currentcrm-io/agentic-access/currentcrm-io-agentic-access.yml
summary_line: 23 operations · 13 acting
tags:
- Company
- CRM
- Sales
- Power Dialer
- Cold-Calling
- Telephony
- MCP
- Webhook
---
