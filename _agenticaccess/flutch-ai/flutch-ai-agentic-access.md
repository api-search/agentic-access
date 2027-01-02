---
acting_count: 15
action_class_counts:
  acting: 15
  connected: 11
api_specs:
- filename: flutch-ai-api-datasets-api-openapi.yml
  format: yaml
  label: Flutch API / Datasets API
  slug: flutch-ai-api-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flutch-ai/openapi/flutch-ai-api-datasets-api-openapi.yml
- filename: flutch-ai-api-external-api-openapi.yml
  format: yaml
  label: Flutch API / External API
  slug: flutch-ai-api-external-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flutch-ai/openapi/flutch-ai-api-external-api-openapi.yml
- filename: flutch-ai-graph-registry-api-openapi.yml
  format: yaml
  label: Flutch Graph Registry API
  slug: flutch-ai-graph-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flutch-ai/openapi/flutch-ai-graph-registry-api-openapi.yml
consequence_counts:
  read: 11
  safety-critical: 1
  write: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Flutch Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/agents/{agentId}/shares/{token}
operation_count: 26
overview: 'Flutch exposes 26 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read, 14 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Flutch
provider_slug: flutch-ai
slug: flutch-ai-agentic-access
source_filename: flutch-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/flutch-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    acting: 15\n    connected: 11\n  by_consequence:\n    write: 14\n    read: 11\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/graph-registry/register\n  method: post\n  operationId: GraphRegistryController_registerGraph\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/graph-registry/{graphType}/status\n  method: patch\n\
  \  operationId: GraphRegistryController_updateStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/graph-registry/{graphType}\n  method: put\n  operationId: GraphRegistryController_updateGraph\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/graph-registry/{graphType}\n  method: delete\n  operationId: GraphRegistryController_deleteGraph\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/graph-registry/graphs\n  method: get\n  operationId: GraphRegistryController_listGraphs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/graph-registry/validate\n  method: post\n  operationId: GraphRegistryController_validateManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents/{agentId}/invoke\n  method: post\n  operationId: ApiAnswerController_invokeAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agents/{agentId}/stream\n\
  \  method: post\n  operationId: ApiAnswerController_streamAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agents/{agentId}/cancel\n  method: post\n  operationId: ApiAnswerController_cancelGeneration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agents/{agentId}/threads/{threadId}\n  method: delete\n  operationId: ApiHistoryController_deleteThread\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n   \
  \ escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agents/{agentId}/threads/{threadId}/share\n  method: post\n  operationId: ApiHistoryController_shareThread\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agents/{agentId}/shares/{token}\n  method: delete\n  operationId: ApiHistoryController_revokeShare\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/agents/{agentId}/threads\n\
  \  method: get\n  operationId: ApiHistoryController_listThreads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents/{agentId}/threads/{threadId}/messages\n  method: get\n  operationId: ApiHistoryController_getThreadMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents/{agentId}/threads/{threadId}/attachments/{attachmentId}\n  method: get\n  operationId: ApiHistoryController_getThreadAttachment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents/{agentId}/messages/{messageId}/stream\n  method: get\n  operationId: ApiHistoryController_resumeStream\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents/{agentId}/articles/{articleId}\n  method: get\n  operationId: ApiHistoryController_getArticle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents/{agentId}/articles/{articleId}/file\n  method: get\n  operationId: ApiHistoryController_getArticleFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents/{agentId}/messages/{messageId}/reactions\n  method: patch\n  operationId: ApiHistoryController_updateReactions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/v1/agents/{agentId}/callbacks/{token}\n  method: post\n  operationId: ApiHistoryController_runCallback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agents/{agentId}/uploads\n  method: post\n  operationId: ApiHistoryController_upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agents/{agentId}/graph/{endpoint}\n  method: get\n  operationId: ApiGraphController_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents/{agentId}/telegram-link\n  method: post\n  operationId: ApiTelegramLinkController_create\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets\n  method: get\n  operationId: ApiDatasetsController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/datasets/{name}\n  method: put\n  operationId: ApiDatasetsController_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/datasets/{name}\n  method: delete\n  operationId: ApiDatasetsController_remove\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/flutch-ai/agentic-access/flutch-ai-agentic-access.yml
summary_line: 26 operations · 15 acting · 1 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- AI Agents
- Conversational AI
- Customer Service
- Chatbots
- MCP
- LLM Router
---
