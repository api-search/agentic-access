---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 7
api_specs:
- filename: oobeprotocol-ai-mcp-api-openapi.yml
  format: yaml
  label: OOBE Protocol MCP API
  slug: oobeprotocol-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oobeprotocol-ai/openapi/oobeprotocol-ai-mcp-api-openapi.yml
- filename: oobeprotocol-ai-premium-api-openapi.yml
  format: yaml
  label: OOBE Protocol Premium API
  slug: oobeprotocol-ai-premium-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oobeprotocol-ai/openapi/oobeprotocol-ai-premium-api-openapi.yml
consequence_counts:
  read: 7
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: OOBE Protocol Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'OOBE Protocol exposes 9 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: OOBE Protocol
provider_slug: oobeprotocol-ai
slug: oobeprotocol-ai-agentic-access
source_filename: oobeprotocol-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/mcp-sap-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 7\n    acting: 2\n  by_consequence:\n    read: 7\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /mcp\n  method: post\n  operationId: mcpCall\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /premium/catalog.json\n  method: get\n  operationId: fetchPremiumCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /premium/streams.json\n  method: get\n\
  \  operationId: fetchPremiumStreams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /premium/webhooks.json\n  method: get\n  operationId: fetchPremiumWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /premium/health.json\n  method: get\n  operationId: fetchPremiumHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /premium/activate\n  method: post\n  operationId: activatePremiumSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n-\
  \ path: /premium/stream/{sessionId}\n  method: get\n  operationId: openPremiumStream\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /premium/webhook/register\n  method: post\n  operationId: registerPremiumWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /premium/webhook/{subscriptionId}/status\n  method: get\n  operationId: getPremiumWebhookStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/oobeprotocol-ai/agentic-access/oobeprotocol-ai-agentic-access.yml
summary_line: 9 operations · 2 acting
tags:
- Infrastructure
- Autonomous Systems
- Protocol
- Developer Tools
- Blockchain
- Solana
- Agent Identity
- Payment Rails
---
