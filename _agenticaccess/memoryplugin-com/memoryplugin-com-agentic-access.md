---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 4
api_specs:
- filename: memoryplugin-com-buckets-api-openapi.yml
  format: yaml
  label: MemoryPlugin Buckets API
  slug: memoryplugin-com-buckets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memoryplugin-com/openapi/memoryplugin-com-buckets-api-openapi.yml
- filename: memoryplugin-com-chat-history-api-openapi.yml
  format: yaml
  label: MemoryPlugin Chat History API
  slug: memoryplugin-com-chat-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memoryplugin-com/openapi/memoryplugin-com-chat-history-api-openapi.yml
- filename: memoryplugin-com-memories-api-openapi.yml
  format: yaml
  label: MemoryPlugin Memories API
  slug: memoryplugin-com-memories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memoryplugin-com/openapi/memoryplugin-com-memories-api-openapi.yml
- filename: memoryplugin-com-memory-api-openapi.yml
  format: yaml
  label: MemoryPlugin Memory API
  slug: memoryplugin-com-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memoryplugin-com/openapi/memoryplugin-com-memory-api-openapi.yml
consequence_counts:
  read: 4
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MemoryPlugin Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'MemoryPlugin exposes 9 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MemoryPlugin
provider_slug: memoryplugin-com
slug: memoryplugin-com-agentic-access
source_filename: memoryplugin-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/memoryplugin-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 4\n    acting: 5\n  by_consequence:\n    read: 4\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/chat-history/inject\n  method: post\n  operationId: ChatHistoryInject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/memory\n  method: post\n  operationId: AddNewMemory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/memory\n  method: get\n  operationId: GetMemories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/buckets\n  method: get\n  operationId: ListBuckets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/buckets\n  method: post\n  operationId: CreateBucket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/memory/update\n  method: post\n  operationId: UpdateOrMoveMemories\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/memory\n  method: get\n  operationId: GetMemoriesAndBuckets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/memories/{memoryId}\n  method: delete\n  operationId: DeleteMemory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/memories/bulk-delete\n  method: post\n  operationId: BulkDeleteMemories\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/memoryplugin-com/agentic-access/memoryplugin-com-agentic-access.yml
summary_line: 9 operations · 5 acting
tags:
- Artificial Intelligence
- Memory
- Integration
- Software-as-a-Service
- Productivity
---
