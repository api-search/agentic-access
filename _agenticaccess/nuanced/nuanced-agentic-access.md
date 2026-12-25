---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 7
api_specs:
- filename: nuanced-file-api-openapi.yml
  format: yaml
  label: Nuanced File API
  slug: nuanced-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuanced/openapi/nuanced-file-api-openapi.yml
- filename: nuanced-symbol-api-openapi.yml
  format: yaml
  label: Nuanced Symbol API
  slug: nuanced-symbol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuanced/openapi/nuanced-symbol-api-openapi.yml
- filename: nuanced-system-api-openapi.yml
  format: yaml
  label: Nuanced System API
  slug: nuanced-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuanced/openapi/nuanced-system-api-openapi.yml
consequence_counts:
  read: 7
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Nuanced Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Nuanced exposes 8 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Nuanced
provider_slug: nuanced
slug: nuanced-agentic-access
source_filename: nuanced-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/nuanced-lsp-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 7\n    acting: 1\n  by_consequence:\n    read: 7\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /symbol/definitions-in-file\n  method: get\n  operationId: definitions_in_file\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /symbol/find-definition\n  method: post\n  operationId: find_definition\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /symbol/find-identifier\n\
  \  method: post\n  operationId: find_identifier\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /symbol/find-referenced-symbols\n  method: post\n  operationId: find_referenced_symbols\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /symbol/find-references\n  method: post\n  operationId: find_references\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /system/health\n  method: get\n  operationId: health_check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspace/list-files\n  method: get\n  operationId: list_files\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspace/read-source-code\n  method: post\n  operationId: read_source_code\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/nuanced/agentic-access/nuanced-agentic-access.yml
summary_line: 8 operations · 1 acting
tags:
- Company
- Developer Tools
- Documentation
- AI Agents
- Model Context Protocol
- Collaboration
- Desktop Application
---
