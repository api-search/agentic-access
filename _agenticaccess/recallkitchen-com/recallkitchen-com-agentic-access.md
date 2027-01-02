---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 2
api_specs:
- filename: recallkitchen-com-mcp-api-openapi.yml
  format: yaml
  label: Recall Kitchen MCP API
  slug: recallkitchen-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recallkitchen-com/openapi/recallkitchen-com-mcp-api-openapi.yml
- filename: recallkitchen-com-recalls-api-openapi.yml
  format: yaml
  label: Recall Kitchen Recalls API
  slug: recallkitchen-com-recalls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recallkitchen-com/openapi/recallkitchen-com-recalls-api-openapi.yml
- filename: recallkitchen-com-scan-api-openapi.yml
  format: yaml
  label: Recall Kitchen Scan API
  slug: recallkitchen-com-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recallkitchen-com/openapi/recallkitchen-com-scan-api-openapi.yml
- filename: recallkitchen-com-search-api-openapi.yml
  format: yaml
  label: Recall Kitchen Search API
  slug: recallkitchen-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recallkitchen-com/openapi/recallkitchen-com-search-api-openapi.yml
consequence_counts:
  read: 2
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Recall Kitchen Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'Recall Kitchen exposes 4 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Recall Kitchen
provider_slug: recallkitchen-com
slug: recallkitchen-com-agentic-access
source_filename: recallkitchen-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/recallkitchen-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 2\n    acting: 2\n  by_consequence:\n    read: 2\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/recalls/{recall_id}\n  method: get\n  operationId: getRecall\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/scan/stream\n  method: post\n  operationId: scanStream\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/sources\n  method: get\n  operationId: searchSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcpToolsCall\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/recallkitchen-com/agentic-access/recallkitchen-com-agentic-access.yml
summary_line: 4 operations · 2 acting
tags:
- Company
- Recall
- Alerts
- Food Safety
---
