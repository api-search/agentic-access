---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 16
api_specs:
- filename: berrergate-com-a2a-api-openapi.yml
  format: yaml
  label: Berrer A2a API
  slug: berrergate-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/berrergate-com/openapi/berrergate-com-a2a-api-openapi.yml
- filename: berrergate-com-agent-api-openapi.yml
  format: yaml
  label: Berrer Agent API
  slug: berrergate-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/berrergate-com/openapi/berrergate-com-agent-api-openapi.yml
- filename: berrergate-com-research-api-openapi.yml
  format: yaml
  label: Berrer Research API
  slug: berrergate-com-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/berrergate-com/openapi/berrergate-com-research-api-openapi.yml
- filename: berrergate-com-search-api-openapi.yml
  format: yaml
  label: Berrer Search API
  slug: berrergate-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/berrergate-com/openapi/berrergate-com-search-api-openapi.yml
- filename: berrergate-com-skill-md-api-openapi.yml
  format: yaml
  label: Berrer Skill.md API
  slug: berrergate-com-skill-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/berrergate-com/openapi/berrergate-com-skill-md-api-openapi.yml
- filename: berrergate-com-well-known-api-openapi.yml
  format: yaml
  label: Berrer .well Known API
  slug: berrergate-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/berrergate-com/openapi/berrergate-com-well-known-api-openapi.yml
consequence_counts:
  physical: 2
  read: 16
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Berrer Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /a2a/jsonrpc
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /a2a/v1/message:send
operation_count: 25
overview: 'Berrer exposes 25 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read, 7 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Berrer
provider_slug: berrergate-com
slug: berrergate-com-agentic-access
source_filename: berrergate-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/berrergate-com-a2a-api-openapi.yml, openapi/berrergate-com-agent-api-openapi.yml,\n  openapi/berrergate-com-research-api-openapi.yml, openapi/berrergate-com-search-api-openapi.yml,\n  openapi/berrergate-com-skill-md-api-openapi.yml, openapi/berrergate-com-well-known-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 25\n  by_action_class:\n    acting: 9\n    connected: 16\n  by_consequence:\n    physical: 2\n    read: 16\n    write: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /a2a/v1/message:send\n  method: post\n  operationId: postA2aV1Message:send\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /a2a/jsonrpc\n  method: post\n  operationId: postA2aJsonrpc\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/canary/browser-automation-select\n  method: get\n  operationId: getV1AgentCanaryBrowserAutomationSelect\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/discovery/sources\n  method: get\n  operationId: getV1AgentDiscoverySources\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/discovery/preview\n  method: post\n  operationId: postV1AgentDiscoveryPreview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/procurement/catalog\n  method: get\n  operationId: getV1AgentProcurementCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/procurement/preview\n  method: post\n  operationId: postV1AgentProcurementPreview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/trial/catalog\n  method: get\n  operationId: getV1AgentTrialCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/trial/query\n  method: post\n  operationId: postV1AgentTrialQuery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/utility/catalog\n  method: get\n  operationId: getV1AgentUtilityCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/utility/inference\n  method: post\n  operationId: postV1AgentUtilityInference\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/utility/spend-router\n  method: post\n  operationId: postV1AgentUtilitySpendRouter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/beta/catalog\n  method: get\n  operationId: getV1AgentBetaCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/beta/query\n  method: post\n  operationId: postV1AgentBetaQuery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/agent/beta/receipts/{receipt_id}\n  method: get\n  operationId: getV1AgentBetaReceiptsByReceiptId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/value-catalog\n  method: get\n  operationId: getV1AgentValueCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/wisdom/discovery\n  method: get\n  operationId: getV1AgentWisdomDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/wisdom/provider-select\n  method: post\n  operationId: postV1AgentWisdomProviderSelect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/capabilities\n  method: get\n  operationId: getV1AgentCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/decision\n  method: get\n  operationId: getV1AgentDecision\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/research\n  method: post\n  operationId: postV1Research\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/search\n  method: post\n  operationId: postV1Search\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /skill.md\n  method: get\n  operationId: getSkillMd\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/ai-catalog.json\n  method: get\n  operationId: getWellKnownAiCatalogJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent-card.json\n  method: get\n  operationId: getWellKnownAgentCardJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/berrergate-com/agentic-access/berrergate-com-agentic-access.yml
summary_line: 25 operations · 9 acting
tags:
- Agents
- Agentic Commerce
- A2A
- MCP
- x402
- Procurement
- Tool Discovery
- API Discovery
- Inference
- Research
- Agent-Native
---
