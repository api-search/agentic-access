---
acting_count: 31
action_class_counts:
  acting: 31
  connected: 23
api_specs:
- filename: tavus-conversations-api-openapi.yml
  format: yaml
  label: Tavus Conversations API
  slug: tavus-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-conversations-api-openapi.yml
- filename: tavus-documents-api-openapi.yml
  format: yaml
  label: Tavus Documents API
  slug: tavus-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-documents-api-openapi.yml
- filename: tavus-guardrails-api-openapi.yml
  format: yaml
  label: Tavus Guardrails API
  slug: tavus-guardrails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-guardrails-api-openapi.yml
- filename: tavus-objectives-api-openapi.yml
  format: yaml
  label: Tavus Objectives API
  slug: tavus-objectives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-objectives-api-openapi.yml
- filename: tavus-personas-api-openapi.yml
  format: yaml
  label: Tavus Personas API
  slug: tavus-personas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-personas-api-openapi.yml
- filename: tavus-pronunciation-dictionaries-api-openapi.yml
  format: yaml
  label: Tavus Pronunciation Dictionaries API
  slug: tavus-pronunciation-dictionaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-pronunciation-dictionaries-api-openapi.yml
- filename: tavus-replacements-api-openapi.yml
  format: yaml
  label: Tavus Replacements API
  slug: tavus-replacements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-replacements-api-openapi.yml
- filename: tavus-replicas-api-openapi.yml
  format: yaml
  label: Tavus Replicas API
  slug: tavus-replicas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-replicas-api-openapi.yml
- filename: tavus-transcriptions-api-openapi.yml
  format: yaml
  label: Tavus Transcriptions API
  slug: tavus-transcriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-transcriptions-api-openapi.yml
- filename: tavus-videos-api-openapi.yml
  format: yaml
  label: Tavus Videos API
  slug: tavus-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-videos-api-openapi.yml
- filename: tavus-voices-api-openapi.yml
  format: yaml
  label: Tavus Voices API
  slug: tavus-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-voices-api-openapi.yml
- filename: tavus-connectors-api-openapi.yml
  format: yaml
  label: Tavus Connectors API
  slug: tavus-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-connectors-api-openapi.yml
- filename: tavus-content-verification-api-openapi.yml
  format: yaml
  label: Tavus Content Verification API
  slug: tavus-content-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-content-verification-api-openapi.yml
- filename: tavus-deployments-api-openapi.yml
  format: yaml
  label: Tavus Deployments API
  slug: tavus-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-deployments-api-openapi.yml
- filename: tavus-faces-api-openapi.yml
  format: yaml
  label: Tavus Faces API
  slug: tavus-faces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-faces-api-openapi.yml
- filename: tavus-memory-stores-api-openapi.yml
  format: yaml
  label: Tavus Memory Stores API
  slug: tavus-memory-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-memory-stores-api-openapi.yml
- filename: tavus-pal-tools-api-openapi.yml
  format: yaml
  label: Tavus PAL Tools API
  slug: tavus-pal-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-pal-tools-api-openapi.yml
- filename: tavus-pals-api-openapi.yml
  format: yaml
  label: Tavus PALs API
  slug: tavus-pals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-pals-api-openapi.yml
- filename: tavus-skills-api-openapi.yml
  format: yaml
  label: Tavus Skills API
  slug: tavus-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-skills-api-openapi.yml
- filename: tavus-tools-api-openapi.yml
  format: yaml
  label: Tavus Tools API
  slug: tavus-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-tools-api-openapi.yml
- filename: tavus-lip-sync-api-openapi.yml
  format: yaml
  label: Tavus Lip Sync API
  slug: tavus-lip-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavus/openapi/tavus-lip-sync-api-openapi.yml
