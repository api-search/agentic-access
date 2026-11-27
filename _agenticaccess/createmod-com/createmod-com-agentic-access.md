---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 10
api_specs:
- filename: createmod-com-analytics-api-openapi.yml
  format: yaml
  label: CreateMod.com Analytics API
  slug: createmod-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/createmod-com/openapi/createmod-com-analytics-api-openapi.yml
- filename: createmod-com-mod-integration-api-openapi.yml
  format: yaml
  label: CreateMod.com Mod Integration API
  slug: createmod-com-mod-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/createmod-com/openapi/createmod-com-mod-integration-api-openapi.yml
- filename: createmod-com-schematics-api-openapi.yml
  format: yaml
  label: CreateMod.com Schematics API
  slug: createmod-com-schematics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/createmod-com/openapi/createmod-com-schematics-api-openapi.yml
consequence_counts:
  read: 10
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CreateMod.com Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'CreateMod.com exposes 12 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CreateMod.com
provider_slug: createmod-com
slug: createmod-com-agentic-access
source_filename: createmod-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/createmod-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 10\n    acting: 2\n  by_consequence:\n    read: 10\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/schematics\n  method: get\n  operationId: listSchematics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/schematics/{name}\n  method: get\n  operationId: getSchematic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/home\n  method:\
  \ get\n  operationId: getHome\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/schematics/filters\n  method: get\n  operationId: getFilters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/schematics/changes\n  method: get\n  operationId: getSchematicChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/schematics/stats\n  method: get\n  operationId: getSchematicBulkStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/schematics/{name}/download\n  method: get\n  operationId: downloadSchematic\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/schematics/{name}/comments\n  method: get\n  operationId: getSchematicComments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/schematics/upload\n  method: post\n  operationId: uploadSchematic\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/schematics/{name}/stats\n  method: get\n  operationId: getSchematicStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/user/stats\n  method: get\n  operationId: getUserStats\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mod/download\n  method: post\n  operationId: modDownload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/createmod-com/agentic-access/createmod-com-agentic-access.yml
summary_line: 12 operations · 2 acting
tags:
- Company
- Minecraft
- Gaming
- Schematics
- Create Mod
- Community
- User Generated Content
- REST API
---
