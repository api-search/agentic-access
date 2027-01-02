---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 4
api_specs:
- filename: decagon-agent-versioning-api-openapi.yml
  format: yaml
  label: Decagon Agent Versioning API
  slug: decagon-agent-versioning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decagon/openapi/decagon-agent-versioning-api-openapi.yml
- filename: decagon-simulation-api-openapi.yml
  format: yaml
  label: Decagon Simulation API
  slug: decagon-simulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decagon/openapi/decagon-simulation-api-openapi.yml
- filename: decagon-simulations-api-openapi.yml
  format: yaml
  label: Decagon Simulations API
  slug: decagon-simulations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decagon/openapi/decagon-simulations-api-openapi.yml
consequence_counts:
  read: 4
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Decagon Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Decagon exposes 9 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Decagon
provider_slug: decagon
slug: decagon-agentic-access
source_filename: decagon-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: generated\nsource: openapi/decagon-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 4\n    acting: 5\n  by_consequence:\n    read: 4\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/agent-versioning/versions\n  method: get\n  operationId: list_agent_versions_v1_agent_versioning_versions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent-versioning/versions\n  method: post\n  operationId: publish_agent_version_v1_agent_versioning_versions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent-versioning/versions/traffic\n  method: post\n  operationId: set_agent_version_traffic_v1_agent_versioning_versions_traffic_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent-versioning/environments/{environment_id}/versions\n  method: get\n  operationId: list_environment_agent_versions_v1_agent_versioning_environments__environment_id__versions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent-versioning/environments/{environment_id}/versions\n\
  \  method: post\n  operationId: promote_agent_version_to_environment_v1_agent_versioning_environments__environment_id__versions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent-versioning/environments/{environment_id}/versions/traffic\n  method: post\n  operationId: set_environment_agent_version_traffic_v1_agent_versioning_environments__environment_id__versions_traffic_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/simulations\n  method: get\n  operationId: list_simulations_v1_simulations_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/simulation/runs\n  method: post\n  operationId: create_simulation_runs_v1_simulation_runs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/simulation/runs/{id}\n  method: get\n  operationId: get_simulation_run_batch_v1_simulation_runs__id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/decagon/agentic-access/decagon-agentic-access.yml
summary_line: 9 operations · 5 acting
tags:
- Agents
- Artificial Intelligence
- Chat
- Conversational AI
- Customer Experience
- Customer Service
- Enterprise
- Voice
---
