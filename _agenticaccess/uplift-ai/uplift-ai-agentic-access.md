---
acting_count: 38
action_class_counts:
  acting: 38
  connected: 30
api_specs:
- filename: uplift-ai-assistants-api-openapi.yml
  format: yaml
  label: Uplift AI Assistants API
  slug: uplift-ai-assistants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplift-ai/openapi/uplift-ai-assistants-api-openapi.yml
- filename: uplift-ai-authoring-an-assistant-api-openapi.yml
  format: yaml
  label: Uplift AI Authoring an assistant API
  slug: uplift-ai-authoring-an-assistant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplift-ai/openapi/uplift-ai-authoring-an-assistant-api-openapi.yml
- filename: uplift-ai-campaign-outcomes-api-openapi.yml
  format: yaml
  label: Uplift AI Campaign outcomes API
  slug: uplift-ai-campaign-outcomes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplift-ai/openapi/uplift-ai-campaign-outcomes-api-openapi.yml
- filename: uplift-ai-campaigns-api-openapi.yml
  format: yaml
  label: Uplift AI Campaigns API
  slug: uplift-ai-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplift-ai/openapi/uplift-ai-campaigns-api-openapi.yml
- filename: uplift-ai-contacts-api-openapi.yml
  format: yaml
  label: Uplift AI Contacts API
  slug: uplift-ai-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplift-ai/openapi/uplift-ai-contacts-api-openapi.yml
- filename: uplift-ai-google-sheet-sources-api-openapi.yml
  format: yaml
  label: Uplift AI Google Sheet sources API
  slug: uplift-ai-google-sheet-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplift-ai/openapi/uplift-ai-google-sheet-sources-api-openapi.yml
- filename: uplift-ai-integrations-delivery-health-api-openapi.yml
  format: yaml
  label: Uplift AI Integrations & delivery health API
  slug: uplift-ai-integrations-delivery-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplift-ai/openapi/uplift-ai-integrations-delivery-health-api-openapi.yml
- filename: uplift-ai-sessions-call-records-api-openapi.yml
  format: yaml
  label: Uplift AI Sessions & call records API
  slug: uplift-ai-sessions-call-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplift-ai/openapi/uplift-ai-sessions-call-records-api-openapi.yml
- filename: uplift-ai-starting-a-conversation-api-openapi.yml
  format: yaml
  label: Uplift AI Starting a conversation API
  slug: uplift-ai-starting-a-conversation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplift-ai/openapi/uplift-ai-starting-a-conversation-api-openapi.yml
- filename: uplift-ai-synthesis-api-openapi.yml
  format: yaml
  label: Uplift AI Synthesis API
  slug: uplift-ai-synthesis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplift-ai/openapi/uplift-ai-synthesis-api-openapi.yml
- filename: uplift-ai-transcribe-api-openapi.yml
  format: yaml
  label: Uplift AI Transcribe API
  slug: uplift-ai-transcribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplift-ai/openapi/uplift-ai-transcribe-api-openapi.yml
