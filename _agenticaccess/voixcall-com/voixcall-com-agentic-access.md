---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 12
api_specs:
- filename: voixcall-com-account-api-openapi.yml
  format: yaml
  label: VoixCall Account API
  slug: voixcall-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voixcall-com/openapi/voixcall-com-account-api-openapi.yml
- filename: voixcall-com-calls-api-openapi.yml
  format: yaml
  label: VoixCall Calls API
  slug: voixcall-com-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voixcall-com/openapi/voixcall-com-calls-api-openapi.yml
- filename: voixcall-com-contacts-api-openapi.yml
  format: yaml
  label: VoixCall Contacts API
  slug: voixcall-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voixcall-com/openapi/voixcall-com-contacts-api-openapi.yml
- filename: voixcall-com-credits-api-openapi.yml
  format: yaml
  label: VoixCall Credits API
  slug: voixcall-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voixcall-com/openapi/voixcall-com-credits-api-openapi.yml
- filename: voixcall-com-messages-api-openapi.yml
  format: yaml
  label: VoixCall Messages API
  slug: voixcall-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voixcall-com/openapi/voixcall-com-messages-api-openapi.yml
- filename: voixcall-com-numbers-api-openapi.yml
  format: yaml
  label: VoixCall Numbers API
  slug: voixcall-com-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voixcall-com/openapi/voixcall-com-numbers-api-openapi.yml
- filename: voixcall-com-rates-api-openapi.yml
  format: yaml
  label: VoixCall Rates API
  slug: voixcall-com-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voixcall-com/openapi/voixcall-com-rates-api-openapi.yml
- filename: voixcall-com-sign-up-api-openapi.yml
  format: yaml
  label: VoixCall Sign up API
  slug: voixcall-com-sign-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voixcall-com/openapi/voixcall-com-sign-up-api-openapi.yml
- filename: voixcall-com-transcripts-api-openapi.yml
  format: yaml
  label: VoixCall Transcripts API
  slug: voixcall-com-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voixcall-com/openapi/voixcall-com-transcripts-api-openapi.yml
consequence_counts:
  read: 12
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: VoixCall Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 20
overview: 'VoixCall exposes 20 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: VoixCall
provider_slug: voixcall-com
slug: voixcall-com-agentic-access
source_filename: voixcall-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/voixcall-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    acting: 8\n    connected: 12\n  by_consequence:\n    write: 8\n    read: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /agent/sign-up\n  method: post\n  operationId: agent-sign-up\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/verify\n  method: post\n  operationId: agent-verify\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/email-code\n  method: post\n  operationId: email-code-sign-in\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/email-code/verify\n  method: post\n  operationId: email-code-verify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /caller-id\n  method: get\n  operationId: get-caller-id\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - numbers:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calls\n  method: get\n  operationId: list-calls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - calls:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calls\n  method: post\n  operationId: create-call\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - calls:place\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /calls/{id}\n  method: get\n  operationId: get-call\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - calls:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /calls/{id}/end\n  method: post\n  operationId: end-call\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - calls:place\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /calls/{id}/transcript\n  method: get\n  operationId: get-call-transcript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - transcripts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calls/{id}/transcript\n  method: post\n  operationId: request-call-transcript\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - calls:place\n    - transcripts:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /contacts\n  method: get\n  operationId: search-contacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - contacts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /credits/balance\n  method: get\n  operationId: get-balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - credits:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /credits/transactions\n  method: get\n  operationId: list-transactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - credits:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method: get\n  operationId: get-me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /messages\n  method: get\n  operationId: list-messages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - messages:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /messages/threads\n  method: get\n  operationId: list-message-threads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - messages:history\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /numbers\n  method: get\n  operationId: list-numbers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - numbers:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quotes\n  method: post\n  operationId: create-quote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - calls:place\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rates\n  method: get\n  operationId: get-rate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - rates:read\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/voixcall-com/agentic-access/voixcall-com-agentic-access.yml
summary_line: 20 operations · 8 acting
tags:
- Company
- Telephony
- International Calls
- Software-as-a-Service
- Communications
---
