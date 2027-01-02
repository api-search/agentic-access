---
acting_count: 3
action_class_counts:
  acting: 3
api_specs:
- filename: gridspace-conversations-api-openapi.yml
  format: yaml
  label: Gridspace Conversations API
  slug: gridspace-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gridspace/openapi/gridspace-conversations-api-openapi.yml
- filename: gridspace-check-deprecation-api-openapi.yml
  format: yaml
  label: Gridspace Check Deprecation API
  slug: gridspace-check-deprecation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gridspace/openapi/gridspace-check-deprecation-api-openapi.yml
- filename: gridspace-sms-api-openapi.yml
  format: yaml
  label: Gridspace SMS API
  slug: gridspace-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gridspace/openapi/gridspace-sms-api-openapi.yml
consequence_counts:
  physical: 1
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Gridspace Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/send-sms
operation_count: 3
overview: 'Gridspace exposes 3 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 write and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Gridspace
provider_slug: gridspace
slug: gridspace-agentic-access
source_filename: gridspace-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/gridspace-check-deprecation-api-openapi.yml, openapi/gridspace-conversations-api-openapi.yml,\n  openapi/gridspace-sms-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    acting: 3\n  by_consequence:\n    write: 2\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/check-deprecation\n  method: post\n  operationId: check_component_deprecation_v1_check_deprecation_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/conversations/{call_id}\n  method: delete\n  operationId: api_delete_conversation_v1_conversations__call_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/send-sms\n  method: post\n  operationId: send_sms_v1_send_sms_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/gridspace/agentic-access/gridspace-agentic-access.yml
summary_line: 3 operations · 3 acting
tags:
- Company
- Voice AI
- Conversational AI
- Voice Agents
- Speech Recognition
- Telephony
- SMS
- Contact Center
- Regulated Industries
- Healthcare
---
