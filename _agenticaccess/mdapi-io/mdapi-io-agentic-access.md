---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 24
api_specs:
- filename: mdapi-io-a2a-api-openapi.yml
  format: yaml
  label: mdapi.io A2a API
  slug: mdapi-io-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-a2a-api-openapi.yml
- filename: mdapi-io-about-api-openapi.yml
  format: yaml
  label: mdapi.io About API
  slug: mdapi-io-about-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-about-api-openapi.yml
- filename: mdapi-io-acp-api-openapi.yml
  format: yaml
  label: mdapi.io Acp API
  slug: mdapi-io-acp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-acp-api-openapi.yml
- filename: mdapi-io-health-api-openapi.yml
  format: yaml
  label: mdapi.io Health API
  slug: mdapi-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-health-api-openapi.yml
- filename: mdapi-io-llms-full-txt-api-openapi.yml
  format: yaml
  label: mdapi.io Llms Full.txt API
  slug: mdapi-io-llms-full-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-llms-full-txt-api-openapi.yml
- filename: mdapi-io-llms-txt-api-openapi.yml
  format: yaml
  label: mdapi.io Llms.txt API
  slug: mdapi-io-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-llms-txt-api-openapi.yml
- filename: mdapi-io-mcp-api-openapi.yml
  format: yaml
  label: mdapi.io MCP API
  slug: mdapi-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-mcp-api-openapi.yml
- filename: mdapi-io-mdapi-io-minimal-data-api-i-o-a-content-transformation-layer-primitive-for-ai-systems-api-openapi.yml
  format: yaml
  label: 'mdapi.io Mdapi.io Minimal Data API I/O: A Content Transformation Layer Primitive For AI Systems. API'
  slug: mdapi-io-mdapi-io-minimal-data-api-i-o-a-content-transformation-layer-primitive-for-ai-systems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-mdapi-io-minimal-data-api-i-o-a-content-transformation-layer-primitive-for-ai-systems-api-openapi.yml
- filename: mdapi-io-models-api-openapi.yml
  format: yaml
  label: mdapi.io Models API
  slug: mdapi-io-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-models-api-openapi.yml
- filename: mdapi-io-responses-api-openapi.yml
  format: yaml
  label: mdapi.io Responses API
  slug: mdapi-io-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-responses-api-openapi.yml
- filename: mdapi-io-result-api-openapi.yml
  format: yaml
  label: mdapi.io Result API
  slug: mdapi-io-result-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-result-api-openapi.yml
- filename: mdapi-io-token-api-openapi.yml
  format: yaml
  label: mdapi.io Token API
  slug: mdapi-io-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-token-api-openapi.yml
- filename: mdapi-io-well-known-api-openapi.yml
  format: yaml
  label: mdapi.io .well Known API
  slug: mdapi-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-well-known-api-openapi.yml
- filename: mdapi-io-chat-completions-api-openapi.yml
  format: yaml
  label: mdapi.io Chat Completions API
  slug: mdapi-io-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-chat-completions-api-openapi.yml
consequence_counts:
  read: 24
  safety-critical: 1
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: mdapi.io Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /token
operation_count: 32
overview: 'mdapi.io exposes 32 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read, 7 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: mdapi.io
provider_slug: mdapi-io
slug: mdapi-io-agentic-access
source_filename: mdapi-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/mdapi-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 32\n  by_action_class:\n    connected: 24\n    acting: 8\n  by_consequence:\n    read: 24\n    write: 7\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /about\n  method: get\n  operationId: about\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: convert\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: post\n  operationId: convertPost\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /result/{id}\n  method: get\n  operationId: readResultJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /result/{id}\n  method: post\n  operationId: readResultJobPart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /token\n  method: post\n  operationId: tokenOperations\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/models\n  method: get\n  operationId: openaiListModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chat/completions\n  method: post\n  operationId: openaiConvert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/responses\n  method: post\n  operationId: openaiResponses\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: healthCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: get\n  operationId: mcpManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcpToolCall\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /acp\n  method: post\n  operationId: acpRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /a2a\n  method: post\n  operationId: a2aRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /llms.txt\n  method: get\n  operationId: llmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms-full.txt\n  method: get\n  operationId: llmsFullTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/ai-discovery.json\n  method: get\n  operationId:\
  \ aiDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent.json\n  method: get\n  operationId: agentDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent-card.json\n  method: get\n  operationId: a2aAgentCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/acp.json\n  method: get\n  operationId: acpManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/x402.json\n  method: get\n  operationId: x402Manifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/openapi.json\n  method: get\n  operationId: openApiJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/openapi.yaml\n  method: get\n  operationId: openApiYaml\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mapi.md\n  method: get\n  operationId: mapiSpec\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/skill.md\n  method: get\n  operationId: skillMd\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/skills/index.json\n  method: get\n  operationId:\
  \ skillsIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent-skills/index.json\n  method: get\n  operationId: agentSkillsIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/api-catalog\n  method: get\n  operationId: apiCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp/server-cards.json\n  method: get\n  operationId: mcpServerCards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/plugin/plugin.json\n  method: get\n  operationId: agentPluginManifest\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/plugin/mcp.json\n  method: get\n  operationId: agentPluginMcp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/plugin/skills/mdapi-conversion/SKILL.md\n  method: get\n  operationId: agentPluginSkill\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/mdapi-io/agentic-access/mdapi-io-agentic-access.yml
summary_line: 32 operations · 8 acting · 1 human-in-the-loop
tags:
- Company
- Document Conversion
- Markdown
- Artificial Intelligence
- MCP
- x402
- Agents
- LLM
---
