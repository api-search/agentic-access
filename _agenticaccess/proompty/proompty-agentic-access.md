---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 6
api_specs:
- filename: proompty-chat-api-openapi.yml
  format: yaml
  label: Proompty Chat API
  slug: proompty-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proompty/openapi/proompty-chat-api-openapi.yml
- filename: proompty-documents-api-openapi.yml
  format: yaml
  label: Proompty Documents API
  slug: proompty-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proompty/openapi/proompty-documents-api-openapi.yml
- filename: proompty-me-api-openapi.yml
  format: yaml
  label: Proompty Me API
  slug: proompty-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proompty/openapi/proompty-me-api-openapi.yml
- filename: proompty-prompt-api-openapi.yml
  format: yaml
  label: Proompty Prompt API
  slug: proompty-prompt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proompty/openapi/proompty-prompt-api-openapi.yml
- filename: proompty-prompts-api-openapi.yml
  format: yaml
  label: Proompty Prompts API
  slug: proompty-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proompty/openapi/proompty-prompts-api-openapi.yml
- filename: proompty-topic-api-openapi.yml
  format: yaml
  label: Proompty Topic API
  slug: proompty-topic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proompty/openapi/proompty-topic-api-openapi.yml
- filename: proompty-topics-api-openapi.yml
  format: yaml
  label: Proompty Topics API
  slug: proompty-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proompty/openapi/proompty-topics-api-openapi.yml
consequence_counts:
  read: 6
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Proompty Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'Proompty exposes 14 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Proompty
provider_slug: proompty
slug: proompty-agentic-access
source_filename: proompty-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/proompty-chat-api-openapi.yml, openapi/proompty-documents-api-openapi.yml, openapi/proompty-me-api-openapi.yml,\n  openapi/proompty-prompt-api-openapi.yml, openapi/proompty-prompts-api-openapi.yml, openapi/proompty-topic-api-openapi.yml,\n  openapi/proompty-topics-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    acting: 8\n    connected: 6\n  by_consequence:\n    write: 8\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /topics/{topicId}/prompts/{promptId}/chat\n  method: post\n  operationId: postTopicsByTopicIdPromptsByPromptIdChat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /topics/{topicId}/documents/{documentId}\n  method: get\n  operationId: getTopicsByTopicIdDocumentsByDocumentId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /topics/{topicId}/documents/{documentId}\n  method: delete\n  operationId: deleteTopicsByTopicIdDocumentsByDocumentId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /topics/{topicId}/documents/upload\n  method: post\n  operationId: postTopicsByTopicIdDocumentsUpload\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /topics/{topicId}/prompts/{promptId}\n  method: get\n  operationId: getTopicsByTopicIdPromptsByPromptId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /topics/{topicId}/prompts/{promptId}\n  method: put\n  operationId: putTopicsByTopicIdPromptsByPromptId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /topics/{topicId}/prompts/{promptId}\n  method: delete\n  operationId: deleteTopicsByTopicIdPromptsByPromptId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /topics/{topicId}/prompts\n  method: get\n  operationId: getTopicsByTopicIdPrompts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /topics/{topicId}/prompts\n  method: post\n  operationId: postTopicsByTopicIdPrompts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /topics/{topicId}\n  method: get\n  operationId: getTopicsByTopicId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /topics/{topicId}\n  method: put\n  operationId: putTopicsByTopicId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /topics\n  method: get\n  operationId: getTopics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /topics\n  method: post\n  operationId: postTopics\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/proompty/agentic-access/proompty-agentic-access.yml
summary_line: 14 operations · 8 acting
tags:
- Artificial Intelligence
- Prompts
---
