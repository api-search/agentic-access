---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 10
api_specs:
- filename: familyofficeknowledgegraph-ai-facts-json-api-openapi.yml
  format: yaml
  label: Family Office Knowledge Graph Facts.json API
  slug: familyofficeknowledgegraph-ai-facts-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/familyofficeknowledgegraph-ai/openapi/familyofficeknowledgegraph-ai-facts-json-api-openapi.yml
- filename: familyofficeknowledgegraph-ai-family-office-knowledge-graph-the-doors-api-openapi.yml
  format: yaml
  label: Family Office Knowledge Graph Family Office Knowledge Graph — The Doors API
  slug: familyofficeknowledgegraph-ai-family-office-knowledge-graph-the-doors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/familyofficeknowledgegraph-ai/openapi/familyofficeknowledgegraph-ai-family-office-knowledge-graph-the-doors-api-openapi.yml
- filename: familyofficeknowledgegraph-ai-mcp-api-openapi.yml
  format: yaml
  label: Family Office Knowledge Graph MCP API
  slug: familyofficeknowledgegraph-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/familyofficeknowledgegraph-ai/openapi/familyofficeknowledgegraph-ai-mcp-api-openapi.yml
- filename: familyofficeknowledgegraph-ai-records-api-openapi.yml
  format: yaml
  label: Family Office Knowledge Graph Records API
  slug: familyofficeknowledgegraph-ai-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/familyofficeknowledgegraph-ai/openapi/familyofficeknowledgegraph-ai-records-api-openapi.yml
- filename: familyofficeknowledgegraph-ai-resolve-api-openapi.yml
  format: yaml
  label: Family Office Knowledge Graph Resolve API
  slug: familyofficeknowledgegraph-ai-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/familyofficeknowledgegraph-ai/openapi/familyofficeknowledgegraph-ai-resolve-api-openapi.yml
- filename: familyofficeknowledgegraph-ai-seat-api-openapi.yml
  format: yaml
  label: Family Office Knowledge Graph Seat API
  slug: familyofficeknowledgegraph-ai-seat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/familyofficeknowledgegraph-ai/openapi/familyofficeknowledgegraph-ai-seat-api-openapi.yml
- filename: familyofficeknowledgegraph-ai-x402-api-openapi.yml
  format: yaml
  label: Family Office Knowledge Graph X402 API
  slug: familyofficeknowledgegraph-ai-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/familyofficeknowledgegraph-ai/openapi/familyofficeknowledgegraph-ai-x402-api-openapi.yml
consequence_counts:
  read: 10
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Family Office Knowledge Graph Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Family Office Knowledge Graph exposes 11 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Family Office Knowledge Graph
provider_slug: familyofficeknowledgegraph-ai
slug: familyofficeknowledgegraph-ai-agentic-access
source_filename: familyofficeknowledgegraph-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-07'\nmethod: generated\nsource: openapi/familyofficeknowledgegraph-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    acting: 1\n    connected: 10\n  by_consequence:\n    write: 1\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: get\n  operationId: mcpInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /resolve/{identifier}\n  method: get\n  operationId: resolve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /records/nodes.json\n  method: get\n  operationId: nodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /records/{node}/index.json\n  method: get\n  operationId: nodeIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /records/{node}/{lei}.json\n  method: get\n  operationId: record\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /facts.json\n  method: get\n  operationId: facts\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /seat\n  method: get\n  operationId: seatLane\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api\n  method: get\n  operationId: paidCall\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/receipt/{nonce}\n  method: get\n  operationId: receipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/jwks.json\n  method: get\n  operationId: x402Jwks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/familyofficeknowledgegraph-ai/agentic-access/familyofficeknowledgegraph-ai-agentic-access.yml
summary_line: 11 operations · 1 acting
tags:
- Data
- Finance
- Graph
- Public Records
- Family Offices
---
