---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 19
api_specs:
- filename: eloragrid-ai-mcp-api-openapi.yml
  format: yaml
  label: Elora MCP
  slug: elora-mcp
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-mcp-api-openapi.yml
- filename: eloragrid-ai-agent-keys-api-openapi.yml
  format: yaml
  label: Elora Grid Agent Keys API
  slug: eloragrid-ai-agent-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-agent-keys-api-openapi.yml
- filename: eloragrid-ai-allowance-api-openapi.yml
  format: yaml
  label: Elora Grid Allowance API
  slug: eloragrid-ai-allowance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-allowance-api-openapi.yml
- filename: eloragrid-ai-artifacts-api-openapi.yml
  format: yaml
  label: Elora Grid Artifacts API
  slug: eloragrid-ai-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-artifacts-api-openapi.yml
- filename: eloragrid-ai-cables-api-openapi.yml
  format: yaml
  label: Elora Grid Cables API
  slug: eloragrid-ai-cables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-cables-api-openapi.yml
- filename: eloragrid-ai-capabilities-api-openapi.yml
  format: yaml
  label: Elora Grid Capabilities API
  slug: eloragrid-ai-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-capabilities-api-openapi.yml
- filename: eloragrid-ai-deliveries-api-openapi.yml
  format: yaml
  label: Elora Grid Deliveries API
  slug: eloragrid-ai-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-deliveries-api-openapi.yml
- filename: eloragrid-ai-documents-api-openapi.yml
  format: yaml
  label: Elora Grid Documents API
  slug: eloragrid-ai-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-documents-api-openapi.yml
- filename: eloragrid-ai-items-api-openapi.yml
  format: yaml
  label: Elora Grid Items API
  slug: eloragrid-ai-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-items-api-openapi.yml
- filename: eloragrid-ai-tools-api-openapi.yml
  format: yaml
  label: Elora Grid Tools API
  slug: eloragrid-ai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-tools-api-openapi.yml
consequence_counts:
  physical: 1
  read: 19
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Elora Grid Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /mcp
operation_count: 21
overview: 'Elora Grid exposes 21 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read, 1 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Elora Grid
provider_slug: eloragrid-ai
slug: eloragrid-ai-agentic-access
source_filename: eloragrid-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/eloragrid-ai-cad-discovery-api-openapi.yml, openapi/eloragrid-ai-equipment-library-api-openapi.yml,\n  openapi/eloragrid-ai-mcp-api-openapi.yml, openapi/eloragrid-ai-power-cable-data-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 19\n    acting: 2\n  by_consequence:\n    read: 19\n    write: 1\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /tools/cad-library/artifacts/{record}\n  method: get\n  operationId: listCadArtifactAccess\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/cad-library/download/{record}/{file}\n\
  \  method: get\n  operationId: downloadOfficialCad\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/cad-library/catalogue.json\n  method: get\n  operationId: searchOfficialCad\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/cad-library/entries/{asset}\n  method: get\n  operationId: readOfficialCadSource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deliveries/{token}/download\n  method: get\n  operationId: downloadAdmittedEloraAttachment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /items\n  method: get\n  operationId: searchCad\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /items/{id}\n  method: get\n  operationId: getCadItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /items/{id}/related\n  method: get\n  operationId: getRelatedCad\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /items/{id}/artifacts\n  method: get\n  operationId: listCadArtifacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deliveries\n  method: post\n  operationId: prepareCadDownloads\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /artifacts/{id}/download\n  method: get\n  operationId: downloadCadArtifact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /capabilities\n  method: get\n  operationId: getCadCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /allowance\n  method: get\n  operationId: getCadAllowance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /documents/{id}/download\n  method: get\n  operationId: downloadEquipmentDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /items/{id}/documents\n  method: get\n  operationId: getEquipmentDocuments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /items/{id}/preview\n  method: get\n  operationId: getCadItemPreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent-keys\n  method: post\n  operationId: createAgentKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcpMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - mcp:connect\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: get\n  operationId: mcpStream\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cables\n  method: get\n  operationId: search_cables\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cables/{id}\n  method: get\n  operationId: get_cable\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/eloragrid-ai/agentic-access/eloragrid-ai-agentic-access.yml
summary_line: 21 operations · 2 acting
tags:
- Company
- Electrical Engineering
- CAD
- Engineering Drawings
- Energy
- AI Drafting
- Equipment Data
- MCP
- Agent-Native
---
