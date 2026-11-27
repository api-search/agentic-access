---
acting_count: 15
action_class_counts:
  acting: 15
  connected: 22
api_specs:
- filename: johnsessentials-com-agent-api-openapi.yml
  format: yaml
  label: John\'s Essentials Agent API
  slug: johnsessentials-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johnsessentials-com/openapi/johnsessentials-com-agent-api-openapi.yml
- filename: johnsessentials-com-authentication-api-openapi.yml
  format: yaml
  label: John\'s Essentials Authentication API
  slug: johnsessentials-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johnsessentials-com/openapi/johnsessentials-com-authentication-api-openapi.yml
- filename: johnsessentials-com-files-api-openapi.yml
  format: yaml
  label: John\'s Essentials Files API
  slug: johnsessentials-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johnsessentials-com/openapi/johnsessentials-com-files-api-openapi.yml
- filename: johnsessentials-com-mcp-api-openapi.yml
  format: yaml
  label: John\'s Essentials MCP API
  slug: johnsessentials-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johnsessentials-com/openapi/johnsessentials-com-mcp-api-openapi.yml
- filename: johnsessentials-com-memory-api-openapi.yml
  format: yaml
  label: John\'s Essentials Memory API
  slug: johnsessentials-com-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johnsessentials-com/openapi/johnsessentials-com-memory-api-openapi.yml
- filename: johnsessentials-com-openai-compatibility-api-openapi.yml
  format: yaml
  label: John\'s Essentials OpenAI Compatibility API
  slug: johnsessentials-com-openai-compatibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johnsessentials-com/openapi/johnsessentials-com-openai-compatibility-api-openapi.yml
- filename: johnsessentials-com-organizations-api-openapi.yml
  format: yaml
  label: John\'s Essentials Organizations API
  slug: johnsessentials-com-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johnsessentials-com/openapi/johnsessentials-com-organizations-api-openapi.yml
- filename: johnsessentials-com-status-api-openapi.yml
  format: yaml
  label: John\'s Essentials Status API
  slug: johnsessentials-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johnsessentials-com/openapi/johnsessentials-com-status-api-openapi.yml
- filename: johnsessentials-com-tools-api-openapi.yml
  format: yaml
  label: John\'s Essentials Tools API
  slug: johnsessentials-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johnsessentials-com/openapi/johnsessentials-com-tools-api-openapi.yml
- filename: johnsessentials-com-webhooks-api-openapi.yml
  format: yaml
  label: John\'s Essentials Webhooks API
  slug: johnsessentials-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johnsessentials-com/openapi/johnsessentials-com-webhooks-api-openapi.yml
- filename: johnsessentials-com-workflows-api-openapi.yml
  format: yaml
  label: John\'s Essentials Workflows API
  slug: johnsessentials-com-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/johnsessentials-com/openapi/johnsessentials-com-workflows-api-openapi.yml
consequence_counts:
  read: 22
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: John\'s Essentials Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 37
overview: 'John\''s Essentials exposes 37 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read and 15 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: John\'s Essentials
provider_slug: johnsessentials-com
slug: johnsessentials-com-agentic-access
source_filename: johnsessentials-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/johnsessentials-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 37\n  by_action_class:\n    connected: 22\n    acting: 15\n  by_consequence:\n    read: 22\n    write: 15\n  human_in_the_loop_required: 0\noperations:\n- path: /mcp/health\n  method: get\n  operationId: getMCPHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp/messages\n  method: post\n  operationId: postMCPMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp/messages/server-card\n  method: get\n  operationId: getMCPServerCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp/sse\n  method: get\n  operationId: openMCPStream\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/agent/conversations\n  method: get\n  operationId: agentConversationsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/agent/conversations/{id}\n  method: delete\n  operationId: agentConversationDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/agent/conversations/{id}\n  method: get\n  operationId: agentConversationGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/agent/conversations/{id}\n  method: patch\n  operationId: agentConversationRename\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/agent/history\n  method: get\n  operationId: agentHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/agent/jobs/{jobId}\n\
  \  method: delete\n  operationId: agentCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/agent/jobs/{jobId}\n  method: get\n  operationId: agentJobStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/agent/jobs/{jobId}/stream\n  method: get\n  operationId: agentStream\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/agent/run\n  method: post\n  operationId: agentRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n \
  \   escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/agent/run/async\n  method: post\n  operationId: agentRunAsync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/files\n  method: get\n  operationId: listFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/files/upload\n  method: post\n  operationId: uploadFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /public/files/{id}\n  method: delete\n  operationId: deleteFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/files/{id}/download\n  method: get\n  operationId: downloadFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/memory/anchors\n  method: get\n  operationId: listMemoryAnchors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/memory/anchors\n  method: post\n  operationId: createMemoryAnchor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/memory/clear\n  method: delete\n  operationId: clearMemory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/memory/files\n  method: get\n  operationId: listMemoryFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/memory/files/{id}\n  method: delete\n  operationId: deleteMemoryFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/memory/search\n  method: get\n  operationId: searchMemory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/memory/usage\n  method: get\n  operationId: getMemoryUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/organizations\n  method: get\n  operationId: listMyOrganizations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/organizations/members\n  method: get\n  operationId: listOrgMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/test\n  method: get\n  operationId: testApiKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/tools\n  method: get\n  operationId: listTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/tools/{name}\n  method: get\n  operationId: getTool\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/tools/{name}/run\n  method: post\n  operationId: runTool\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/workflows\n  method: get\n  operationId: listWorkflows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/workflows\n  method: post\n  operationId: saveWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /public/workflows/{id}/run\n  method: post\n  operationId: runWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chat/completions\n  method: post\n  operationId: createChatCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/johnsessentials-com/agentic-access/johnsessentials-com-agentic-access.yml
summary_line: 37 operations · 15 acting
tags:
- File Processing
- AI Tools
- Automation
- Document Management
- Media Conversion
---
