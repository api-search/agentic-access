---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 11
api_specs:
- filename: cosvoice-com-activity-api-openapi.yml
  format: yaml
  label: CosVoice Activity API
  slug: cosvoice-com-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosvoice-com/openapi/cosvoice-com-activity-api-openapi.yml
- filename: cosvoice-com-calls-api-openapi.yml
  format: yaml
  label: CosVoice Calls API
  slug: cosvoice-com-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosvoice-com/openapi/cosvoice-com-calls-api-openapi.yml
- filename: cosvoice-com-contacts-api-openapi.yml
  format: yaml
  label: CosVoice Contacts API
  slug: cosvoice-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosvoice-com/openapi/cosvoice-com-contacts-api-openapi.yml
- filename: cosvoice-com-emails-api-openapi.yml
  format: yaml
  label: CosVoice Emails API
  slug: cosvoice-com-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosvoice-com/openapi/cosvoice-com-emails-api-openapi.yml
- filename: cosvoice-com-history-api-openapi.yml
  format: yaml
  label: CosVoice History API
  slug: cosvoice-com-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosvoice-com/openapi/cosvoice-com-history-api-openapi.yml
- filename: cosvoice-com-line-api-openapi.yml
  format: yaml
  label: CosVoice Line API
  slug: cosvoice-com-line-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosvoice-com/openapi/cosvoice-com-line-api-openapi.yml
- filename: cosvoice-com-messages-api-openapi.yml
  format: yaml
  label: CosVoice Messages API
  slug: cosvoice-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosvoice-com/openapi/cosvoice-com-messages-api-openapi.yml
- filename: cosvoice-com-reservations-api-openapi.yml
  format: yaml
  label: CosVoice Reservations API
  slug: cosvoice-com-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosvoice-com/openapi/cosvoice-com-reservations-api-openapi.yml
- filename: cosvoice-com-settings-api-openapi.yml
  format: yaml
  label: CosVoice Settings API
  slug: cosvoice-com-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosvoice-com/openapi/cosvoice-com-settings-api-openapi.yml
- filename: cosvoice-com-webhook-api-openapi.yml
  format: yaml
  label: CosVoice Webhook API
  slug: cosvoice-com-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cosvoice-com/openapi/cosvoice-com-webhook-api-openapi.yml
consequence_counts:
  physical: 2
  read: 11
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CosVoice Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /emails/{id}/forward
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /messages
operation_count: 20
overview: 'CosVoice exposes 20 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read, 7 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CosVoice
provider_slug: cosvoice-com
slug: cosvoice-com-agentic-access
source_filename: cosvoice-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/cosvoice-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 11\n    acting: 9\n  by_consequence:\n    read: 11\n    write: 7\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /line\n  method: get\n  operationId: getLine\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calls\n  method: get\n  operationId: listCalls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calls\n  method: post\n  operationId:\
  \ placeCall\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /calls/{id}\n  method: get\n  operationId: getCall\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calls/{id}/annotations\n  method: post\n  operationId: annotateCall\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reservations\n  method: get\n  operationId: listReservations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reservations\n  method: post\n  operationId: bookReservation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /messages\n  method: get\n  operationId: listMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /messages\n  method: post\n  operationId: sendText\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /emails\n  method: get\n  operationId: listEmails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /emails/{id}\n  method: get\n  operationId: getEmail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /emails/{id}/forward\n  method: post\n  operationId: forwardEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts\n  method: get\n  operationId: listContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /contacts\n  method: post\n  operationId: addContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contacts/{phone}\n  method: delete\n  operationId: removeContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /settings\n  method: get\n  operationId: getSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /settings\n  method: patch\n  operationId: updateSettings\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /activity\n  method: get\n  operationId: recentActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /history\n  method: get\n  operationId: listHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook\n  method: post\n  operationId: setWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/cosvoice-com/agentic-access/cosvoice-com-agentic-access.yml
summary_line: 20 operations · 9 acting
tags:
- Company
- AI Agents
- Voice
- Telephony
- Phone Numbers
- AI Receptionist
- Call Transcription
- MCP
- Small Business
---
