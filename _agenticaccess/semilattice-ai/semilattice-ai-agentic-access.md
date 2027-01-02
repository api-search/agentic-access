---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 10
api_specs:
- filename: semilattice-ai-context-api-openapi.yml
  format: yaml
  label: Semilattice Context API
  slug: semilattice-ai-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semilattice-ai/openapi/semilattice-ai-context-api-openapi.yml
- filename: semilattice-ai-projects-api-openapi.yml
  format: yaml
  label: Semilattice Projects API
  slug: semilattice-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semilattice-ai/openapi/semilattice-ai-projects-api-openapi.yml
- filename: semilattice-ai-rounds-api-openapi.yml
  format: yaml
  label: Semilattice Rounds API
  slug: semilattice-ai-rounds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semilattice-ai/openapi/semilattice-ai-rounds-api-openapi.yml
- filename: semilattice-ai-simulation-schema-api-openapi.yml
  format: yaml
  label: Semilattice Simulation Schema API
  slug: semilattice-ai-simulation-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semilattice-ai/openapi/semilattice-ai-simulation-schema-api-openapi.yml
- filename: semilattice-ai-simulations-api-openapi.yml
  format: yaml
  label: Semilattice Simulations API
  slug: semilattice-ai-simulations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semilattice-ai/openapi/semilattice-ai-simulations-api-openapi.yml
- filename: semilattice-ai-user-models-api-openapi.yml
  format: yaml
  label: Semilattice User Models API
  slug: semilattice-ai-user-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semilattice-ai/openapi/semilattice-ai-user-models-api-openapi.yml
consequence_counts:
  read: 10
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Semilattice Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 26
overview: 'Semilattice exposes 26 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 16 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Semilattice
provider_slug: semilattice-ai
slug: semilattice-ai-agentic-access
source_filename: semilattice-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/semilattice-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    connected: 10\n    acting: 16\n  by_consequence:\n    read: 10\n    write: 16\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/user-models\n  method: get\n  operationId: list_user_models_route_v1_user_models_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/user-models/{user_model_id}/attributes\n  method: get\n  operationId: list_attributes_route_v1_user_models__user_model_id__attributes_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/user-models/{user_model_id}/segments\n  method: post\n  operationId: create_segment_route_v1_user_models__user_model_id__segments_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/user-models/{segment_id}\n  method: patch\n  operationId: edit_segment_route_v1_user_models__segment_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/simulation-schema\n  method: get\n  operationId: get_simulation_schema_v1_simulation_schema_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/simulations\n  method: get\n  operationId: list_simulations_route_v1_simulations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/simulations\n  method: post\n  operationId: create_simulation_route_v1_simulations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/simulations/{simulation_id}\n  method: get\n  operationId: get_simulation_route_v1_simulations__simulation_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/simulations/{simulation_id}\n  method: patch\n  operationId: move_simulation_route_v1_simulations__simulation_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/simulations/{simulation_id}\n  method: delete\n  operationId: delete_simulation_route_v1_simulations__simulation_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/simulations/{simulation_id}/plan\n  method: patch\n  operationId: update_plan_route_v1_simulations__simulation_id__plan_patch\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/simulations/{simulation_id}/run\n  method: post\n  operationId: run_simulation_route_v1_simulations__simulation_id__run_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/simulations/{simulation_id}/share\n  method: post\n  operationId: share_simulation_route_v1_simulations__simulation_id__share_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects\n  method: get\n  operationId: list_projects_route_v1_projects_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects\n  method: post\n  operationId: create_project_route_v1_projects_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}\n  method: get\n  operationId: get_project_route_v1_projects__project_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{project_id}\n\
  \  method: patch\n  operationId: rename_project_route_v1_projects__project_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/rounds\n  method: post\n  operationId: start_round_route_v1_projects__project_id__rounds_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/rounds/{round_id}\n  method: patch\n  operationId: rename_round_route_v1_projects__project_id__rounds__round_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/rounds/{round_id}/artefact\n  method: post\n  operationId: attach_artefact_route_v1_projects__project_id__rounds__round_id__artefact_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/rounds/{round_id}/artefact/file\n  method: post\n  operationId: upload_artefact_route_v1_projects__project_id__rounds__round_id__artefact_file_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{project_id}/rounds/{round_id}/synthesis\n  method: post\n  operationId: regenerate_synthesis_route_v1_projects__project_id__rounds__round_id__synthesis_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/context\n  method: get\n  operationId: get_context_route_v1_context_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contexts\n  method: get\n  operationId: list_contexts_route_v1_contexts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n  \
  \  audit: none\n- path: /v1/contexts\n  method: post\n  operationId: create_context_route_v1_contexts_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contexts/{context_id}\n  method: get\n  operationId: get_context_by_id_route_v1_contexts__context_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/semilattice-ai/agentic-access/semilattice-ai-agentic-access.yml
summary_line: 26 operations · 16 acting
tags:
- Artificial Intelligence
- Simulation
- Agents
- User Feedback
- Platform
---
