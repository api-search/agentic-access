---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 2
api_specs:
- filename: speakvora-com-feedback-api-openapi.yml
  format: yaml
  label: Speakvora Feedback API
  slug: speakvora-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakvora-com/openapi/speakvora-com-feedback-api-openapi.yml
- filename: speakvora-com-listen-api-openapi.yml
  format: yaml
  label: Speakvora Listen API
  slug: speakvora-com-listen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakvora-com/openapi/speakvora-com-listen-api-openapi.yml
- filename: speakvora-com-packs-api-openapi.yml
  format: yaml
  label: Speakvora Packs API
  slug: speakvora-com-packs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakvora-com/openapi/speakvora-com-packs-api-openapi.yml
- filename: speakvora-com-session-api-openapi.yml
  format: yaml
  label: Speakvora Session API
  slug: speakvora-com-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakvora-com/openapi/speakvora-com-session-api-openapi.yml
- filename: speakvora-com-speak-api-openapi.yml
  format: yaml
  label: Speakvora Speak API
  slug: speakvora-com-speak-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakvora-com/openapi/speakvora-com-speak-api-openapi.yml
- filename: speakvora-com-voices-api-openapi.yml
  format: yaml
  label: Speakvora Voices API
  slug: speakvora-com-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakvora-com/openapi/speakvora-com-voices-api-openapi.yml
consequence_counts:
  read: 2
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Speakvora Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Speakvora exposes 7 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Speakvora
provider_slug: speakvora-com
slug: speakvora-com-agentic-access
source_filename: speakvora-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/speakvora-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    acting: 5\n    connected: 2\n  by_consequence:\n    write: 5\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/speak\n  method: post\n  operationId: speak\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/session\n  method: post\n  operationId: createStreamSession\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/voices\n  method: get\n  operationId: listVoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/feedback\n  method: post\n  operationId: feedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/packs\n  method: get\n  operationId: listPacks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/speak#custom-voice\n\
  \  method: post\n  operationId: speakCustomVoice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/listen\n  method: post\n  operationId: listen\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/speakvora-com/agentic-access/speakvora-com-agentic-access.yml
summary_line: 7 operations · 5 acting
tags:
- Company
- Artificial Intelligence
- Voice
- Automation
- Scheduling
---
