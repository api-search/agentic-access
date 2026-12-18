---
acting_count: 23
action_class_counts:
  acting: 23
  connected: 13
api_specs:
- filename: elbic-formerly-kugelaudio-browser-tokens-api-openapi.yml
  format: yaml
  label: elbic (formerly KugelAudio) Browser tokens API
  slug: elbic-formerly-kugelaudio-browser-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elbic-formerly-kugelaudio/openapi/elbic-formerly-kugelaudio-browser-tokens-api-openapi.yml
- filename: elbic-formerly-kugelaudio-dictionaries-api-openapi.yml
  format: yaml
  label: elbic (formerly KugelAudio) Dictionaries API
  slug: elbic-formerly-kugelaudio-dictionaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elbic-formerly-kugelaudio/openapi/elbic-formerly-kugelaudio-dictionaries-api-openapi.yml
- filename: elbic-formerly-kugelaudio-elevenlabs-compatible-api-openapi.yml
  format: yaml
  label: elbic (formerly KugelAudio) ElevenLabs compatible API
  slug: elbic-formerly-kugelaudio-elevenlabs-compatible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elbic-formerly-kugelaudio/openapi/elbic-formerly-kugelaudio-elevenlabs-compatible-api-openapi.yml
- filename: elbic-formerly-kugelaudio-models-api-openapi.yml
  format: yaml
  label: elbic (formerly KugelAudio) Models API
  slug: elbic-formerly-kugelaudio-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elbic-formerly-kugelaudio/openapi/elbic-formerly-kugelaudio-models-api-openapi.yml
- filename: elbic-formerly-kugelaudio-projects-api-openapi.yml
  format: yaml
  label: elbic (formerly KugelAudio) Projects API
  slug: elbic-formerly-kugelaudio-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elbic-formerly-kugelaudio/openapi/elbic-formerly-kugelaudio-projects-api-openapi.yml
- filename: elbic-formerly-kugelaudio-text-to-speech-api-openapi.yml
  format: yaml
  label: elbic (formerly KugelAudio) Text to Speech API
  slug: elbic-formerly-kugelaudio-text-to-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elbic-formerly-kugelaudio/openapi/elbic-formerly-kugelaudio-text-to-speech-api-openapi.yml
- filename: elbic-formerly-kugelaudio-voices-api-openapi.yml
  format: yaml
  label: elbic (formerly KugelAudio) Voices API
  slug: elbic-formerly-kugelaudio-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elbic-formerly-kugelaudio/openapi/elbic-formerly-kugelaudio-voices-api-openapi.yml
consequence_counts:
  read: 13
  safety-critical: 1
  write: 22
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: elbic (formerly KugelAudio) Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/projects/{project_id}/api-keys/{key_id}
operation_count: 36
overview: 'elbic (formerly KugelAudio) exposes 36 API operations that an AI agent could call, of which 23 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read, 22 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: elbic (formerly KugelAudio)
provider_slug: elbic-formerly-kugelaudio
slug: elbic-formerly-kugelaudio-agentic-access
source_filename: elbic-formerly-kugelaudio-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: generated\nsource: openapi/elbic-formerly-kugelaudio-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 36\n  by_action_class:\n    connected: 13\n    acting: 23\n  by_consequence:\n    read: 13\n    write: 22\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /11labs/v1/models\n  method: get\n  operationId: get_models_11labs_v1_models_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /11labs/v1/text-to-speech/{voice_id}\n  method: post\n  operationId: text_to_speech_11labs_v1_text_to_speech__voice_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /11labs/v1/text-to-speech/{voice_id}/stream\n  method: post\n  operationId: text_to_speech_stream_11labs_v1_text_to_speech__voice_id__stream_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /11labs/v1/voices\n  method: get\n  operationId: get_voices_11labs_v1_voices_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /11labs/v1/voices/{voice_id}\n  method: get\n  operationId: get_voice_11labs_v1_voices__voice_id__get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /11labs/v2/voices\n  method: get\n  operationId: search_voices_v2_11labs_v2_voices_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/browser-token\n  method: post\n  operationId: issue_browser_token_v1_auth_browser_token_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/back-office/pricing\n  method: get\n  operationId: get_back_office_pricing_v1_back_office_pricing_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/dictionaries\n  method: get\n  operationId: list_dictionaries_v1_dictionaries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dictionaries\n  method: post\n  operationId: create_dictionary_v1_dictionaries_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/dictionaries/{dict_id}\n  method: delete\n  operationId: delete_dictionary_v1_dictionaries__dict_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/dictionaries/{dict_id}\n  method: get\n  operationId: get_dictionary_v1_dictionaries__dict_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dictionaries/{dict_id}\n  method: patch\n  operationId: update_dictionary_v1_dictionaries__dict_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/dictionaries/{dict_id}/entries\n  method: get\n  operationId: list_entries_v1_dictionaries__dict_id__entries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dictionaries/{dict_id}/entries\n  method:\
  \ post\n  operationId: add_entry_v1_dictionaries__dict_id__entries_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/dictionaries/{dict_id}/entries\n  method: put\n  operationId: bulk_replace_entries_v1_dictionaries__dict_id__entries_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/dictionaries/{dict_id}/entries/{entry_id}\n  method: delete\n  operationId: delete_entry_v1_dictionaries__dict_id__entries__entry_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/dictionaries/{dict_id}/entries/{entry_id}\n  method: patch\n  operationId: update_entry_v1_dictionaries__dict_id__entries__entry_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/models\n  method: get\n  operationId: get_models_v1_models_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects\n  method: get\n  operationId: list_projects_v1_projects_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects\n  method: post\n  operationId: create_project_v1_projects_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}\n  method: delete\n  operationId: delete_project_v1_projects__project_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/api-keys\n  method: post\n  operationId: issue_api_key_v1_projects__project_id__api_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/api-keys/{key_id}\n  method: delete\n  operationId: revoke_api_key_v1_projects__project_id__api_keys__key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/tts/generate\n  method: post\n  operationId: generate_v1_tts_generate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/voices\n  method: get\n  operationId: get_voices_v1_voices_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/voices\n  method: post\n  operationId: create_voice_v1_voices_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/voices/{voice_id}\n  method: delete\n  operationId: delete_voice_v1_voices__voice_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/voices/{voice_id}\n  method: get\n  operationId: get_voice_by_id_v1_voices__voice_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/voices/{voice_id}\n  method: patch\n  operationId: update_voice_v1_voices__voice_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/voices/{voice_id}/avatar\n  method: put\n  operationId: upload_voice_avatar_v1_voices__voice_id__avatar_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/voices/{voice_id}/generate-sample\n  method: post\n  operationId: generate_voice_sample_v1_voices__voice_id__generate_sample_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/voices/{voice_id}/publish\n  method: post\n  operationId: publish_voice_v1_voices__voice_id__publish_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/voices/{voice_id}/references\n  method: get\n  operationId: list_voice_references_v1_voices__voice_id__references_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/voices/{voice_id}/references\n  method: post\n  operationId: upload_voice_reference_v1_voices__voice_id__references_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/voices/{voice_id}/references/{ref_id}\n  method: delete\n  operationId: delete_voice_reference_v1_voices__voice_id__references__ref_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/elbic-formerly-kugelaudio/agentic-access/elbic-formerly-kugelaudio-agentic-access.yml
summary_line: 36 operations · 23 acting · 1 human-in-the-loop
tags:
- Company
- Voice AI
- Text to Speech
- Speech Recognition
- Speech to Speech
- Audio
- Artificial Intelligence
- Voice Agents
---
