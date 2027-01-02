---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 13
api_specs:
- filename: rmcp-dev-categories-api-openapi.yml
  format: yaml
  label: rmcp-dev Categories API
  slug: rmcp-dev-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rmcp-dev/openapi/rmcp-dev-categories-api-openapi.yml
- filename: rmcp-dev-health-api-openapi.yml
  format: yaml
  label: rmcp-dev Health API
  slug: rmcp-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rmcp-dev/openapi/rmcp-dev-health-api-openapi.yml
- filename: rmcp-dev-mcp-api-openapi.yml
  format: yaml
  label: rmcp-dev MCP API
  slug: rmcp-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rmcp-dev/openapi/rmcp-dev-mcp-api-openapi.yml
- filename: rmcp-dev-recently-added-api-openapi.yml
  format: yaml
  label: rmcp-dev Recently Added API
  slug: rmcp-dev-recently-added-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rmcp-dev/openapi/rmcp-dev-recently-added-api-openapi.yml
- filename: rmcp-dev-search-api-openapi.yml
  format: yaml
  label: rmcp-dev Search API
  slug: rmcp-dev-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rmcp-dev/openapi/rmcp-dev-search-api-openapi.yml
- filename: rmcp-dev-servers-api-openapi.yml
  format: yaml
  label: rmcp-dev Servers API
  slug: rmcp-dev-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rmcp-dev/openapi/rmcp-dev-servers-api-openapi.yml
- filename: rmcp-dev-tools-api-openapi.yml
  format: yaml
  label: rmcp-dev Tools API
  slug: rmcp-dev-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rmcp-dev/openapi/rmcp-dev-tools-api-openapi.yml
consequence_counts:
  read: 13
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: rmcp-dev Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'rmcp-dev exposes 14 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: rmcp-dev
provider_slug: rmcp-dev
slug: rmcp-dev-agentic-access
source_filename: rmcp-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/rmcp-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 13\n    acting: 1\n  by_consequence:\n    read: 13\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/search\n  method: get\n  operationId: searchMcpServers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/servers/search\n  method: get\n  operationId: searchMcpServersV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/search\n\
  \  method: get\n  operationId: searchMcpToolsV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/servers/{id}\n  method: get\n  operationId: getMcpServerV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/{id}\n  method: get\n  operationId: getMcpToolV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/servers/{id}/install\n  method: get\n  operationId: getMcpInstallV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/servers/{id}/trust\n  method: get\n  operationId: getMcpTrustV1\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/servers/{id}/status\n  method: get\n  operationId: getMcpStatusV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/servers/compare\n  method: get\n  operationId: compareMcpServersV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/recently-added\n  method: get\n  operationId: listRecentlyAddedMcpServers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/categories\n  method: get\n  operationId: listMcpCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/servers/{domain}\n  method: get\n  operationId: getMcpServer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/rmcp-dev/agentic-access/rmcp-dev-agentic-access.yml
summary_line: 14 operations · 1 acting
tags:
- Directory
- MCP
- Developer Tools
- API Tools
- Search
- Cloud Services
---
