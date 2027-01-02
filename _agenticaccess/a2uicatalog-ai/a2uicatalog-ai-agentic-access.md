---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 11
api_specs:
- filename: a2uicatalog-ai-catalog-api-openapi.yml
  format: yaml
  label: A2UI Atomic Catalog Catalog API
  slug: a2uicatalog-ai-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2uicatalog-ai/openapi/a2uicatalog-ai-catalog-api-openapi.yml
- filename: a2uicatalog-ai-compose-api-openapi.yml
  format: yaml
  label: A2UI Atomic Catalog Compose API
  slug: a2uicatalog-ai-compose-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2uicatalog-ai/openapi/a2uicatalog-ai-compose-api-openapi.yml
- filename: a2uicatalog-ai-data-api-openapi.yml
  format: yaml
  label: A2UI Atomic Catalog Data API
  slug: a2uicatalog-ai-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2uicatalog-ai/openapi/a2uicatalog-ai-data-api-openapi.yml
- filename: a2uicatalog-ai-mcp-api-openapi.yml
  format: yaml
  label: A2UI Atomic Catalog MCP API
  slug: a2uicatalog-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2uicatalog-ai/openapi/a2uicatalog-ai-mcp-api-openapi.yml
- filename: a2uicatalog-ai-render-api-openapi.yml
  format: yaml
  label: A2UI Atomic Catalog Render API
  slug: a2uicatalog-ai-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2uicatalog-ai/openapi/a2uicatalog-ai-render-api-openapi.yml
consequence_counts:
  read: 11
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: A2UI Atomic Catalog Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'A2UI Atomic Catalog exposes 17 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: A2UI Atomic Catalog
provider_slug: a2uicatalog-ai
slug: a2uicatalog-ai-agentic-access
source_filename: a2uicatalog-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/a2uicatalog-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 11\n    acting: 6\n  by_consequence:\n    read: 11\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /mcp\n  method: get\n  operationId: describeMcpServer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcpJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /spec.json\n  method: get\n  operationId: getCatalogSpec\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalogue/index.json\n  method: get\n  operationId: getCatalogIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalogue/atoms-json-schema.json\n  method: get\n  operationId: getAtomJsonSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/ard.json\n  method: get\n  operationId: getCanonicalArdCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/ai-catalog.json\n\
  \  method: get\n  operationId: getArdCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/render\n  method: post\n  operationId: renderSurface\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/render/jobs\n  method: post\n  operationId: createRenderJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/render/jobs/{job_id}\n  method: get\n  operationId: getRenderJob\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/render/jobs/{job_id}/result\n  method: get\n  operationId: getRenderJobResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/render/batch\n  method: post\n  operationId: renderSurfaceBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/compose\n  method: post\n  operationId: composeFromText\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/data/{source}\n  method: get\n  operationId: getDeclaredDataSource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ask\n  method: get\n  operationId: askCatalogGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ask\n  method: post\n  operationId: askCatalogPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /s/{id}\n  method: get\n  operationId: getPublishedSurface\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/a2uicatalog-ai/agentic-access/a2uicatalog-ai-agentic-access.yml
summary_line: 17 operations · 6 acting
tags:
- Company
- A2UI
- Generative UI
- MCP
- AI Agents
- User Interface
- Rendering
- Open Source
---
