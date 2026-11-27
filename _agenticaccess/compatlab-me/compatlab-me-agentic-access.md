---
acting_count: 0
action_class_counts:
  connected: 5
api_specs:
- filename: compatlab-me-packages-api-openapi.yml
  format: yaml
  label: CompatLab Packages API
  slug: compatlab-me-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compatlab-me/openapi/compatlab-me-packages-api-openapi.yml
- filename: compatlab-me-reports-api-openapi.yml
  format: yaml
  label: CompatLab Reports API
  slug: compatlab-me-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compatlab-me/openapi/compatlab-me-reports-api-openapi.yml
- filename: compatlab-me-scans-api-openapi.yml
  format: yaml
  label: CompatLab Scans API
  slug: compatlab-me-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compatlab-me/openapi/compatlab-me-scans-api-openapi.yml
- filename: compatlab-me-search-api-openapi.yml
  format: yaml
  label: CompatLab Search API
  slug: compatlab-me-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compatlab-me/openapi/compatlab-me-search-api-openapi.yml
consequence_counts:
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CompatLab Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'CompatLab exposes 5 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CompatLab
provider_slug: compatlab-me
slug: compatlab-me-agentic-access
source_filename: compatlab-me-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/compatlab-me-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 5\n  by_consequence:\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/search\n  method: get\n  operationId: searchPackages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/packages\n  method: get\n  operationId: getPackage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports/{id}\n  method: get\n  operationId: getReport\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/scans/{id}\n  method: get\n  operationId: getScanProgress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports/{id}/summary\n  method: get\n  operationId: getReportSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/compatlab-me/agentic-access/compatlab-me-agentic-access.yml
summary_line: 5 operations
tags:
- Company
- npm
- JavaScript
- Node.js
- Bun
- Deno
- Compatibility Testing
- Developer Tools
- Open Source
- MCP
---
