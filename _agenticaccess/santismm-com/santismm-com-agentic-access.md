---
acting_count: 0
action_class_counts:
  connected: 26
api_specs:
- filename: santismm-com-architectures-api-openapi.yml
  format: yaml
  label: Santiago Santa María Morales Architectures API
  slug: santismm-com-architectures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santismm-com/openapi/santismm-com-architectures-api-openapi.yml
- filename: santismm-com-discovery-api-openapi.yml
  format: yaml
  label: Santiago Santa María Morales Discovery API
  slug: santismm-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santismm-com/openapi/santismm-com-discovery-api-openapi.yml
- filename: santismm-com-governance-api-openapi.yml
  format: yaml
  label: Santiago Santa María Morales Governance API
  slug: santismm-com-governance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santismm-com/openapi/santismm-com-governance-api-openapi.yml
- filename: santismm-com-graph-api-openapi.yml
  format: yaml
  label: Santiago Santa María Morales Graph API
  slug: santismm-com-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santismm-com/openapi/santismm-com-graph-api-openapi.yml
- filename: santismm-com-handbook-api-openapi.yml
  format: yaml
  label: Santiago Santa María Morales Handbook API
  slug: santismm-com-handbook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santismm-com/openapi/santismm-com-handbook-api-openapi.yml
- filename: santismm-com-homeric-atlas-api-openapi.yml
  format: yaml
  label: Santiago Santa María Morales Homeric Atlas API
  slug: santismm-com-homeric-atlas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santismm-com/openapi/santismm-com-homeric-atlas-api-openapi.yml
- filename: santismm-com-knowledge-api-openapi.yml
  format: yaml
  label: Santiago Santa María Morales Knowledge API
  slug: santismm-com-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santismm-com/openapi/santismm-com-knowledge-api-openapi.yml
- filename: santismm-com-matrix-api-openapi.yml
  format: yaml
  label: Santiago Santa María Morales Matrix API
  slug: santismm-com-matrix-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santismm-com/openapi/santismm-com-matrix-api-openapi.yml
- filename: santismm-com-patterns-api-openapi.yml
  format: yaml
  label: Santiago Santa María Morales Patterns API
  slug: santismm-com-patterns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santismm-com/openapi/santismm-com-patterns-api-openapi.yml
- filename: santismm-com-taxonomy-api-openapi.yml
  format: yaml
  label: Santiago Santa María Morales Taxonomy API
  slug: santismm-com-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/santismm-com/openapi/santismm-com-taxonomy-api-openapi.yml
consequence_counts:
  read: 26
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Santiago Santa María Morales Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 26
overview: 'Santiago Santa María Morales exposes 26 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 26 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Santiago Santa María Morales
provider_slug: santismm-com
slug: santismm-com-agentic-access
source_filename: santismm-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/santismm-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    connected: 26\n  by_consequence:\n    read: 26\n  human_in_the_loop_required: 0\noperations:\n- path: /api/knowledge\n  method: get\n  operationId: list_knowledge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/knowledge/{slug}\n  method: get\n  operationId: get_knowledge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/patterns\n  method: get\n  operationId: list_patterns\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/patterns/{slug}\n  method: get\n  operationId: get_patterns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/architectures\n  method: get\n  operationId: list_architectures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/architectures/{slug}\n  method: get\n  operationId: get_architectures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/governance\n  method: get\n  operationId: list_governance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/governance/{slug}\n  method: get\n  operationId: get_governance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/handbook\n  method: get\n  operationId: list_handbook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/handbook/{id}\n  method: get\n  operationId: get_handbook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/graph.json\n  method: get\n  operationId: get_graph\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/control-matrix\n  method: get\n  operationId: get_control_matrix\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/harness-scorecard\n  method: get\n  operationId: get_harness_scorecard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/harness-maturity\n  method: get\n  operationId: get_harness_maturity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /control-matrix.csv\n  method: get\n  operationId: get_control_matrix_csv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent-taxonomy.json\n  method: get\n  operationId: get_agent_taxonomy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/homeric/places\n  method: get\n  operationId: list_homeric_places\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/homeric/places/{slug}\n  method: get\n  operationId: get_homeric_place\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/homeric/episodes\n  method: get\n  operationId: list_homeric_episodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/homeric/episodes/{slug}\n  method: get\n  operationId: get_homeric_episode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/homeric/routes\n  method:\
  \ get\n  operationId: list_homeric_routes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/homeric/routes/{slug}\n  method: get\n  operationId: get_homeric_route\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/homeric-atlas.json\n  method: get\n  operationId: get_homeric_atlas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/homeric/places.geojson\n  method: get\n  operationId: get_homeric_places_geojson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/homeric/routes.geojson\n  method: get\n  operationId: get_homeric_routes_geojson\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai-index.json\n  method: get\n  operationId: get_ai_index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/santismm-com/agentic-access/santismm-com-agentic-access.yml
summary_line: 26 operations
tags:
- Artificial Intelligence
- Robotics
- Applied AI
- Technology
- Thought Leadership
---
