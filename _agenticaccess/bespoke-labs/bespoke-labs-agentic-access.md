---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 1
api_specs:
- filename: bespoke-labs-nimble-api-openapi.yml
  format: yaml
  label: Bespoke Labs Nimble API
  slug: bespoke-labs-nimble-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bespoke-labs/openapi/bespoke-labs-nimble-api-openapi.yml
- filename: bespoke-labs-viewer-api-openapi.yml
  format: yaml
  label: Bespoke Labs Viewer API
  slug: bespoke-labs-viewer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bespoke-labs/openapi/bespoke-labs-viewer-api-openapi.yml
consequence_counts:
  read: 1
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Bespoke Labs Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'Bespoke Labs exposes 5 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Bespoke Labs
provider_slug: bespoke-labs
slug: bespoke-labs-agentic-access
source_filename: bespoke-labs-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/bespoke-labs-nimble-api-openapi.yml, openapi/bespoke-labs-viewer-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    acting: 4\n    connected: 1\n  by_consequence:\n    write: 4\n    read: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/nimble/systemone\n  method: post\n  operationId: nimble_system_one\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/viewer/sessions\n  method: post\n  operationId:\
  \ create_session_v0_viewer_sessions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/viewer/sessions/{session_id}\n  method: put\n  operationId: update_session_v0_viewer_sessions__session_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/viewer/sessions/{session_id}/responses/{idx}\n  method: post\n  operationId: stream_response_v0_viewer_sessions__session_id__responses__idx__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/viewer/sessions/{session_id}/fetch_data\n  method: get\n  operationId: fetch_dataset_v0_viewer_sessions__session_id__fetch_data_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/bespoke-labs/agentic-access/bespoke-labs-agentic-access.yml
summary_line: 5 operations · 4 acting
tags:
- Company
- Artificial Intelligence
- Machine Learning
- LLM
- Synthetic Data
- Data Curation
- Fact Checking
- Hallucination Detection
- AI Agents
- Evaluation
---
