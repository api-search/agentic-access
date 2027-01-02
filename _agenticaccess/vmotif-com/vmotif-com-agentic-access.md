---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 5
api_specs:
- filename: vmotif-com-catalog-api-openapi.yml
  format: yaml
  label: Vmotif Catalog API
  slug: vmotif-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vmotif-com/openapi/vmotif-com-catalog-api-openapi.yml
- filename: vmotif-com-generations-api-openapi.yml
  format: yaml
  label: Vmotif Generations API
  slug: vmotif-com-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vmotif-com/openapi/vmotif-com-generations-api-openapi.yml
- filename: vmotif-com-images-api-openapi.yml
  format: yaml
  label: Vmotif Images API
  slug: vmotif-com-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vmotif-com/openapi/vmotif-com-images-api-openapi.yml
- filename: vmotif-com-workflows-api-openapi.yml
  format: yaml
  label: Vmotif Workflows API
  slug: vmotif-com-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vmotif-com/openapi/vmotif-com-workflows-api-openapi.yml
consequence_counts:
  read: 5
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Vmotif Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Vmotif exposes 8 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Vmotif
provider_slug: vmotif-com
slug: vmotif-com-agentic-access
source_filename: vmotif-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/vmotif-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    acting: 3\n    connected: 5\n  by_consequence:\n    write: 3\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /generations\n  method: post\n  operationId: createGeneration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /generations/{id}\n  method: get\n  operationId: getGeneration\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /images/transforms\n  method: post\n  operationId: transformImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workflows\n  method: get\n  operationId: listWorkflows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workflows/{id}/runs\n  method: post\n  operationId: runWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workflows/{id}/runs/{runId}\n  method: get\n  operationId: getWorkflowRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/vmotif-com/agentic-access/vmotif-com-agentic-access.yml
summary_line: 8 operations · 3 acting
tags:
- UI Generation
- Brand Assets
---
