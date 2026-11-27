---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 11
api_specs:
- filename: itsconvo-com-ai-generation-api-openapi.yml
  format: yaml
  label: Convo AI Generation API
  slug: itsconvo-com-ai-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsconvo-com/openapi/itsconvo-com-ai-generation-api-openapi.yml
- filename: itsconvo-com-calendar-api-openapi.yml
  format: yaml
  label: Convo Calendar API
  slug: itsconvo-com-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsconvo-com/openapi/itsconvo-com-calendar-api-openapi.yml
- filename: itsconvo-com-contacts-api-openapi.yml
  format: yaml
  label: Convo Contacts API
  slug: itsconvo-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsconvo-com/openapi/itsconvo-com-contacts-api-openapi.yml
- filename: itsconvo-com-conversations-api-openapi.yml
  format: yaml
  label: Convo Conversations API
  slug: itsconvo-com-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsconvo-com/openapi/itsconvo-com-conversations-api-openapi.yml
- filename: itsconvo-com-user-api-openapi.yml
  format: yaml
  label: Convo User API
  slug: itsconvo-com-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsconvo-com/openapi/itsconvo-com-user-api-openapi.yml
- filename: itsconvo-com-webhooks-api-openapi.yml
  format: yaml
  label: Convo Webhooks API
  slug: itsconvo-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsconvo-com/openapi/itsconvo-com-webhooks-api-openapi.yml
consequence_counts:
  read: 11
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Convo Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 20
overview: 'Convo exposes 20 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Convo
provider_slug: itsconvo-com
slug: itsconvo-com-agentic-access
source_filename: itsconvo-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/itsconvo-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 11\n    acting: 9\n  by_consequence:\n    read: 11\n    write: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/conversations\n  method: get\n  operationId: listConversations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/conversations/{id}/transcript\n  method: get\n  operationId: getTranscript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /api/v1/conversations/{id}/keypoints\n  method: get\n  operationId: getKeypoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/conversations/{id}/keypoints\n  method: post\n  operationId: generateKeypoints\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/conversations/{id}/feedback\n  method: get\n  operationId: getFeedback\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/conversations/{id}/feedback\n  method: post\n  operationId: generateFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/conversations/{id}/query\n  method: post\n  operationId: queryConversation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/conversations/{id}/email\n  method: post\n  operationId: generateEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/conversations/{id}/share\n  method: post\n  operationId: shareConversation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/conversations/{id}\n  method: patch\n  operationId: updateConversation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/conversations/{id}\n  method: delete\n  operationId: deleteConversation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/calendar/events\n  method: get\n  operationId: listCalendarEvents\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/user/profile\n  method: get\n  operationId: getUserProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks\n  method: delete\n  operationId: deleteWebhook\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/test\n  method: post\n  operationId: testWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/contacts\n  method: get\n  operationId: listContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/contacts/unresolved-threads\n  method: get\n  operationId: listUnresolvedThreads\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/contacts/{id}/briefing\n  method: get\n  operationId: getContactBriefing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/itsconvo-com/agentic-access/itsconvo-com-agentic-access.yml
summary_line: 20 operations · 9 acting
tags:
- Company
- Artificial Intelligence
- Sales
- Coaching
- Real-Time
---
