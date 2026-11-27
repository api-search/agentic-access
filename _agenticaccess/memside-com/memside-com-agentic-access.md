---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 18
api_specs:
- filename: memside-com-context-api-openapi.yml
  format: yaml
  label: Memside Context API
  slug: memside-com-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memside-com/openapi/memside-com-context-api-openapi.yml
- filename: memside-com-library-api-openapi.yml
  format: yaml
  label: Memside Library API
  slug: memside-com-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memside-com/openapi/memside-com-library-api-openapi.yml
- filename: memside-com-memories-api-openapi.yml
  format: yaml
  label: Memside Memories API
  slug: memside-com-memories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memside-com/openapi/memside-com-memories-api-openapi.yml
- filename: memside-com-subjects-api-openapi.yml
  format: yaml
  label: Memside Subjects API
  slug: memside-com-subjects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memside-com/openapi/memside-com-subjects-api-openapi.yml
consequence_counts:
  read: 18
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Memside Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 31
overview: 'Memside exposes 31 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read and 13 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Memside
provider_slug: memside-com
slug: memside-com-agentic-access
source_filename: memside-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/memside-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 31\n  by_action_class:\n    connected: 18\n    acting: 13\n  by_consequence:\n    read: 18\n    write: 13\n  human_in_the_loop_required: 0\noperations:\n- path: /context/resume\n  method: get\n  operationId: contextResume\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /context/startup\n  method: get\n  operationId: contextStartup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /context/workspace-profile\n\
  \  method: get\n  operationId: contextWorkspaceProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /memories\n  method: get\n  operationId: memoriesList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /memories\n  method: post\n  operationId: memoriesCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /memories/batch\n  method: get\n  operationId: memoriesGetBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /memories/search\n\
  \  method: get\n  operationId: memoriesSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /memories/{mem_id}\n  method: delete\n  operationId: memoriesDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /memories/{mem_id}\n  method: get\n  operationId: memoriesGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /memories/{mem_id}\n  method: patch\n  operationId: memoriesUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /memories/{mem_id}/context-map\n  method: get\n  operationId: memoriesGetContextMap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /memories/{mem_id}/revisions\n  method: get\n  operationId: memoriesGetRevisions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /memories/{mem_id}/subjects\n  method: get\n  operationId: memoriesListSubjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subjects\n  method: get\n  operationId: subjectsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /subjects\n  method: post\n  operationId: subjectsCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subjects/{subject_id}\n  method: delete\n  operationId: subjectsDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subjects/{subject_id}\n  method: get\n  operationId: subjectsGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subjects/{subject_id}\n  method:\
  \ patch\n  operationId: subjectsUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subjects/{subject_id}/context\n  method: get\n  operationId: subjectsGetContext\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subjects/{subject_id}/deletion/prepare\n  method: post\n  operationId: subjectsPrepareDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subjects/{subject_id}/fact-suggestions\n  method: post\n \
  \ operationId: subjectsSuggestFact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subjects/{subject_id}/facts\n  method: get\n  operationId: subjectsListFacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subjects/{subject_id}/memories\n  method: get\n  operationId: subjectsListMemories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subjects/{subject_id}/memories\n  method: post\n  operationId: subjectsLinkMemory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subjects/{subject_id}/memories/{memory_id}\n  method: delete\n  operationId: subjectsUnlinkMemory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subjects/{subject_id}/memory-insights\n  method: get\n  operationId: subjectsListMemoryInsights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /library/creator/status\n  method: get\n  operationId: libraryGetCreatorStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /library/templates\n  method: get\n  operationId: librarySearchTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /library/templates/workflow\n  method: post\n  operationId: libraryRunTemplateWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /library/templates/{template_id}/draft\n  method: put\n  operationId: libraryWriteDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /library/templates/{template_id}/read\n  method: post\n  operationId: libraryReadTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/memside-com/agentic-access/memside-com-agentic-access.yml
summary_line: 31 operations · 13 acting
tags:
- Artificial Intelligence
- Memory
- Continuity
- Platform
- Company
---
