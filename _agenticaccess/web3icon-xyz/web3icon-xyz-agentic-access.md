---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 10
api_specs:
- filename: web3icon-xyz-agent-api-openapi.yml
  format: yaml
  label: Web3icon Agent API
  slug: web3icon-xyz-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/web3icon-xyz/openapi/web3icon-xyz-agent-api-openapi.yml
- filename: web3icon-xyz-catalog-json-api-openapi.yml
  format: yaml
  label: Web3icon Catalog.json API
  slug: web3icon-xyz-catalog-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/web3icon-xyz/openapi/web3icon-xyz-catalog-json-api-openapi.yml
- filename: web3icon-xyz-embed-api-openapi.yml
  format: yaml
  label: Web3icon Embed API
  slug: web3icon-xyz-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/web3icon-xyz/openapi/web3icon-xyz-embed-api-openapi.yml
- filename: web3icon-xyz-icons-api-openapi.yml
  format: yaml
  label: Web3icon Icons API
  slug: web3icon-xyz-icons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/web3icon-xyz/openapi/web3icon-xyz-icons-api-openapi.yml
- filename: web3icon-xyz-mcp-api-openapi.yml
  format: yaml
  label: Web3icon MCP API
  slug: web3icon-xyz-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/web3icon-xyz/openapi/web3icon-xyz-mcp-api-openapi.yml
- filename: web3icon-xyz-motions-api-openapi.yml
  format: yaml
  label: Web3icon Motions API
  slug: web3icon-xyz-motions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/web3icon-xyz/openapi/web3icon-xyz-motions-api-openapi.yml
- filename: web3icon-xyz-requests-api-openapi.yml
  format: yaml
  label: Web3icon Requests API
  slug: web3icon-xyz-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/web3icon-xyz/openapi/web3icon-xyz-requests-api-openapi.yml
- filename: web3icon-xyz-well-known-api-openapi.yml
  format: yaml
  label: Web3icon .well Known API
  slug: web3icon-xyz-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/web3icon-xyz/openapi/web3icon-xyz-well-known-api-openapi.yml
consequence_counts:
  read: 10
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Web3icon Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'Web3icon exposes 13 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Web3icon
provider_slug: web3icon-xyz
slug: web3icon-xyz-agentic-access
source_filename: web3icon-xyz-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/web3icon-xyz-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    acting: 3\n    connected: 10\n  by_consequence:\n    write: 3\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /mcp\n  method: post\n  operationId: callWeb3iconMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/x402\n  method: get\n  operationId: getX402AgentDiscovery\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog.json\n  method: get\n  operationId: getPublicWeb3AssetCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/status\n  method: get\n  operationId: getAgentApiStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/assets\n  method: get\n  operationId: searchWeb3Assets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/assets/{slug}\n  method: get\n  operationId: getWeb3Asset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/embed/{slug}\n\
  \  method: get\n  operationId: embedWeb3Asset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/usage\n  method: post\n  operationId: reportWeb3AssetUsage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/requests/icon\n  method: post\n  operationId: requestMissingWeb3Asset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/icons/\n  method: get\n  operationId: listWeb3Icons\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/icons/{slug}/\n  method: get\n  operationId: getWeb3Icon\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/motions/\n  method: get\n  operationId: listWeb3Motions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/motions/{slug}/\n  method: get\n  operationId: getWeb3Motion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/web3icon-xyz/agentic-access/web3icon-xyz-agentic-access.yml
summary_line: 13 operations · 3 acting
tags:
- Web3
- Icons
- Illustrations
- Animations
- Open Source
---
