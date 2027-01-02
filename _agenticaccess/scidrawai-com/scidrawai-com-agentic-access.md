---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 5
api_specs:
- filename: scidrawai-com-flowcharts-api-openapi.yml
  format: yaml
  label: SciDraw AI Flowcharts API
  slug: scidrawai-com-flowcharts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scidrawai-com/openapi/scidrawai-com-flowcharts-api-openapi.yml
- filename: scidrawai-com-lab-templates-api-openapi.yml
  format: yaml
  label: SciDraw AI Lab Templates API
  slug: scidrawai-com-lab-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scidrawai-com/openapi/scidrawai-com-lab-templates-api-openapi.yml
- filename: scidrawai-com-mcp-api-openapi.yml
  format: yaml
  label: SciDraw AI MCP API
  slug: scidrawai-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scidrawai-com/openapi/scidrawai-com-mcp-api-openapi.yml
- filename: scidrawai-com-publishing-specs-api-openapi.yml
  format: yaml
  label: SciDraw AI Publishing Specs API
  slug: scidrawai-com-publishing-specs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scidrawai-com/openapi/scidrawai-com-publishing-specs-api-openapi.yml
consequence_counts:
  physical: 1
  read: 5
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SciDraw AI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/mcp
operation_count: 11
overview: 'SciDraw AI exposes 11 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 5 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SciDraw AI
provider_slug: scidrawai-com
slug: scidrawai-com-agentic-access
source_filename: scidrawai-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: generated\nsource: openapi/scidrawai-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 5\n    acting: 6\n  by_consequence:\n    read: 5\n    physical: 1\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/mcp\n  method: get\n  operationId: getMcpServerInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp\n  method: post\n  operationId: callMcpEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n\
  \      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/prisma\n  method: post\n  operationId: generatePrismaFlowchart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/consort\n  method: post\n  operationId: generateConsortFlowchart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/graphical-abstract-specs\n  method: get\n  operationId: getGraphicalAbstractSpecs\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/graphical-abstract-specs\n  method: post\n  operationId: checkGraphicalAbstractSpec\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/journal-figure-specs\n  method: get\n  operationId: getJournalFigureSpecs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/journal-figure-specs\n  method: post\n  operationId: checkJournalFigureSpec\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/well-plate\n  method: post\n  operationId: generateWellPlateMap\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/poster-spec\n  method: get\n  operationId: getPosterSpec\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/poster-spec\n  method: post\n  operationId: calculatePosterSpec\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/scidrawai-com/agentic-access/scidrawai-com-agentic-access.yml
summary_line: 11 operations · 6 acting
tags:
- Scientific Drawing
- AI Illustration
- Research Figures
- Vector Export
---
