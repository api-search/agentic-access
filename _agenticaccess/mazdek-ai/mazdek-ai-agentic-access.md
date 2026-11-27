---
acting_count: 22
action_class_counts:
  acting: 22
  connected: 19
api_specs:
- filename: mazdek-ai-account-limits-webhooks-api-openapi.yml
  format: yaml
  label: Mazdek AI Account, limits & webhooks API
  slug: mazdek-ai-account-limits-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mazdek-ai/openapi/mazdek-ai-account-limits-webhooks-api-openapi.yml
- filename: mazdek-ai-songs-stran-api-openapi.yml
  format: yaml
  label: Mazdek AI Songs (Stran) API
  slug: mazdek-ai-songs-stran-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mazdek-ai/openapi/mazdek-ai-songs-stran-api-openapi.yml
- filename: mazdek-ai-speech-to-text-asr-api-openapi.yml
  format: yaml
  label: Mazdek AI Speech-to-Text (ASR) API
  slug: mazdek-ai-speech-to-text-asr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mazdek-ai/openapi/mazdek-ai-speech-to-text-asr-api-openapi.yml
- filename: mazdek-ai-spell-check-rastniv-s-api-openapi.yml
  format: yaml
  label: Mazdek AI Spell check (Rastnivîs) API
  slug: mazdek-ai-spell-check-rastniv-s-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mazdek-ai/openapi/mazdek-ai-spell-check-rastniv-s-api-openapi.yml
- filename: mazdek-ai-text-to-speech-tts-api-openapi.yml
  format: yaml
  label: Mazdek AI Text-to-Speech (TTS) API
  slug: mazdek-ai-text-to-speech-tts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mazdek-ai/openapi/mazdek-ai-text-to-speech-tts-api-openapi.yml
- filename: mazdek-ai-translation-api-openapi.yml
  format: yaml
  label: Mazdek AI Translation API
  slug: mazdek-ai-translation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mazdek-ai/openapi/mazdek-ai-translation-api-openapi.yml
- filename: mazdek-ai-chat-completions-api-openapi.yml
  format: yaml
  label: Mazdek AI Chat Completions API
  slug: mazdek-ai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mazdek-ai/openapi/mazdek-ai-chat-completions-api-openapi.yml
consequence_counts:
  read: 19
  write: 22
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Mazdek AI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 41
overview: 'Mazdek AI exposes 41 API operations that an AI agent could call, of which 22 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read and 22 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Mazdek AI
provider_slug: mazdek-ai
slug: mazdek-ai-agentic-access
source_filename: mazdek-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/mazdek-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 41\n  by_action_class:\n    connected: 19\n    acting: 22\n  by_consequence:\n    read: 19\n    write: 22\n  human_in_the_loop_required: 0\noperations:\n- path: /api/tts/voices\n  method: get\n  operationId: listKurmanciVoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tts/samples/{voice_id}\n  method: get\n  operationId: previewVoiceSample\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tts/generate\n\
  \  method: post\n  operationId: generateKurmanciSpeech\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tts/multilingual/voices\n  method: get\n  operationId: listMultilingualVoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tts/stream\n  method: post\n  operationId: streamSpeech\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tts/jobs\n  method: post\n  operationId: createLongTTSJob\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tts/jobs/{tts_job_id}\n  method: get\n  operationId: getTTSJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tts/jobs/{tts_job_id}/stream\n  method: get\n  operationId: tTSJobProgressSSE\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tts/jobs/{tts_job_id}/cancel\n  method: post\n  operationId: cancelTTSJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tts/limits\n  method: get\n  operationId: tTSLimits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/jobs\n  method: post\n  operationId: transcribeKurmanciAudio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/jobs/url\n  method: post\n  operationId: transcribeFromURL\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/jobs/{job_id}\n\
  \  method: get\n  operationId: getJobStatusResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/jobs/{job_id}\n  method: delete\n  operationId: deleteJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/jobs/{job_id}/stream\n  method: get\n  operationId: jobProgressSSE\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/jobs/precheck\n  method: post\n  operationId: precheckUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/jobs/active\n  method: get\n  operationId: activeJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/jobs/{job_id}/cancel\n  method: post\n  operationId: cancelJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/chat/v2\n  method: post\n  operationId: chatCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/chat/v2/stream\n  method: post\n  operationId: chatCompletionStream\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/translate\n  method: post\n  operationId: translateText\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/translate/segments\n  method: post\n  operationId: translateSegmentsBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/translate/summarize\n  method: post\n  operationId: summarizeExplain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/translate/languages\n  method: get\n  operationId: listSupportedLanguages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/translate/limits\n  method: get\n  operationId: translationLimits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/spellcheck\n  method: post\n  operationId: checkSpelling\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/spellcheck/diacritics\n  method: post\n  operationId: completeDiacritics\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/spellcheck/grammar\n  method: post\n  operationId: grammarSuggestionsAI\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/spellcheck/languages\n\
  \  method: get\n  operationId: listLanguages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/spellcheck/dictionary\n  method: get\n  operationId: listDictionaryWords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/spellcheck/dictionary\n  method: post\n  operationId: addDictionaryWord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/spellcheck/dictionary\n  method: delete\n  operationId: removeDictionaryWord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/songs\n  method: post\n  operationId: createSong\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/songs\n  method: get\n  operationId: listMySongs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/songs/{song_id}\n  method: get\n  operationId: getSongStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/songs/{song_id}\n  method: delete\n  operationId: deleteSong\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/songs/{song_id}/audio\n  method: get\n  operationId: downloadAudio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/songs/lyrics\n  method: post\n  operationId: writeLyricsWithMazdekAI\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/keys/limits\n  method: get\n  operationId: aPILimits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/keys/rates\n  method: get\n  operationId: aPIPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/keys/webhook-deliveries\n  method: get\n  operationId: webhookDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/mazdek-ai/agentic-access/mazdek-ai-agentic-access.yml
summary_line: 41 operations · 22 acting
tags:
- Artificial Intelligence
- Kurdish
- Translation
- Speech
- Voice
---
