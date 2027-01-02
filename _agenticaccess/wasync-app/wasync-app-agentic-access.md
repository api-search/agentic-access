---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 10
api_specs:
- filename: wasync-app-account-api-openapi.yml
  format: yaml
  label: WASync Account API
  slug: wasync-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wasync-app/openapi/wasync-app-account-api-openapi.yml
- filename: wasync-app-connections-api-openapi.yml
  format: yaml
  label: WASync Connections API
  slug: wasync-app-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wasync-app/openapi/wasync-app-connections-api-openapi.yml
- filename: wasync-app-messages-api-openapi.yml
  format: yaml
  label: WASync Messages API
  slug: wasync-app-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wasync-app/openapi/wasync-app-messages-api-openapi.yml
- filename: wasync-app-reports-api-openapi.yml
  format: yaml
  label: WASync Reports API
  slug: wasync-app-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wasync-app/openapi/wasync-app-reports-api-openapi.yml
- filename: wasync-app-webhook-api-openapi.yml
  format: yaml
  label: WASync Webhook API
  slug: wasync-app-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wasync-app/openapi/wasync-app-webhook-api-openapi.yml
consequence_counts:
  physical: 1
  read: 10
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: WASync Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /messages
operation_count: 21
overview: 'WASync exposes 21 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 10 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: WASync
provider_slug: wasync-app
slug: wasync-app-agentic-access
source_filename: wasync-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/wasync-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 10\n    acting: 11\n  by_consequence:\n    read: 10\n    write: 10\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /connections\n  method: get\n  operationId: listConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - whatsapp.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connections\n  method: post\n  operationId: createConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - whatsapp.manage\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connections/{id}\n  method: get\n  operationId: getConnection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - whatsapp.manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connections/{id}\n  method: delete\n  operationId: deleteConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - whatsapp.manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connections/{id}/restart\n  method: post\n  operationId: restartConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    scope:\n    - whatsapp.manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connections/{id}/logout\n  method: post\n  operationId: logoutConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - whatsapp.manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connections/{id}/pairing-code\n  method: post\n  operationId: requestPairingCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - whatsapp.manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n   \
  \ audit: required\n- path: /connections/{id}/groups\n  method: get\n  operationId: listConnectionGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - whatsapp.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connections/{id}/visibility\n  method: get\n  operationId: getConnectionVisibility\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - whatsapp.manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connections/{id}/visibility\n  method: put\n  operationId: setConnectionVisibility\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - whatsapp.manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account\n  method: get\n  operationId:\
  \ getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - whatsapp.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /messages\n  method: get\n  operationId: listMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - whatsapp.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /messages\n  method: post\n  operationId: sendMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - whatsapp.send\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /messages/read\n  method: post\n  operationId: markMessagesRead\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    scope:\n    - whatsapp.send\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook\n  method: get\n  operationId: getWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - whatsapp.events\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook\n  method: put\n  operationId: setWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - whatsapp.events\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook/rotate\n  method: post\n  operationId: rotateWebhookSecret\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    scope:\n    - whatsapp.events\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reports/agents\n  method: get\n  operationId: getAgentReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - whatsapp.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /grants\n  method: get\n  operationId: listGrants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /grants/{id}/visibility\n  method: get\n  operationId: getGrantVisibility\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - whatsapp.manage\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /grants/{id}/visibility\n\
  \  method: put\n  operationId: setGrantVisibility\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - whatsapp.manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/wasync-app/agentic-access/wasync-app-agentic-access.yml
summary_line: 21 operations · 11 acting
tags:
- Company
- WhatsApp
- CRM
- Integration
- Bitrix24
- Pipedrive
---
