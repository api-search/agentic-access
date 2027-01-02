---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 6
api_specs:
- filename: getissuer-ai-events-api-openapi.yml
  format: yaml
  label: Allooloo Issuer Events API
  slug: getissuer-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getissuer-ai/openapi/getissuer-ai-events-api-openapi.yml
- filename: getissuer-ai-facts-json-api-openapi.yml
  format: yaml
  label: Allooloo Issuer Facts.json API
  slug: getissuer-ai-facts-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getissuer-ai/openapi/getissuer-ai-facts-json-api-openapi.yml
- filename: getissuer-ai-llms-txt-api-openapi.yml
  format: yaml
  label: Allooloo Issuer Llms.txt API
  slug: getissuer-ai-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getissuer-ai/openapi/getissuer-ai-llms-txt-api-openapi.yml
- filename: getissuer-ai-mcp-api-openapi.yml
  format: yaml
  label: Allooloo Issuer MCP API
  slug: getissuer-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getissuer-ai/openapi/getissuer-ai-mcp-api-openapi.yml
- filename: getissuer-ai-nodes-json-api-openapi.yml
  format: yaml
  label: Allooloo Issuer Nodes.json API
  slug: getissuer-ai-nodes-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getissuer-ai/openapi/getissuer-ai-nodes-json-api-openapi.yml
- filename: getissuer-ai-record-api-openapi.yml
  format: yaml
  label: Allooloo Issuer Record API
  slug: getissuer-ai-record-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getissuer-ai/openapi/getissuer-ai-record-api-openapi.yml
- filename: getissuer-ai-well-known-api-openapi.yml
  format: yaml
  label: Allooloo Issuer .well Known API
  slug: getissuer-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getissuer-ai/openapi/getissuer-ai-well-known-api-openapi.yml
consequence_counts:
  read: 6
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Allooloo Issuer Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Allooloo Issuer exposes 7 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Allooloo Issuer
provider_slug: getissuer-ai
slug: getissuer-ai-agentic-access
source_filename: getissuer-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/getissuer-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    acting: 1\n    connected: 6\n  by_consequence:\n    write: 1\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /mcp\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /record/{node}/{exchange}/{code}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /events/{node}/{exchange}/{code}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /nodes.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /facts.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent-card.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/getissuer-ai/agentic-access/getissuer-ai-agentic-access.yml
summary_line: 7 operations · 1 acting
tags:
- Company
- Capital Markets
- Financial Data
- MCP
- AI Agents
- Issuer Data
- x402
- Know Your Product
---
