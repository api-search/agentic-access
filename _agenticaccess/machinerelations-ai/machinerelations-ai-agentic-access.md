---
acting_count: 0
action_class_counts:
  connected: 10
api_specs:
- filename: machinerelations-ai-categories-api-openapi.yml
  format: yaml
  label: Machine Relations Categories API
  slug: machinerelations-ai-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machinerelations-ai/openapi/machinerelations-ai-categories-api-openapi.yml
- filename: machinerelations-ai-domains-api-openapi.yml
  format: yaml
  label: Machine Relations Domains API
  slug: machinerelations-ai-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machinerelations-ai/openapi/machinerelations-ai-domains-api-openapi.yml
- filename: machinerelations-ai-engines-api-openapi.yml
  format: yaml
  label: Machine Relations Engines API
  slug: machinerelations-ai-engines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machinerelations-ai/openapi/machinerelations-ai-engines-api-openapi.yml
- filename: machinerelations-ai-machine-relations-index-api-api-openapi.yml
  format: yaml
  label: Machine Relations Index API
  slug: machinerelations-ai-machine-relations-index-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machinerelations-ai/openapi/machinerelations-ai-machine-relations-index-api-api-openapi.yml
- filename: machinerelations-ai-fidelity-api-openapi.yml
  format: yaml
  label: Machine Relations Fidelity API
  slug: machinerelations-ai-fidelity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machinerelations-ai/openapi/machinerelations-ai-fidelity-api-openapi.yml
- filename: machinerelations-ai-engine-changes-api-openapi.yml
  format: yaml
  label: Machine Relations Engine Changes API
  slug: machinerelations-ai-engine-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machinerelations-ai/openapi/machinerelations-ai-engine-changes-api-openapi.yml
consequence_counts:
  read: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Machine Relations Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Machine Relations exposes 10 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Machine Relations
provider_slug: machinerelations-ai
slug: machinerelations-ai-agentic-access
source_filename: machinerelations-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance\n  starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 10\n  by_consequence:\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: getIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token: &id001\n      max-ttl: 3600\n    audit: none\n- path: /categories\n  method: get\n  operationId: listCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token: *id001\n    audit: none\n- path: /categories/{category}\n  method: get\n  operationId: getCategory\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token: *id001\n    audit: none\n- path: /categories/{category}/{questionShape}\n  method: get\n  operationId: getCitedSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token: *id001\n    audit: none\n- path: /domains/{domain}\n  method: get\n  operationId: getDomain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token: *id001\n    audit: none\n- path: /fidelity\n  method: get\n  operationId: getFidelity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token: *id001\n    audit: none\n- path: /engines\n  method: get\n  operationId: listEngines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token: *id001\n    audit: none\n- path: /engines/{engine}\n  method: get\n  operationId: getEngine\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token: *id001\n    audit: none\n- path: /engines/{engine}/categories/{category}\n  method: get\n  operationId: getEngineCategory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token: *id001\n    audit: none\n- path: /engine-changes\n  method: get\n  operationId: getEngineChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token: *id001\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/machinerelations-ai/agentic-access/machinerelations-ai-agentic-access.yml
summary_line: 10 operations
tags:
- Artificial Intelligence
- Research
- Marketing
- Citations
- Machine-Relations
- Answer Engines
- Open Data
- MCP
---
