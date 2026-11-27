---
acting_count: 32
action_class_counts:
  acting: 32
  connected: 16
api_specs:
- filename: convai-com-characters-api-openapi.yml
  format: yaml
  label: Convai Characters API
  slug: convai-com-characters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convai-com/openapi/convai-com-characters-api-openapi.yml
- filename: convai-com-chat-history-api-openapi.yml
  format: yaml
  label: Convai Chat History API
  slug: convai-com-chat-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convai-com/openapi/convai-com-chat-history-api-openapi.yml
- filename: convai-com-custom-llm-api-openapi.yml
  format: yaml
  label: Convai Custom LLM API
  slug: convai-com-custom-llm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convai-com/openapi/convai-com-custom-llm-api-openapi.yml
- filename: convai-com-evaluation-api-openapi.yml
  format: yaml
  label: Convai Evaluation API
  slug: convai-com-evaluation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convai-com/openapi/convai-com-evaluation-api-openapi.yml
- filename: convai-com-interaction-api-openapi.yml
  format: yaml
  label: Convai Interaction API
  slug: convai-com-interaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convai-com/openapi/convai-com-interaction-api-openapi.yml
- filename: convai-com-knowledge-bank-api-openapi.yml
  format: yaml
  label: Convai Knowledge Bank API
  slug: convai-com-knowledge-bank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convai-com/openapi/convai-com-knowledge-bank-api-openapi.yml
- filename: convai-com-narrative-api-openapi.yml
  format: yaml
  label: Convai Narrative API
  slug: convai-com-narrative-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convai-com/openapi/convai-com-narrative-api-openapi.yml
- filename: convai-com-streaming-api-openapi.yml
  format: yaml
  label: Convai Streaming API
  slug: convai-com-streaming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convai-com/openapi/convai-com-streaming-api-openapi.yml
- filename: convai-com-tts-api-openapi.yml
  format: yaml
  label: Convai TTS API
  slug: convai-com-tts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convai-com/openapi/convai-com-tts-api-openapi.yml
- filename: convai-com-app-api-openapi.yml
  format: yaml
  label: Convai App API
  slug: convai-com-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convai-com/openapi/convai-com-app-api-openapi.yml
- filename: convai-com-disconnect-api-openapi.yml
  format: yaml
  label: Convai Disconnect API
  slug: convai-com-disconnect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convai-com/openapi/convai-com-disconnect-api-openapi.yml
- filename: convai-com-healthz-api-openapi.yml
  format: yaml
  label: Convai Healthz API
  slug: convai-com-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convai-com/openapi/convai-com-healthz-api-openapi.yml
- filename: convai-com-latency-api-openapi.yml
  format: yaml
  label: Convai Latency API
  slug: convai-com-latency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convai-com/openapi/convai-com-latency-api-openapi.yml
