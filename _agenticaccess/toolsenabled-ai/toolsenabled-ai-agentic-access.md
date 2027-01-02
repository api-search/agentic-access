---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 18
api_specs:
- filename: toolsenabled-ai-agents-api-openapi.yml
  format: yaml
  label: ToolsEnabled Agents API
  slug: toolsenabled-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-agents-api-openapi.yml
- filename: toolsenabled-ai-ask-api-openapi.yml
  format: yaml
  label: ToolsEnabled Ask API
  slug: toolsenabled-ai-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-ask-api-openapi.yml
- filename: toolsenabled-ai-balance-api-openapi.yml
  format: yaml
  label: ToolsEnabled Balance API
  slug: toolsenabled-ai-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-balance-api-openapi.yml
- filename: toolsenabled-ai-chat-api-openapi.yml
  format: yaml
  label: ToolsEnabled Chat API
  slug: toolsenabled-ai-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-chat-api-openapi.yml
- filename: toolsenabled-ai-cost-example-api-openapi.yml
  format: yaml
  label: ToolsEnabled Cost Example API
  slug: toolsenabled-ai-cost-example-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-cost-example-api-openapi.yml
- filename: toolsenabled-ai-files-api-openapi.yml
  format: yaml
  label: ToolsEnabled Files API
  slug: toolsenabled-ai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-files-api-openapi.yml
- filename: toolsenabled-ai-keys-api-openapi.yml
  format: yaml
  label: ToolsEnabled Keys API
  slug: toolsenabled-ai-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-keys-api-openapi.yml
- filename: toolsenabled-ai-mcp-api-openapi.yml
  format: yaml
  label: ToolsEnabled MCP API
  slug: toolsenabled-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-mcp-api-openapi.yml
- filename: toolsenabled-ai-quickstart-api-openapi.yml
  format: yaml
  label: ToolsEnabled Quickstart API
  slug: toolsenabled-ai-quickstart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-quickstart-api-openapi.yml
- filename: toolsenabled-ai-request-check-api-openapi.yml
  format: yaml
  label: ToolsEnabled Request Check API
  slug: toolsenabled-ai-request-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-request-check-api-openapi.yml
- filename: toolsenabled-ai-starting-credit-api-openapi.yml
  format: yaml
  label: ToolsEnabled Starting Credit API
  slug: toolsenabled-ai-starting-credit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-starting-credit-api-openapi.yml
- filename: toolsenabled-ai-toolsenabled-agent-jobs-api-openapi.yml
  format: yaml
  label: ToolsEnabled ToolsEnabled Agent Jobs API
  slug: toolsenabled-ai-toolsenabled-agent-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-toolsenabled-agent-jobs-api-openapi.yml
- filename: toolsenabled-ai-turns-api-openapi.yml
  format: yaml
  label: ToolsEnabled Turns API
  slug: toolsenabled-ai-turns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-turns-api-openapi.yml
- filename: toolsenabled-ai-usage-api-openapi.yml
  format: yaml
  label: ToolsEnabled Usage API
  slug: toolsenabled-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-usage-api-openapi.yml
- filename: toolsenabled-ai-work-api-openapi.yml
  format: yaml
  label: ToolsEnabled Work API
  slug: toolsenabled-ai-work-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-work-api-openapi.yml
- filename: toolsenabled-ai-top-up-api-openapi.yml
  format: yaml
  label: ToolsEnabled Top Up API
  slug: toolsenabled-ai-top-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolsenabled-ai/openapi/toolsenabled-ai-top-up-api-openapi.yml
consequence_counts:
  physical: 1
  read: 18
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ToolsEnabled Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /keys
operation_count: 30
overview: 'ToolsEnabled exposes 30 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read, 11 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ToolsEnabled
provider_slug: toolsenabled-ai
slug: toolsenabled-ai-agentic-access
source_filename: toolsenabled-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/toolsenabled-ai-agent-jobs-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 30\n  by_action_class:\n    connected: 18\n    acting: 12\n  by_consequence:\n    read: 18\n    write: 11\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: discoverAgentOffer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quickstart\n  method: get\n  operationId: readAgentQuickstart\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /mcp\n  method: get\n  operationId: readRemoteMcpDescriptor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: callRemoteMcpRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /files\n  method: get\n  operationId: listAgentWorkspaceFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /files/upload\n  method: post\n  operationId: uploadAgentWorkspaceFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /files/download\n  method: post\n  operationId: prepareAgentWorkspaceDownload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /files/download/{ticket}\n  method: get\n  operationId: downloadAgentWorkspaceFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cost-example\n  method: get\n  operationId: priceReferenceAgentCall\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /starting-credit\n  method: get\n  operationId: readAgentStartingCredit\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /starting-credit/batch\n  method: get\n  operationId: readAgentBatchStartingCredit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /request-check\n  method: get\n  operationId: checkSampleAgentRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /request-check\n  method: post\n  operationId: checkAgentRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /keys\n  method: post\n  operationId: fundAgentKey\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /balance\n  method: get\n  operationId: readAgentBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  operationId: readAgentUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /topup\n  method: get\n  operationId: planAgentKeyTopup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /topup\n  method: post\n  operationId: topUpAgentKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /topup/checkout\n  method: get\n  operationId: readExistingAgentTopupCheckout\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ask\n  method: post\n  operationId: askTESIAlias\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chat\n  method: post\n  operationId: askTESI\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /work\n  method: post\n  operationId: commissionTESIWork\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /turns\n  method: get\n  operationId: listAgentTurnReceipts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /turns/{requestId}\n  method: get\n  operationId: readAgentTurnReceipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents/price-match\n  method: post\n  operationId: agentPriceMatch\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agents/price-track\n  method: post\n  operationId: agentPriceTrackCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agents/price-track\n  method: get\n  operationId: agentPriceTrackList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents/price-track/{watchId}/check\n  method: post\n  operationId: agentPriceTrackCheck\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agents/x402/verify\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agents/reliability\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/toolsenabled-ai/agentic-access/toolsenabled-ai-agentic-access.yml
summary_line: 30 operations · 12 acting
tags:
- Company
- Artificial Intelligence
- AI Agents
- MCP
- GPU Cloud
- Developer Tools
- Agentic Payments
---
