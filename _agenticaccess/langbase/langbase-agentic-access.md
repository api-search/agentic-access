---
acting_count: 37
action_class_counts:
  acting: 37
  connected: 18
api_specs:
- filename: langbase-agent-api-openapi.yml
  format: yaml
  label: Langbase Agent API
  slug: langbase-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langbase/openapi/langbase-agent-api-openapi.yml
- filename: langbase-chunker-api-openapi.yml
  format: yaml
  label: Langbase Chunker API
  slug: langbase-chunker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langbase/openapi/langbase-chunker-api-openapi.yml
- filename: langbase-embed-api-openapi.yml
  format: yaml
  label: Langbase Embed API
  slug: langbase-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langbase/openapi/langbase-embed-api-openapi.yml
- filename: langbase-memory-api-openapi.yml
  format: yaml
  label: Langbase Memory API
  slug: langbase-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langbase/openapi/langbase-memory-api-openapi.yml
- filename: langbase-parser-api-openapi.yml
  format: yaml
  label: Langbase Parser API
  slug: langbase-parser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langbase/openapi/langbase-parser-api-openapi.yml
- filename: langbase-pipes-api-openapi.yml
  format: yaml
  label: Langbase Pipes API
  slug: langbase-pipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langbase/openapi/langbase-pipes-api-openapi.yml
- filename: langbase-threads-api-openapi.yml
  format: yaml
  label: Langbase Threads API
  slug: langbase-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langbase/openapi/langbase-threads-api-openapi.yml
- filename: langbase-tools-api-openapi.yml
  format: yaml
  label: Langbase Tools API
  slug: langbase-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langbase/openapi/langbase-tools-api-openapi.yml
- filename: langbase-beta-api-openapi.yml
  format: yaml
  label: Langbase Beta API
  slug: langbase-beta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langbase/openapi/langbase-beta-api-openapi.yml
- filename: langbase-health-api-openapi.yml
  format: yaml
  label: Langbase Health API
  slug: langbase-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langbase/openapi/langbase-health-api-openapi.yml
- filename: langbase-images-api-openapi.yml
  format: yaml
  label: Langbase Images API
  slug: langbase-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langbase/openapi/langbase-images-api-openapi.yml
- filename: langbase-langbase-api-api-openapi.yml
  format: yaml
  label: Langbase Langbase API
  slug: langbase-langbase-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langbase/openapi/langbase-langbase-api-api-openapi.yml
- filename: langbase-models-api-openapi.yml
  format: yaml
  label: Langbase Models API
  slug: langbase-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langbase/openapi/langbase-models-api-openapi.yml
- filename: langbase-routes-api-openapi.yml
  format: yaml
  label: Langbase Routes API
  slug: langbase-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langbase/openapi/langbase-routes-api-openapi.yml
- filename: langbase-traces-api-openapi.yml
  format: yaml
  label: Langbase Traces API
  slug: langbase-traces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langbase/openapi/langbase-traces-api-openapi.yml
