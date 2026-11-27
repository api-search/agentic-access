---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 7
api_specs:
- filename: creatica-app-backgrounds-api-openapi.yml
  format: yaml
  label: Creatica Backgrounds API
  slug: creatica-app-backgrounds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatica-app/openapi/creatica-app-backgrounds-api-openapi.yml
- filename: creatica-app-generate-api-openapi.yml
  format: yaml
  label: Creatica Generate API
  slug: creatica-app-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatica-app/openapi/creatica-app-generate-api-openapi.yml
- filename: creatica-app-mcp-api-openapi.yml
  format: yaml
  label: Creatica MCP API
  slug: creatica-app-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatica-app/openapi/creatica-app-mcp-api-openapi.yml
- filename: creatica-app-palettes-api-openapi.yml
  format: yaml
  label: Creatica Palettes API
  slug: creatica-app-palettes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatica-app/openapi/creatica-app-palettes-api-openapi.yml
- filename: creatica-app-render-api-openapi.yml
  format: yaml
  label: Creatica Render API
  slug: creatica-app-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatica-app/openapi/creatica-app-render-api-openapi.yml
- filename: creatica-app-suggest-api-openapi.yml
  format: yaml
  label: Creatica Suggest API
  slug: creatica-app-suggest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/creatica-app/openapi/creatica-app-suggest-api-openapi.yml
consequence_counts:
  read: 7
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Creatica Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Creatica exposes 9 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Creatica
provider_slug: creatica-app
slug: creatica-app-agentic-access
source_filename: creatica-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/creatica-app-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 7\n    acting: 2\n  by_consequence:\n    read: 7\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/backgrounds\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/backgrounds/{name}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/backgrounds/{name}/card\n  method: get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/backgrounds/{name}/schema\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/palettes\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/suggest\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/generate\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/render/{file}\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/creatica-app/agentic-access/creatica-app-agentic-access.yml
summary_line: 9 operations · 2 acting
tags:
- Company
- SVG
- Backgrounds
- Design Tools
- Image Generation
- Generative Art
- MCP
- CLI
- Open Source
---