consequence_counts:
  read: 23
  write: 31
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Tavus Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 54
overview: 'Tavus exposes 54 API operations that an AI agent could call, of which 31 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read and 31 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tavus
provider_slug: tavus
slug: tavus-agentic-access
source_filename: tavus-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/tavus-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 54\n  by_action_class:\n    acting: 31\n    connected: 23\n  by_consequence:\n    write: 31\n    read: 23\n  human_in_the_loop_required: 0\noperations:\n- path: /v2/lipsync\n  method: post\n  operationId: createLipsync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/lipsync\n  method: get\n  operationId: listLipsyncs\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/lipsync/{lipsync_id}\n  method: get\n  operationId: getLipsync\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/lipsync/{lipsync_id}\n  method: delete\n  operationId: deleteLipsync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/replacements\n  method: post\n  operationId: createReplacement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v2/replacements\n  method: get\n  operationId: listReplacements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/replacements/{replacement_id}\n  method: get\n  operationId: getReplacement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/replacements/{replacement_id}\n  method: delete\n  operationId: deleteReplacement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/videos\n  method: get\n  operationId: listVideos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/videos\n  method: post\n  operationId: generateVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/videos/{video_id}\n  method: get\n  operationId: getVideo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/videos/{video_id}\n  method: delete\n  operationId: deleteVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/videos/{video_id}/name\n\
  \  method: patch\n  operationId: renameVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/replicas\n  method: get\n  operationId: listReplicas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/replicas\n  method: post\n  operationId: createReplica\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/replicas/{replica_id}\n  method: get\n  operationId: getReplica\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/replicas/{replica_id}\n  method: delete\n  operationId: deleteReplica\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/replicas/{replica_id}/name\n  method: patch\n  operationId: renameReplica\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/voices\n  method: get\n  operationId: getVoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v2/conversations\n  method: post\n  operationId: createConversation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/conversations\n  method: get\n  operationId: listConversations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/conversations/{conversation_id}\n  method: get\n  operationId: getConversation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/conversations/{conversation_id}\n  method: delete\n  operationId: deleteConversation\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/conversations/{conversation_id}/end\n  method: post\n  operationId: endConversation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/personas\n  method: post\n  operationId: createPersona\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/personas\n  method: get\n  operationId: listPersonas\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/personas/{persona_id}\n  method: get\n  operationId: getPersona\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/personas/{persona_id}\n  method: delete\n  operationId: deletePersona\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/personas/{persona_id}\n  method: patch\n  operationId: patchPersona\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/transcriptions\n  method: post\n  operationId: createTranscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/transcriptions\n  method: get\n  operationId: listTranscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/objectives\n  method: post\n  operationId: createObjectives\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v2/objectives\n  method: get\n  operationId: getObjectives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/objectives/{objectives_id}\n  method: get\n  operationId: getObjective\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/objectives/{objectives_id}\n  method: patch\n  operationId: patchObjective\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/objectives/{objectives_id}\n  method: delete\n  operationId: deleteObjective\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/guardrails\n  method: post\n  operationId: createGuardrails\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/guardrails\n  method: get\n  operationId: getGuardrails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/guardrails/{guardrails_id}\n  method: get\n  operationId: getGuardrail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/guardrails/{guardrails_id}\n\
  \  method: patch\n  operationId: patchGuardrails\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/guardrails/{guardrails_id}\n  method: delete\n  operationId: deleteGuardrails\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/documents\n  method: post\n  operationId: createDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v2/documents\n  method: get\n  operationId: listDocuments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/documents/{document_id}\n  method: get\n  operationId: getDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/documents/{document_id}\n  method: delete\n  operationId: deleteDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/documents/{document_id}\n  method: patch\n  operationId: patchDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/documents/{document_id}/recrawl\n  method: post\n  operationId: recrawlDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/pronunciation-dictionaries\n  method: post\n  operationId: createPronunciationDictionary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/pronunciation-dictionaries\n  method:\
  \ get\n  operationId: listPronunciationDictionaries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/pronunciation-dictionaries/{dictionary_id}\n  method: get\n  operationId: getPronunciationDictionary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/pronunciation-dictionaries/{dictionary_id}\n  method: patch\n  operationId: patchPronunciationDictionary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/pronunciation-dictionaries/{dictionary_id}\n  method: delete\n  operationId: deletePronunciationDictionary\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/transcriptions/{transcription_id}\n  method: get\n  operationId: getTranscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/transcriptions/{transcription_id}\n  method: delete\n  operationId: deleteTranscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/tavus/agentic-access/tavus-agentic-access.yml
summary_line: 54 operations · 31 acting
tags:
- Artificial Intelligence
- Generative AI
- Video
- Conversational AI
- Avatars
- Replicas
- Personalization
- Real-Time
- CVI
- Webhook
---