consequence_counts:
  read: 18
  write: 37
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Langbase Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 55
overview: 'Langbase exposes 55 API operations that an AI agent could call, of which 37 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read and 37 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Langbase
provider_slug: langbase
slug: langbase-agentic-access
source_filename: langbase-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/langbase-agent-api-openapi.yml, openapi/langbase-beta-api-openapi.yml, openapi/langbase-chunker-api-openapi.yml,\n  openapi/langbase-embed-api-openapi.yml, openapi/langbase-health-api-openapi.yml, openapi/langbase-images-api-openapi.yml,\n  openapi/langbase-langbase-api-api-openapi.yml, openapi/langbase-memory-api-openapi.yml, openapi/langbase-models-api-openapi.yml,\n  openapi/langbase-parser-api-openapi.yml, openapi/langbase-pipes-api-openapi.yml, openapi/langbase-routes-api-openapi.yml,\n  openapi/langbase-threads-api-openapi.yml, openapi/langbase-tools-api-openapi.yml, openapi/langbase-traces-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 55\n  by_action_class:\n\
  \    acting: 37\n    connected: 18\n  by_consequence:\n    write: 37\n    read: 18\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/agent/run\n  method: post\n  operationId: v1AgentRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /beta/generate\n  method: post\n  operationId: betaGenerate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /beta/chat\n  method: post\n  operationId: betaChat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /beta/pipes/run\n  method: post\n  operationId: betaRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /beta/user/pipes\n  method: get\n  operationId: betaUserPipesList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /beta/user/pipes\n  method: post\n  operationId: betaUserPipesCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /beta/org/{orgLogin}/pipes\n  method: get\n  operationId: betaOrgPipesList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /beta/org/{orgLogin}/pipes\n  method: post\n  operationId: betaOrgPipesCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /beta/pipes/{ownerLogin}/{pipeName}\n  method: post\n  operationId: betaPipesUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n    \
  \  - high-value\n    audit: required\n- path: /beta/user/memorysets\n  method: get\n  operationId: betaUserMemorySetsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /beta/user/memorysets\n  method: post\n  operationId: betaUserMemoryCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /beta/org/{orgLogin}/memorysets\n  method: get\n  operationId: betaOrgMemorySetsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /beta/org/{orgLogin}/memorysets\n  method: post\n  operationId: betaOrgMemoryCreate\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /beta/memorysets/{ownerLogin}/{memoryName}/retrieve\n  method: post\n  operationId: betaMemoryRetrieve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /beta/memory/retrieve\n  method: post\n  operationId: betaMemoryRetrieveNew\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /beta/user/memorysets/documents\n\
  \  method: post\n  operationId: betaUserMemoryDocUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /beta/org/{orgLogin}/memorysets/documents\n  method: post\n  operationId: betaOrgMemoryDocUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /beta/memorysets/{ownerLogin}/documents/embeddings/retry\n  method: post\n  operationId: betaMemoryDocEmbeddingsRetry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /beta/memorysets/{ownerLogin}/{memoryName}/documents\n  method: get\n  operationId: betaMemoryDocsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /beta/memorysets/{ownerLogin}/{memoryName}\n  method: delete\n  operationId: betaMemoryDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chunker\n  method: post\n  operationId: v1Chunk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/embed\n  method: post\n  operationId: v1Embed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/images\n  method: post\n  operationId: images\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /\n  method: get\n  operationId:\
  \ base\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{ownerLogin}/{agent}\n  method: post\n  operationId: publicComputeRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memory\n  method: post\n  operationId: v1MemoryCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memory\n  method: get\n  operationId: v1MemoryList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/memory/retrieve\n  method: post\n  operationId: v1MemoryRetrieve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memory/{memoryName}\n  method: delete\n  operationId: v1MemoryDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memory/documents\n  method: post\n  operationId: v1MemoryDocumentUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memory/{memoryName}/documents\n  method: get\n  operationId: v1MemoryDocumentsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/memory/{memoryName}/documents/{documentName}/embeddings/retry\n  method: get\n  operationId: v1MemoryDocumentEmbeddingsRetry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/memory/{memoryName}/documents/{documentName}\n  method: delete\n  operationId: betaMemoryDocumentDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/models\n  method: get\n  operationId: getModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/parser\n  method: post\n  operationId: v1Parse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pipes/run\n  method: post\n  operationId: v1PipeRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pipes\n  method: post\n  operationId: v1PipeCreate\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pipes\n  method: get\n  operationId: v1PipesList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pipes/{pipeName}\n  method: post\n  operationId: v1PipeUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pipes/{ownerLogin}/{pipeName}\n  method: get\n  operationId: v1PipeSingle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /routes\n  method: get\n  operationId: routes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/threads\n  method: post\n  operationId: v1ThreadsCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/threads/{threadId}\n  method: post\n  operationId: v1ThreadsUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/threads/{threadId}\n\
  \  method: get\n  operationId: v1ThreadsRetrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/threads/{threadId}\n  method: delete\n  operationId: v1ThreadsDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/threads/{threadId}/messages\n  method: post\n  operationId: v1ThreadsMessageCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/threads/{threadId}/messages\n  method: get\n  operationId: v1ThreadsMessageList\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/threads/{threadId}/messages/{messageId}\n  method: post\n  operationId: v1ThreadsMessageUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/threads/{threadId}/messages/{messageId}\n  method: delete\n  operationId: v1ThreadsMessageDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/web-search\n  method: post\n  operationId: v1ToolWebSearch\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/crawl\n  method: post\n  operationId: v1ToolCrawl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/traces\n  method: post\n  operationId: v1TracesCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/traces\n  method: get\n  operationId: v1TracesList\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/traces/{traceId}\n  method: get\n  operationId: v1TracesGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/langbase/agentic-access/langbase-agentic-access.yml
summary_line: 55 operations · 37 acting
tags:
- Artificial Intelligence
- Agents
- RAG
- LLM
- Serverless
---
