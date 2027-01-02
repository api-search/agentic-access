---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 7
api_specs:
- filename: pressa-dev-account-api-openapi.yml
  format: yaml
  label: Pressa Account API
  slug: pressa-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressa-dev/openapi/pressa-dev-account-api-openapi.yml
- filename: pressa-dev-compile-api-openapi.yml
  format: yaml
  label: Pressa Compile API
  slug: pressa-dev-compile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressa-dev/openapi/pressa-dev-compile-api-openapi.yml
- filename: pressa-dev-mcp-api-openapi.yml
  format: yaml
  label: Pressa MCP API
  slug: pressa-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressa-dev/openapi/pressa-dev-mcp-api-openapi.yml
- filename: pressa-dev-public-templates-api-openapi.yml
  format: yaml
  label: Pressa public templates API
  slug: pressa-dev-public-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressa-dev/openapi/pressa-dev-public-templates-api-openapi.yml
- filename: pressa-dev-render-api-openapi.yml
  format: yaml
  label: Pressa Render API
  slug: pressa-dev-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressa-dev/openapi/pressa-dev-render-api-openapi.yml
- filename: pressa-dev-templates-api-openapi.yml
  format: yaml
  label: Pressa Templates API
  slug: pressa-dev-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressa-dev/openapi/pressa-dev-templates-api-openapi.yml
consequence_counts:
  read: 7
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Pressa Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'Pressa exposes 14 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Pressa
provider_slug: pressa-dev
slug: pressa-dev-agentic-access
source_filename: pressa-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/pressa-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    acting: 7\n    connected: 7\n  by_consequence:\n    write: 7\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/compile\n  method: post\n  operationId: compile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /compile\n  method: get\n  operationId: compileFromLink\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/templates\n  method: get\n  operationId: listTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/templates\n  method: post\n  operationId: saveTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/templates/{id}\n  method: get\n  operationId: getTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/templates/{id}\n  method: delete\n  operationId: deleteTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/templates/{id}/render\n  method: post\n  operationId: renderTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/templates/{id}/promote\n  method: post\n  operationId: promoteTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n  \
  \  token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: get\n  operationId: mcpStream\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public_templates\n  method: get\n  operationId: listPublicTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public_templates/{slug}\n  method: get\n  operationId: getPublicTemplate\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public_templates/{slug}/render\n  method: post\n  operationId: renderPublicTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/pressa-dev/agentic-access/pressa-dev-agentic-access.yml
summary_line: 14 operations · 7 acting
tags:
- Artificial Intelligence
- Document Generation
- LaTeX
- PDF
- Software-as-a-Service
- Company
---
