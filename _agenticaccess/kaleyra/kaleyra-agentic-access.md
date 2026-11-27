---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 3
api_specs:
- filename: kaleyra-messages-api-openapi.yml
  format: yaml
  label: Kaleyra Messages API
  slug: kaleyra-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaleyra/openapi/kaleyra-messages-api-openapi.yml
- filename: kaleyra-verify-api-openapi.yml
  format: yaml
  label: Kaleyra Verify API
  slug: kaleyra-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaleyra/openapi/kaleyra-verify-api-openapi.yml
- filename: kaleyra-video-api-openapi.yml
  format: yaml
  label: Kaleyra Video API
  slug: kaleyra-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaleyra/openapi/kaleyra-video-api-openapi.yml
- filename: kaleyra-voice-api-openapi.yml
  format: yaml
  label: Kaleyra Voice API
  slug: kaleyra-voice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaleyra/openapi/kaleyra-voice-api-openapi.yml
consequence_counts:
  physical: 2
  read: 3
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Kaleyra Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/{sid}/verify
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/{sid}/messages
operation_count: 7
overview: 'Kaleyra exposes 7 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read, 2 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Kaleyra
provider_slug: kaleyra
slug: kaleyra-agentic-access
source_filename: kaleyra-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/kaleyra-messages-api-openapi.yml, openapi/kaleyra-verify-api-openapi.yml, openapi/kaleyra-video-api-openapi.yml,\n  openapi/kaleyra-voice-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    acting: 4\n    connected: 3\n  by_consequence:\n    physical: 2\n    read: 3\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v2/{sid}/messages\n  method: post\n  operationId: sendMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/{sid}/messages\n  method: get\n  operationId: listMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{sid}/messages/{message_id}\n  method: get\n  operationId: getMessageStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{sid}/verify\n  method: post\n  operationId: generateOtp\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{sid}/verify/validate\n  method: get\n  operationId: validateOtp\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/rooms\n  method: post\n  operationId: createVideoRoom\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{sid}/voice/click-to-call\n  method: post\n  operationId: clickToCall\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/kaleyra/agentic-access/kaleyra-agentic-access.yml
summary_line: 7 operations · 4 acting
tags:
- CPaaS
- Messaging
- SMS
- WhatsApp
- Voice
- OTP
- India
---
