---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 4
api_specs:
- filename: openbash-ai-changelog-api-openapi.yml
  format: yaml
  label: OpenBash AI Changelog API
  slug: openbash-ai-changelog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openbash-ai/openapi/openbash-ai-changelog-api-openapi.yml
- filename: openbash-ai-exec-api-openapi.yml
  format: yaml
  label: OpenBash AI Exec API
  slug: openbash-ai-exec-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openbash-ai/openapi/openbash-ai-exec-api-openapi.yml
- filename: openbash-ai-programs-api-openapi.yml
  format: yaml
  label: OpenBash AI Programs API
  slug: openbash-ai-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openbash-ai/openapi/openbash-ai-programs-api-openapi.yml
consequence_counts:
  read: 4
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: OpenBash AI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'OpenBash AI exposes 5 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: OpenBash AI
provider_slug: openbash-ai
slug: openbash-ai-agentic-access
source_filename: openbash-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/openbash-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 4\n    acting: 1\n  by_consequence:\n    read: 4\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/changelog\n  method: get\n  operationId: getChangelog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/programs\n  method: get\n  operationId: listPrograms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/programs/{slug}\n  method:\
  \ get\n  operationId: getProgram\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/programs/{slug}/surface/{read}\n  method: get\n  operationId: readProgramSurface\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/exec\n  method: post\n  operationId: exec\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/openbash-ai/agentic-access/openbash-ai-agentic-access.yml
summary_line: 5 operations · 1 acting
tags:
- Data
- MCP
- Bash
- PrimaryData
---
