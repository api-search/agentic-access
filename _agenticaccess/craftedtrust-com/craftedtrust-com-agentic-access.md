---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 7
api_specs:
- filename: craftedtrust-com-mcp-api-openapi.yml
  format: yaml
  label: CraftedTrust MCP API
  slug: craftedtrust-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftedtrust-com/openapi/craftedtrust-com-mcp-api-openapi.yml
- filename: craftedtrust-com-public-api-openapi.yml
  format: yaml
  label: CraftedTrust Public API
  slug: craftedtrust-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftedtrust-com/openapi/craftedtrust-com-public-api-openapi.yml
- filename: craftedtrust-com-publisher-api-openapi.yml
  format: yaml
  label: CraftedTrust Publisher API
  slug: craftedtrust-com-publisher-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftedtrust-com/openapi/craftedtrust-com-publisher-api-openapi.yml
consequence_counts:
  read: 7
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CraftedTrust Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'CraftedTrust exposes 8 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CraftedTrust
provider_slug: craftedtrust-com
slug: craftedtrust-com-agentic-access
source_filename: craftedtrust-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/craftedtrust-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 7\n    acting: 1\n  by_consequence:\n    read: 7\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/search\n  method: get\n  operationId: searchServers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/badge\n  method: get\n  operationId:\
  \ getBadgeByQuery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent.json\n  method: get\n  operationId: getAgentMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/server/{url}\n  method: get\n  operationId: getServerProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/server/{url}/report\n  method: get\n  operationId: getServerReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/server/{url}/badge\n  method: get\n  operationId: getServerBadge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/scan\n  method: post\n  operationId: triggerPublicScan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/craftedtrust-com/agentic-access/craftedtrust-com-agentic-access.yml
summary_line: 8 operations · 1 acting
tags:
- Company
- MCP
- AI Agents
- Security
- Trust Registry
- Security Scanning
---
