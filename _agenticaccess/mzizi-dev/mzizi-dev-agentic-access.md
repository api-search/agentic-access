---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 34
api_specs:
- filename: mzizi-dev-architecture-api-openapi.yml
  format: yaml
  label: Mzizi Architecture API
  slug: mzizi-dev-architecture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mzizi-dev/openapi/mzizi-dev-architecture-api-openapi.yml
- filename: mzizi-dev-brand-api-openapi.yml
  format: yaml
  label: Mzizi Brand API
  slug: mzizi-dev-brand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mzizi-dev/openapi/mzizi-dev-brand-api-openapi.yml
- filename: mzizi-dev-content-api-openapi.yml
  format: yaml
  label: Mzizi Content API
  slug: mzizi-dev-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mzizi-dev/openapi/mzizi-dev-content-api-openapi.yml
- filename: mzizi-dev-discovery-api-openapi.yml
  format: yaml
  label: Mzizi Discovery API
  slug: mzizi-dev-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mzizi-dev/openapi/mzizi-dev-discovery-api-openapi.yml
- filename: mzizi-dev-mcp-api-openapi.yml
  format: yaml
  label: Mzizi MCP API
  slug: mzizi-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mzizi-dev/openapi/mzizi-dev-mcp-api-openapi.yml
- filename: mzizi-dev-registry-api-openapi.yml
  format: yaml
  label: Mzizi Registry API
  slug: mzizi-dev-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mzizi-dev/openapi/mzizi-dev-registry-api-openapi.yml
- filename: mzizi-dev-ubuntu-api-openapi.yml
  format: yaml
  label: Mzizi Ubuntu API
  slug: mzizi-dev-ubuntu-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mzizi-dev/openapi/mzizi-dev-ubuntu-api-openapi.yml
consequence_counts:
  read: 34
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Mzizi Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 36
overview: 'Mzizi exposes 36 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 34 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Mzizi
provider_slug: mzizi-dev
slug: mzizi-dev-agentic-access
source_filename: mzizi-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/mzizi-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 36\n  by_action_class:\n    connected: 34\n    acting: 2\n  by_consequence:\n    read: 34\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: getApiDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brand\n  method: get\n  operationId: getBrandSystem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ui\n  method: get\n  operationId: getRegistryIndex\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ui/{name}\n  method: get\n  operationId: getComponent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /astro\n  method: get\n  operationId: listAstro\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /astro/{name}\n  method: get\n  operationId: getAstroComponent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ecosystem\n  method: get\n  operationId: getEcosystem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-layer\n\
  \  method: get\n  operationId: getDataLayer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pipeline\n  method: get\n  operationId: getPipeline\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sovereignty\n  method: get\n  operationId: getSovereignty\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /architecture\n  method: get\n  operationId: getArchitectureSnapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /architecture/axes\n  method: get\n  operationId: architecture-axes-gone\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /architecture/nodes/{n}\n  method: get\n  operationId: getHelixNode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /architecture/layers/{n}\n  method: get\n  operationId: architecture-layers-gone\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /architecture/frontend/axes\n  method: get\n  operationId: architecture-frontend-axes-gone\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /architecture/frontend/layers\n\
  \  method: get\n  operationId: architecture-frontend-layers-gone\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ubuntu/pillars\n  method: get\n  operationId: getUbuntuPillars\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ubuntu/principles\n  method: get\n  operationId: getUbuntuPrinciples\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /docs\n  method: get\n  operationId: listDocs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /docs/{slug}\n  method: get\n  operationId: getDoc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /changelog\n  method: get\n  operationId: listChangelog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /changelog/{version}\n  method: get\n  operationId: getRelease\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /skills\n  method: get\n  operationId: listSkills\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /skills/summary\n  method: get\n  operationId: getSkillsSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /skills/{name}\n  method: get\n  operationId: getSkill\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/instructions\n  method: get\n  operationId: listAiInstructions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai/instructions/{name}\n  method: get\n  operationId: getAiInstruction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ui/{name}/docs\n\
  \  method: get\n  operationId: getComponentDocs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ui/{name}/versions\n  method: get\n  operationId: getComponentVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcpJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: get\n  operationId: mcpSse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: delete\n  operationId:\
  \ mcpCleanup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: options\n  operationId: mcpCors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/mzizi-dev/agentic-access/mzizi-dev-agentic-access.yml
summary_line: 36 operations · 2 acting
tags:
- Programming Language
- Open Source
- Rust
- Compilers
- UI Components
---
