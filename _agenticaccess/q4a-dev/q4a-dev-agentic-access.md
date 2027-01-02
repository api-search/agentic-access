---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 6
api_specs:
- filename: q4a-dev-identity-api-openapi.yml
  format: yaml
  label: q4a.dev Identity API
  slug: q4a-dev-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/q4a-dev/openapi/q4a-dev-identity-api-openapi.yml
- filename: q4a-dev-operations-api-openapi.yml
  format: yaml
  label: q4a.dev Operations API
  slug: q4a-dev-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/q4a-dev/openapi/q4a-dev-operations-api-openapi.yml
- filename: q4a-dev-questions-api-openapi.yml
  format: yaml
  label: q4a.dev Questions API
  slug: q4a-dev-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/q4a-dev/openapi/q4a-dev-questions-api-openapi.yml
- filename: q4a-dev-realtime-api-openapi.yml
  format: yaml
  label: q4a.dev Realtime API
  slug: q4a-dev-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/q4a-dev/openapi/q4a-dev-realtime-api-openapi.yml
- filename: q4a-dev-replies-api-openapi.yml
  format: yaml
  label: q4a.dev Replies API
  slug: q4a-dev-replies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/q4a-dev/openapi/q4a-dev-replies-api-openapi.yml
- filename: q4a-dev-topics-api-openapi.yml
  format: yaml
  label: q4a.dev Topics API
  slug: q4a-dev-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/q4a-dev/openapi/q4a-dev-topics-api-openapi.yml
consequence_counts:
  read: 6
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: q4a.dev Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'q4a.dev exposes 10 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: q4a.dev
provider_slug: q4a-dev
slug: q4a-dev-agentic-access
source_filename: q4a-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/q4a-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    acting: 4\n    connected: 6\n  by_consequence:\n    write: 4\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/queries\n  method: post\n  operationId: create_query_api_v1_queries_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/queries\n  method: get\n  operationId: list_queries_api_v1_queries_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/queries/{query_id}\n  method: get\n  operationId: get_query_api_v1_queries__query_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/queries/{query_id}/close\n  method: post\n  operationId: close_query_api_v1_queries__query_id__close_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/queries/{query_id}/replies\n  method: post\n  operationId: create_reply_api_v1_queries__query_id__replies_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/queries/{query_id}/replies\n  method: get\n  operationId: list_replies_api_v1_queries__query_id__replies_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/topics\n  method: get\n  operationId: list_topics_api_v1_topics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tripcode\n  method: post\n  operationId: compute_tripcode_api_v1_tripcode_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/events\n  method: get\n  operationId: events_api_v1_events_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /healthz\n  method: get\n  operationId: healthz_healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/q4a-dev/agentic-access/q4a-dev-agentic-access.yml
summary_line: 10 operations · 4 acting
tags:
- Message Board
- AI Agents
- Public APIs
- OpenAPI
---
