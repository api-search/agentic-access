---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 13
api_specs:
- filename: telvana-com-agents-api-openapi.yml
  format: yaml
  label: Telvana Agents API
  slug: telvana-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telvana-com/openapi/telvana-com-agents-api-openapi.yml
- filename: telvana-com-conversations-api-openapi.yml
  format: yaml
  label: Telvana Conversations API
  slug: telvana-com-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telvana-com/openapi/telvana-com-conversations-api-openapi.yml
- filename: telvana-com-knowledge-bases-api-openapi.yml
  format: yaml
  label: Telvana Knowledge Bases API
  slug: telvana-com-knowledge-bases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telvana-com/openapi/telvana-com-knowledge-bases-api-openapi.yml
- filename: telvana-com-outbound-api-openapi.yml
  format: yaml
  label: Telvana Outbound API
  slug: telvana-com-outbound-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telvana-com/openapi/telvana-com-outbound-api-openapi.yml
- filename: telvana-com-sms-api-openapi.yml
  format: yaml
  label: Telvana SMS API
  slug: telvana-com-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telvana-com/openapi/telvana-com-sms-api-openapi.yml
- filename: telvana-com-tags-api-openapi.yml
  format: yaml
  label: Telvana Tags API
  slug: telvana-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telvana-com/openapi/telvana-com-tags-api-openapi.yml
- filename: telvana-com-webhooks-api-openapi.yml
  format: yaml
  label: Telvana Webhooks API
  slug: telvana-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telvana-com/openapi/telvana-com-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 13
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Telvana Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /sms/send
operation_count: 29
overview: 'Telvana exposes 29 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read, 15 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Telvana
provider_slug: telvana-com
slug: telvana-com-agentic-access
source_filename: telvana-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/telvana-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 29\n  by_action_class:\n    connected: 13\n    acting: 16\n  by_consequence:\n    read: 13\n    write: 15\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /tags\n  method: get\n  operationId: getTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outbound\n  method: post\n  operationId: initiateOutbound\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sms/send\n  method: post\n  operationId: sendSms\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sms/messages/{id}\n  method: get\n  operationId: getSmsMessageStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /integrations/gohighlevel/calls\n  method: post\n  operationId: triggerGoHighLevelCall\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /integrations/gohighlevel/calls/{token}\n  method: post\n  operationId: triggerGoHighLevelCallByToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /conversation/{id}\n  method: get\n  operationId: getConversation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conversations\n  method: get\n  operationId: getConversations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agentId}\n  method: get\n  operationId: getAgent\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agentId}/chat-prompt\n  method: get\n  operationId: getChatPrompt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agentId}/chat-prompt\n  method: put\n  operationId: updateChatPrompt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agentId}/inbound-prompt\n  method: put\n  operationId: updateInboundPrompt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n  \
  \    triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agentId}/settings\n  method: put\n  operationId: updateAgentSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agentId}/outbound-prompts\n  method: get\n  operationId: listOutboundPrompts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agentId}/outbound-prompts\n  method: post\n  operationId: createOutboundPrompt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agentId}/outbound-prompts/{promptId}\n  method: get\n  operationId: getOutboundPrompt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agentId}/outbound-prompts/{promptId}\n  method: put\n  operationId: updateOutboundPrompt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agentId}/outbound-prompts/{promptId}\n  method: delete\n  operationId: deleteOutboundPrompt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /knowledge-bases\n  method: get\n  operationId: listKnowledgeBases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /knowledge-bases\n  method: post\n  operationId: createKnowledgeBase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /knowledge-bases/workspace\n  method: get\n  operationId: listWorkspaceKnowledgeBases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /knowledge-bases/{id}\n  method: get\n  operationId: getKnowledgeBase\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /knowledge-bases/{id}\n  method: put\n  operationId: updateKnowledgeBase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /knowledge-bases/{id}\n  method: delete\n  operationId: deleteKnowledgeBase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /knowledge-bases/{id}/documents\n  method: get\n  operationId: listKnowledgeBaseDocuments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /knowledge-bases/{id}/documents\n  method: post\n  operationId: uploadKnowledgeBaseDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /knowledge-bases/documents/{documentId}\n  method: delete\n  operationId: deleteKnowledgeBaseDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agents/{agentId}/knowledge-bases\n  method: get\n  operationId: getAgentKnowledgeBases\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agentId}/knowledge-bases\n  method: put\n  operationId: updateAgentKnowledgeBases\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/telvana-com/agentic-access/telvana-com-agentic-access.yml
summary_line: 29 operations · 16 acting
tags:
- Artificial Intelligence
- Contact Center
- Voice
- SMS
- Web Chat
---