consequence_counts:
  read: 30
  safety-critical: 1
  write: 37
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Uplift AI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /realtime-assistants/{realtimeAssistantId}/call
operation_count: 68
overview: 'Uplift AI exposes 68 API operations that an AI agent could call, of which 38 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 30 read, 37 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Uplift AI
provider_slug: uplift-ai
slug: uplift-ai-agentic-access
source_filename: uplift-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/uplift-ai-tts-openapi.yml, openapi/uplift-ai-voice-agents-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 68\n  by_action_class:\n    acting: 38\n    connected: 30\n  by_consequence:\n    write: 37\n    read: 30\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /synthesis/phrase-replacement-config\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /synthesis/phrase-replacement-config\n  method: get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /synthesis/phrase-replacement-config/{configId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /synthesis/phrase-replacement-config/{configId}\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transcribe/speech-to-text\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /synthesis/stream-audio/{mediaId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /synthesis/text-to-speech-async\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /synthesis/text-to-speech/stream-async\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /synthesis/text-to-speech/stream\n  method: post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /synthesis/text-to-speech\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /realtime-assistants\n  method: post\n  operationId: createRealtimeAssistant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /realtime-assistants\n  method: get\n  operationId:\
  \ listRealtimeAssistants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /realtime-assistants/{realtimeAssistantId}\n  method: get\n  operationId: getRealtimeAssistant\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /realtime-assistants/{realtimeAssistantId}\n  method: post\n  operationId: updateRealtimeAssistant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /realtime-assistants/{realtimeAssistantId}\n  method: delete\n  operationId: deleteRealtimeAssistant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /realtime-assistants/{realtimeAssistantId}/publish\n  method: post\n  operationId: publishRealtimeAssistant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /realtime-assistants/{realtimeAssistantId}/versions\n  method: get\n  operationId: listAssistantVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /realtime-assistants/{realtimeAssistantId}/metadata\n  method: get\n  operationId: getAssistantPublishState\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /realtime-assistants/builds\n  method: post\n  operationId: startAssistantBuild\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /realtime-assistants/builds/status/{buildId}\n  method: get\n  operationId: getAssistantBuildStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /realtime-assistants/builds/{assistantId}/simulate\n  method: post\n  operationId: simulateAssistantBuild\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /realtime-assistants/builds/{assistantId}/refine\n  method: post\n  operationId: refineAssistantBuild\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /realtime-assistants/builds/{assistantId}\n  method: get\n  operationId: getAssistantBuild\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /realtime-assistants/{realtimeAssistantId}/session\n  method: post\n  operationId: createAssistantSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /realtime-assistants/{realtimeAssistantId}/public-session\n  method: post\n  operationId: createPublicSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /realtime-assistants/adhoc/session\n  method: post\n  operationId: createAdhocSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /realtime-assistants/{realtimeAssistantId}/call\n  method: post\n  operationId: createAssistantCall\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /realtime-assistants/{realtimeAssistantId}/sessions\n  method: get\n  operationId: listAssistantSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /realtime-assistants/sessions/{sessionId}\n  method: get\n  operationId: getSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /realtime-assistants/sessions/{sessionId}/detail\n  method: get\n  operationId: getSessionDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /realtime-assistants/sessions/{sessionId}/listen\n  method: post\n  operationId: listenToSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns\n  method: post\n  operationId: createCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns\n  method: get\n  operationId: listCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /campaigns/{campaignId}\n  method: get\n  operationId: getCampaign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{campaignId}\n  method: patch\n  operationId: updateCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaignId}/contacts\n  method: post\n  operationId: appendCampaignContacts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaignId}/schedule\n  method:\
  \ post\n  operationId: scheduleCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaignId}/launch\n  method: post\n  operationId: launchCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/contacts/cancel\n  method: post\n  operationId: cancelProjectContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /campaigns/{campaignId}/contacts/cancel\n  method: post\n  operationId: cancelCampaignContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaignId}/pause\n  method: post\n  operationId: pauseCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaignId}/resume\n  method: post\n  operationId: resumeCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n  \
  \    max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaignId}/close\n  method: post\n  operationId: closeCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaignId}/stats\n  method: get\n  operationId: getCampaignStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{campaignId}/results\n  method: get\n  operationId: getCampaignResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{campaignId}/calls\n\
  \  method: get\n  operationId: listCampaignCalls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{campaignId}/callbacks\n  method: get\n  operationId: listCampaignCallbacks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/callbacks/{callbackId}\n  method: patch\n  operationId: updateCallbackStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/callbacks/{callbackId}/notes\n  method: post\n  operationId: addCallbackNote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{campaignId}/conversions\n  method: get\n  operationId: listCampaignConversions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contact-lists/uploads\n  method: post\n  operationId: uploadContactFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contact-lists/uploads/{uploadId}/preview\n  method: post\n  operationId: previewContactUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contact-lists\n  method: post\n  operationId: createContactList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contact-lists\n  method: get\n  operationId: listContactLists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contact-lists/{listId}\n  method: get\n  operationId: getContactList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contact-lists/{listId}/contacts\n\
  \  method: get\n  operationId: listContactListContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contact-sources\n  method: post\n  operationId: createContactSource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contact-sources\n  method: get\n  operationId: listContactSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contact-sources/{sourceId}\n  method: get\n  operationId: getContactSource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /contact-sources/preview\n  method: post\n  operationId: previewContactSource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contact-sources/{sourceId}/preview\n  method: post\n  operationId: previewRegisteredContactSource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connections\n  method: post\n  operationId: createConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connections\n  method: get\n  operationId: listConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /connections/{connectionId}\n  method: get\n  operationId: getConnection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connections/{connectionId}\n  method: post\n  operationId: updateConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connections/{connectionId}/health\n  method: post\n  operationId: checkConnectionHealth\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n   \
  \ audit: required\n- path: /connections/{connectionId}/calendars\n  method: get\n  operationId: listConnectionCalendars\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /realtime-assistants/webhook-failures\n  method: get\n  operationId: listWebhookFailures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/uplift-ai/agentic-access/uplift-ai-agentic-access.yml
summary_line: 68 operations · 38 acting · 1 human-in-the-loop
tags:
- Company
- Text-to-Speech
- Voice AI
- AI Calling
- Urdu
- Speech-to-Text
- Voice Agents
- Pakistan
---
