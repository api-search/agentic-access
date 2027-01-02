---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 9
api_specs:
- filename: sedric-ai-communication-compliance-api-openapi.yml
  format: yaml
  label: Sedric AI Communication Compliance API
  slug: sedric-ai-communication-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sedric-ai/openapi/sedric-ai-communication-compliance-api-openapi.yml
- filename: sedric-ai-marketing-compliance-api-openapi.yml
  format: yaml
  label: Sedric AI Marketing Compliance API
  slug: sedric-ai-marketing-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sedric-ai/openapi/sedric-ai-marketing-compliance-api-openapi.yml
consequence_counts:
  read: 9
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Sedric AI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 21
overview: 'Sedric AI exposes 21 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 12 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Sedric AI
provider_slug: sedric-ai
slug: sedric-ai-agentic-access
source_filename: sedric-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/sedric-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    acting: 12\n    connected: 9\n  by_consequence:\n    write: 12\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /api_recording_uri\n  method: post\n  operationId: recordingUploadPull\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /async_recording_v2\n  method: post\n  operationId: recordingUploadPullAsync\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api_recording_multiple_audio\n  method: post\n  operationId: uploadRecordingMultipleAudio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api_messaging_apps\n  method: post\n  operationId: messagingApplications\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api_general\n\
  \  method: post\n  operationId: uploadGeneralText\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api_chat\n  method: post\n  operationId: uploadChat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /prod/chats/new\n  method: post\n  operationId: uploadChatV2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /video\n  method: post\n  operationId: uploadVideoPushStage1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /interactions/emails\n  method: post\n  operationId: postEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /prod/emails/new\n  method: post\n  operationId: postEmailV2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n   \
  \   - abnormal\n      - high-value\n    audit: required\n- path: /interactions_v2/\n  method: get\n  operationId: requestForMultipleInteractionsByInteractionTimePreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /interactions_by_upload_time_v2/\n  method: get\n  operationId: requestForMultipleInteractionsByInteractionUploadTimePreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /interactions_by_review_date/\n  method: get\n  operationId: requestForMultipleInteractionsByReviewTimePreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /interaction_summaries\n  method: post\n  operationId: retrieveInteractionsSummaries\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /interactions_evaluations/\n  method: get\n  operationId: requestForInteractionsEvaluations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /interactions\n  method: get\n  operationId: requestForAnInteractionDeprecated\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /interactions/\n  method: get\n  operationId: requestForMultipleInteractionsByInteractionTimeDeprecated\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /interactions_by_processed_time/\n  method: get\n  operationId: requestForMultipleInteractionsByProcessingTimeDeprecated\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /interactions_by_upload_time/\n  method: get\n  operationId: requestForMultipleInteractionsByUploadTimeDeprecated\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /update_interaction\n  method: post\n  operationId: updateInteractions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /asset_scraping\n  method: post\n  operationId: uploadAssetScrapingUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/sedric-ai/agentic-access/sedric-ai-agentic-access.yml
summary_line: 21 operations · 12 acting
tags:
- Company
- Compliance
- Artificial Intelligence
- Financial Services
- RegTech
- Marketing Compliance
- Communications Monitoring
---
