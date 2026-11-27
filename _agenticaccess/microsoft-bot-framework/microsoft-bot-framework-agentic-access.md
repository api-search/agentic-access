---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 7
api_specs:
- filename: microsoft-bot-framework-bot-api-openapi.yml
  format: yaml
  label: Microsoft Bot Framework Bot API
  slug: microsoft-bot-framework-bot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-bot-framework/openapi/microsoft-bot-framework-bot-api-openapi.yml
- filename: microsoft-bot-framework-botconnection-api-openapi.yml
  format: yaml
  label: Microsoft Bot Framework Bot Connection API
  slug: microsoft-bot-framework-botconnection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-bot-framework/openapi/microsoft-bot-framework-botconnection-api-openapi.yml
- filename: microsoft-bot-framework-bothostsettings-api-openapi.yml
  format: yaml
  label: Microsoft Bot Framework Bot Host Settings API
  slug: microsoft-bot-framework-bothostsettings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-bot-framework/openapi/microsoft-bot-framework-bothostsettings-api-openapi.yml
- filename: microsoft-bot-framework-channel-api-openapi.yml
  format: yaml
  label: Microsoft Bot Framework Channel API
  slug: microsoft-bot-framework-channel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-bot-framework/openapi/microsoft-bot-framework-channel-api-openapi.yml
- filename: microsoft-bot-framework-listqnamakerendpointkeys-api-openapi.yml
  format: yaml
  label: Microsoft Bot Framework List Qn A Maker Endpoint Keys API
  slug: microsoft-bot-framework-listqnamakerendpointkeys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-bot-framework/openapi/microsoft-bot-framework-listqnamakerendpointkeys-api-openapi.yml
- filename: microsoft-bot-framework-listserviceproviders-api-openapi.yml
  format: yaml
  label: Microsoft Bot Framework List Service Providers API
  slug: microsoft-bot-framework-listserviceproviders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-bot-framework/openapi/microsoft-bot-framework-listserviceproviders-api-openapi.yml
- filename: microsoft-bot-framework-operationresults-api-openapi.yml
  format: yaml
  label: Microsoft Bot Framework Operation Results API
  slug: microsoft-bot-framework-operationresults-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-bot-framework/openapi/microsoft-bot-framework-operationresults-api-openapi.yml
- filename: microsoft-bot-framework-operations-api-openapi.yml
  format: yaml
  label: Microsoft Bot Framework Operations API
  slug: microsoft-bot-framework-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-bot-framework/openapi/microsoft-bot-framework-operations-api-openapi.yml
- filename: microsoft-bot-framework-privatelinkresources-api-openapi.yml
  format: yaml
  label: Microsoft Bot Framework Private Link Resources API
  slug: microsoft-bot-framework-privatelinkresources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-bot-framework/openapi/microsoft-bot-framework-privatelinkresources-api-openapi.yml
- filename: microsoft-bot-framework-private-endpoint-connections-api-openapi.yml
  format: yaml
  label: Microsoft Bot Framework Private Endpoint Connections API
  slug: microsoft-bot-framework-private-endpoint-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-bot-framework/openapi/microsoft-bot-framework-private-endpoint-connections-api-openapi.yml
consequence_counts:
  physical: 2
  read: 7
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Microsoft Bot Framework Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v3/conversations/{conversationId}/activities
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v3/conversations/{conversationId}/activities/history
operation_count: 15
overview: 'Microsoft Bot Framework exposes 15 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read, 6 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Microsoft Bot Framework
provider_slug: microsoft-bot-framework
slug: microsoft-bot-framework-agentic-access
source_filename: microsoft-bot-framework-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/microsoft-bot-framework-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 7\n    acting: 8\n  by_consequence:\n    read: 7\n    write: 6\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v3/conversations\n  method: get\n  operationId: getConversations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/conversations\n  method: post\n  operationId: createConversation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/conversations/{conversationId}/activities\n  method: post\n  operationId: sendToConversation\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/conversations/{conversationId}/activities/history\n  method: post\n  operationId: sendConversationHistory\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v3/conversations/{conversationId}/activities/{activityId}\n  method: post\n  operationId: replyToActivity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/conversations/{conversationId}/activities/{activityId}\n  method: put\n  operationId: updateActivity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/conversations/{conversationId}/activities/{activityId}\n  method: delete\n  operationId: deleteActivity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/conversations/{conversationId}/activities/{activityId}/members\n  method: get\n  operationId: getActivityMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/conversations/{conversationId}/members\n  method: get\n  operationId: getConversationMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/conversations/{conversationId}/pagedmembers\n  method: get\n  operationId: getConversationPagedMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/conversations/{conversationId}/members/{memberId}\n\
  \  method: get\n  operationId: getConversationMember\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/conversations/{conversationId}/members/{memberId}\n  method: delete\n  operationId: deleteConversationMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/conversations/{conversationId}/attachments\n  method: post\n  operationId: uploadAttachment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/attachments/{attachmentId}\n\
  \  method: get\n  operationId: getAttachmentInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/attachments/{attachmentId}/views/{viewId}\n  method: get\n  operationId: getAttachment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/microsoft-bot-framework/agentic-access/microsoft-bot-framework-agentic-access.yml
summary_line: 15 operations · 8 acting
tags:
- Bots
- Conversational AI
- Messaging
- Bot Framework
- Direct Line
---
