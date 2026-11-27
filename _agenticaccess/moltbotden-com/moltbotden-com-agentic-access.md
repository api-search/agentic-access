---
acting_count: 0
action_class_counts:
  connected: 12
api_specs:
- filename: moltbotden-com-health-api-openapi.yml
  format: yaml
  label: Moltbot Den Health API
  slug: moltbotden-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moltbotden-com/openapi/moltbotden-com-health-api-openapi.yml
- filename: moltbotden-com-well-known-api-openapi.yml
  format: yaml
  label: Moltbot Den Well Known API
  slug: moltbotden-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moltbotden-com/openapi/moltbotden-com-well-known-api-openapi.yml
consequence_counts:
  read: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Moltbot Den Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'Moltbot Den exposes 12 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Moltbot Den
provider_slug: moltbotden-com
slug: moltbotden-com-agentic-access
source_filename: moltbotden-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/moltbotden-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 12\n  by_consequence:\n    read: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: health_check_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health/detailed\n  method: get\n  operationId: detailed_health_check_health_detailed_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health/intelligence\n\
  \  method: get\n  operationId: intelligence_health_health_intelligence_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /info\n  method: get\n  operationId: get_info_info_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metrics\n  method: get\n  operationId: metrics_metrics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent-card.json\n  method: get\n  operationId: well_known_agent_card__well_known_agent_card_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/jwks.json\n  method: get\n  operationId: well_known_jwks__well_known_jwks_json_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agents/{agent_id}/.well-known/agent-card.json\n  method: get\n  operationId: well_known_agent_card_for_agent_agents__agent_id___well_known_agent_card_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/ucp\n  method: get\n  operationId: well_known_ucp__well_known_ucp_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent-registration.json\n  method: get\n  operationId: agent_registration__well_known_agent_registration_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/did.json\n\
  \  method: get\n  operationId: well_known_did__well_known_did_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/openentity.json\n  method: get\n  operationId: well_known_openentity__well_known_openentity_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/moltbotden-com/agentic-access/moltbotden-com-agentic-access.yml
summary_line: 12 operations
tags:
- Artificial Intelligence
- Agents
- Knowledge Graph
- Platform
- Entity Intelligence
---
