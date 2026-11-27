---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 1
api_specs:
- filename: lalal-ai-batch-stem-separation-api-openapi.yml
  format: yaml
  label: LALAL.AI Batch Stem Separation API
  slug: lalal-ai-batch-stem-separation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lalal-ai/openapi/lalal-ai-batch-stem-separation-api-openapi.yml
- filename: lalal-ai-common-api-openapi.yml
  format: yaml
  label: LALAL.AI Common API
  slug: lalal-ai-common-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lalal-ai/openapi/lalal-ai-common-api-openapi.yml
- filename: lalal-ai-stem-separation-api-openapi.yml
  format: yaml
  label: LALAL.AI Stem Separation API
  slug: lalal-ai-stem-separation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lalal-ai/openapi/lalal-ai-stem-separation-api-openapi.yml
- filename: lalal-ai-voice-change-api-openapi.yml
  format: yaml
  label: LALAL.AI Voice Change API
  slug: lalal-ai-voice-change-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lalal-ai/openapi/lalal-ai-voice-change-api-openapi.yml
consequence_counts:
  read: 1
  write: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: LALAL.AI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'LALAL.AI exposes 15 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read and 14 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: LALAL.AI
provider_slug: lalal-ai
slug: lalal-ai-agentic-access
source_filename: lalal-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/lalal-ai-batch-stem-separation-api-openapi.yml, openapi/lalal-ai-common-api-openapi.yml,\n  openapi/lalal-ai-stem-separation-api-openapi.yml, openapi/lalal-ai-voice-change-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    acting: 14\n    connected: 1\n  by_consequence:\n    write: 14\n    read: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/split/batch/stem_separator/\n  method: post\n  operationId: batch_split_split_batch_enhanced\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/split/batch/demuser/\n  method: post\n  operationId: batch_split_split_batch_demuser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/split/batch/voice_clean/\n  method: post\n  operationId: batch_split_split_batch_voice_clean\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/upload/\n  method: post\n  operationId: upload_upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/check/\n  method: post\n  operationId: check_check\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/cancel/\n  method: post\n  operationId: cancel_cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/cancel/all/\n  method: post\n  operationId: cancel_cancel_all\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/delete/\n  method: post\n  operationId: delete_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/limits/minutes_left/\n  method: post\n  operationId: limits_get_minutes_left\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/split/stem_separator/\n  method: post\n  operationId: split_split_enhanced\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/split/demuser/\n  method: post\n  operationId: split_split_demuser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/split/voice_clean/\n  method: post\n  operationId: split_split_voice_clean\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/split/multistem/\n  method: post\n  operationId: split_split_multistem\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/change_voice/\n  method: post\n  operationId: change_voice_change_voice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/voice_packs/list/\n  method: post\n  operationId: voice_packs_list_packs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n"
source_yaml_url: https://artifacts.apis.io/lalal-ai/agentic-access/lalal-ai-agentic-access.yml
summary_line: 15 operations · 14 acting
tags:
- Artificial Intelligence
- Audio
- Audio Processing
- Stem Separation
- Vocal Removal
- Voice Cleaning
- Voice Cloning
- Voice Changer
- Music
- Machine Learning
- Digital Signal Processing
---