consequence_counts:
  read: 16
  write: 32
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Convai Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 48
overview: 'Convai exposes 48 API operations that an AI agent could call, of which 32 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read and 32 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Convai
provider_slug: convai-com
slug: convai-com-agentic-access
source_filename: convai-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/convai-com-app-api-openapi.yml, openapi/convai-com-characters-api-openapi.yml,\n  openapi/convai-com-chat-history-api-openapi.yml, openapi/convai-com-custom-llm-api-openapi.yml,\n  openapi/convai-com-disconnect-api-openapi.yml, openapi/convai-com-evaluation-api-openapi.yml,\n  openapi/convai-com-healthz-api-openapi.yml, openapi/convai-com-interaction-api-openapi.yml,\n  openapi/convai-com-knowledge-bank-api-openapi.yml, openapi/convai-com-latency-api-openapi.yml,\n  openapi/convai-com-narrative-api-openapi.yml, openapi/convai-com-streaming-api-openapi.yml,\n  openapi/convai-com-tts-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 48\n  by_action_class:\n    acting: 32\n\
  \    connected: 16\n  by_consequence:\n    write: 32\n    read: 16\n  human_in_the_loop_required: 0\noperations:\n- path: /analyze-actions-contract\n  method: post\n  operationId: analyze_actions_contract_analyze_actions_contract_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /inspect-effective-prompt\n  method: post\n  operationId: inspect_effective_prompt_for_mindview_inspect_effective_prompt_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /group-chat/describe-image\n  method: post\n  operationId: group_chat_describe_image_group_chat_describe_image_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connect/describe-image\n  method: post\n  operationId: group_chat_describe_image_connect_describe_image_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connect/group-chat/attachments/capabilities\n  method: get\n  operationId: group_chat_media_capabilities_connect_group_chat_attachments_capabilities_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connect/group-chat/attachments\n\
  \  method: post\n  operationId: group_chat_media_upload_connect_group_chat_attachments_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connect/group-chat/attachments/{attachment_id}\n  method: get\n  operationId: group_chat_media_status_connect_group_chat_attachments__attachment_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connect/group-chat/attachments/{attachment_id}/cancel\n  method: post\n  operationId: group_chat_media_cancel_connect_group_chat_attachments__attachment_id__cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connect\n  method: post\n  operationId: rtvi_connect_connect_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /published-chat/connect\n  method: post\n  operationId: published_chat_connect_published_chat_connect_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /character/custom-features\n  method: post\n  operationId: update_character_custom_features_character_custom_features_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /character/language-hardening\n  method: get\n  operationId: get_character_language_hardening_character_language_hardening_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /character/create\n  method: post\n  operationId: createCharacter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /character/get\n  method: post\n  operationId: getCharacter\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /character/update\n  method: post\n  operationId: updateCharacter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /character/list\n  method: post\n  operationId: listCharacters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /character/delete\n  method: post\n  operationId: deleteCharacter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /user/clone_character\n  method: post\n  operationId: cloneCharacter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /character/chat-history/list-sessions\n  method: post\n  operationId: listSessions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /character/chat-history/get-session\n  method: post\n  operationId: getSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /custom-llm/register\n  method: post\n  operationId: registerCustomLLM\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /custom-llm/update\n  method: post\n  operationId: updateCustomLLM\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /custom-llm/deregister\n  method: post\n  operationId: deregisterCustomLLM\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n  \
  \  subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /custom-llm/list\n  method: post\n  operationId: listCustomLLMs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /disconnect\n  method: post\n  operationId: disconnect_session_disconnect_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /evaluation/evaluate-session\n  method: post\n  operationId: evaluateSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /healthz\n  method: get\n  operationId: health_check_healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /character/getResponse\n  method: post\n  operationId: getCharacterResponse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /character/knowledge-bank/upload\n  method: post\n  operationId: uploadKnowledgeBank\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /character/knowledge-bank/update\n\
  \  method: post\n  operationId: updateKnowledgeBank\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /character/knowledge-bank/list\n  method: post\n  operationId: listKnowledgeBank\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /character/knowledge-bank/delete\n  method: post\n  operationId: deleteKnowledgeBank\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /turn_event\n  method: post\n  operationId: turn_event_turn_event_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /character/toggle-is-narrative-driven\n  method: post\n  operationId: toggleNarrativeDriven\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /character/narrative/create-section\n  method: post\n  operationId: createSection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /character/narrative/edit-section\n  method: post\n  operationId: editSection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /character/narrative/get-section\n  method: post\n  operationId: getSection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /character/narrative/list-sections\n  method: post\n  operationId: listSections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /character/narrative/delete-section\n  method: post\n  operationId: deleteSection\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /character/narrative/create-trigger\n  method: post\n  operationId: createTrigger\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /character/narrative/update-trigger\n  method: post\n  operationId: updateTrigger\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /character/narrative/get-trigger\n  method:\
  \ post\n  operationId: getTrigger\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /character/narrative/list-triggers\n  method: post\n  operationId: listTriggers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /character/narrative/delete-trigger\n  method: post\n  operationId: deleteTrigger\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stream\n  method: get\n  operationId: openTranscriptionStream\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /tts\n  method: post\n  operationId: synthesizeSpeech\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tts/get_available_voices\n  method: get\n  operationId: listVoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tts/get_available_languages\n  method: get\n  operationId: listLanguages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/convai-com/agentic-access/convai-com-agentic-access.yml
summary_line: 48 operations · 32 acting
tags:
- Artificial Intelligence
- Conversational AI
- Characters
- NPCs
- Virtual Worlds
- Games
- Avatars
- Speech
- Text-to-Speech
- WebRTC
---
