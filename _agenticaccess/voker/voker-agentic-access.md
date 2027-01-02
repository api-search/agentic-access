---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 3
api_specs:
- filename: voker-agents-api-openapi.yml
  format: yaml
  label: Voker Agents API
  slug: voker-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voker/openapi/voker-agents-api-openapi.yml
- filename: voker-events-api-openapi.yml
  format: yaml
  label: Voker Events API
  slug: voker-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voker/openapi/voker-events-api-openapi.yml
- filename: voker-fingerprints-api-openapi.yml
  format: yaml
  label: Voker Fingerprints API
  slug: voker-fingerprints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voker/openapi/voker-fingerprints-api-openapi.yml
- filename: voker-people-api-openapi.yml
  format: yaml
  label: Voker People API
  slug: voker-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voker/openapi/voker-people-api-openapi.yml
consequence_counts:
  read: 3
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Voker Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Voker exposes 9 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Voker
provider_slug: voker
slug: voker-agentic-access
source_filename: voker-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/voker-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    acting: 6\n    connected: 3\n  by_consequence:\n    write: 6\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/events\n  method: post\n  operationId: create_event_api_v1_events_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/people/{person_id}\n  method: get\n  operationId: get_person_api_v1_people__person_id__get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/people/{person_id}\n  method: put\n  operationId: update_person_api_v1_people__person_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/people\n  method: put\n  operationId: create_person_api_v1_people_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/fingerprints\n  method: put\n  operationId: create_fingerprint_api_v1_fingerprints_put\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agents/{agent_name}\n  method: get\n  operationId: get_agent_api_v1_agents__agent_name__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents\n  method: put\n  operationId: create_agent_api_v1_agents_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/agents/{agent_name}/agent-versions/{agent_version_name}\n  method: get\n  operationId: get_agent_version_api_v1_agents__agent_name__agent_versions__agent_version_name__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents/{agent_name}/agent-versions\n  method: put\n  operationId: create_agent_version_api_v1_agents__agent_name__agent_versions_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/voker/agentic-access/voker-agentic-access.yml
summary_line: 9 operations · 6 acting
tags:
- Company
- AI Agents
- Agent Analytics
- LLM Observability
- Analytics
- Artificial Intelligence
- SDK
---
