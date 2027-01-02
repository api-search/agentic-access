---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 1
api_specs:
- filename: chainhelix-io-chainhelix-for-machines-api-openapi.yml
  format: yaml
  label: ChainHelix ChainHelix For Machines API
  slug: chainhelix-io-chainhelix-for-machines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainhelix-io/openapi/chainhelix-io-chainhelix-for-machines-api-openapi.yml
- filename: chainhelix-io-lyla-api-openapi.yml
  format: yaml
  label: ChainHelix Lyla API
  slug: chainhelix-io-lyla-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainhelix-io/openapi/chainhelix-io-lyla-api-openapi.yml
- filename: chainhelix-io-mev-api-openapi.yml
  format: yaml
  label: ChainHelix Mev API
  slug: chainhelix-io-mev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainhelix-io/openapi/chainhelix-io-mev-api-openapi.yml
- filename: chainhelix-io-openapi-json-api-openapi.yml
  format: yaml
  label: ChainHelix Openapi.json API
  slug: chainhelix-io-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainhelix-io/openapi/chainhelix-io-openapi-json-api-openapi.yml
- filename: chainhelix-io-signals-api-openapi.yml
  format: yaml
  label: ChainHelix Signals API
  slug: chainhelix-io-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chainhelix-io/openapi/chainhelix-io-signals-api-openapi.yml
consequence_counts:
  read: 1
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ChainHelix Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 2
overview: 'ChainHelix exposes 2 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ChainHelix
provider_slug: chainhelix-io
slug: chainhelix-io-agentic-access
source_filename: chainhelix-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/chainhelix-io-mcp-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 2\n  by_action_class:\n    acting: 1\n    connected: 1\n  by_consequence:\n    write: 1\n    read: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi.json\n  method: get\n  operationId: openapiDoc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/chainhelix-io/agentic-access/chainhelix-io-agentic-access.yml
summary_line: 2 operations · 1 acting
tags:
- Blockchain
- Cryptocurrency
- MCP
- On-Chain Data
- MEV
- x402
- Market Data
- AI Agents
---
