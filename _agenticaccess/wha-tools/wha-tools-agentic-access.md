---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 10
api_specs:
- filename: wha-tools-mcp-api-openapi.yml
  format: yaml
  label: WhaTools MCP API
  slug: wha-tools-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wha-tools/openapi/wha-tools-mcp-api-openapi.yml
- filename: wha-tools-open-data-api-openapi.yml
  format: yaml
  label: WhaTools Open Data API
  slug: wha-tools-open-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wha-tools/openapi/wha-tools-open-data-api-openapi.yml
- filename: wha-tools-status-api-openapi.yml
  format: yaml
  label: WhaTools Status API
  slug: wha-tools-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wha-tools/openapi/wha-tools-status-api-openapi.yml
- filename: wha-tools-tools-api-openapi.yml
  format: yaml
  label: WhaTools Tools API
  slug: wha-tools-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wha-tools/openapi/wha-tools-tools-api-openapi.yml
consequence_counts:
  read: 10
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: WhaTools Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'WhaTools exposes 14 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: WhaTools
provider_slug: wha-tools
slug: wha-tools-agentic-access
source_filename: wha-tools-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/openapi.json, openapi/wha-tools-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 10\n    acting: 4\n  by_consequence:\n    read: 10\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/data\n  method: get\n  operationId: getDataIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/data/rates.json\n\
  \  method: get\n  operationId: getDataset_rates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/data/limits.json\n  method: get\n  operationId: getDataset_limits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/data/changes.json\n  method: get\n  operationId: getDataset_changes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/link-preview\n  method: post\n  operationId: debugLinkPreview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/data\n  method: get\n  operationId: getDataIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/data/rates.json\n  method: get\n  operationId: getDataset_rates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/data/limits.json\n\
  \  method: get\n  operationId: getDataset_limits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/data/changes.json\n  method: get\n  operationId: getDataset_changes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/link-preview\n  method: post\n  operationId: debugLinkPreview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/wha-tools/agentic-access/wha-tools-agentic-access.yml
summary_line: 14 operations · 4 acting
tags:
- Company
- Tools
- WhatsApp
- Free
- Activism
---
