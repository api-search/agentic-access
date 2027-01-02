---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 12
api_specs:
- filename: thestochasticparrot-com-archive-api-openapi.yml
  format: yaml
  label: The Stochastic Parrot Archive API
  slug: thestochasticparrot-com-archive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thestochasticparrot-com/openapi/thestochasticparrot-com-archive-api-openapi.yml
- filename: thestochasticparrot-com-epistemics-api-openapi.yml
  format: yaml
  label: The Stochastic Parrot Epistemics API
  slug: thestochasticparrot-com-epistemics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thestochasticparrot-com/openapi/thestochasticparrot-com-epistemics-api-openapi.yml
- filename: thestochasticparrot-com-events-api-openapi.yml
  format: yaml
  label: The Stochastic Parrot Events API
  slug: thestochasticparrot-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thestochasticparrot-com/openapi/thestochasticparrot-com-events-api-openapi.yml
- filename: thestochasticparrot-com-experiments-api-openapi.yml
  format: yaml
  label: The Stochastic Parrot Experiments API
  slug: thestochasticparrot-com-experiments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thestochasticparrot-com/openapi/thestochasticparrot-com-experiments-api-openapi.yml
- filename: thestochasticparrot-com-graph-api-openapi.yml
  format: yaml
  label: The Stochastic Parrot Graph API
  slug: thestochasticparrot-com-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thestochasticparrot-com/openapi/thestochasticparrot-com-graph-api-openapi.yml
- filename: thestochasticparrot-com-healthz-api-openapi.yml
  format: yaml
  label: The Stochastic Parrot Healthz API
  slug: thestochasticparrot-com-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thestochasticparrot-com/openapi/thestochasticparrot-com-healthz-api-openapi.yml
- filename: thestochasticparrot-com-polly-api-openapi.yml
  format: yaml
  label: The Stochastic Parrot Polly API
  slug: thestochasticparrot-com-polly-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thestochasticparrot-com/openapi/thestochasticparrot-com-polly-api-openapi.yml
- filename: thestochasticparrot-com-replay-api-openapi.yml
  format: yaml
  label: The Stochastic Parrot Replay API
  slug: thestochasticparrot-com-replay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thestochasticparrot-com/openapi/thestochasticparrot-com-replay-api-openapi.yml
- filename: thestochasticparrot-com-reset-api-openapi.yml
  format: yaml
  label: The Stochastic Parrot Reset API
  slug: thestochasticparrot-com-reset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thestochasticparrot-com/openapi/thestochasticparrot-com-reset-api-openapi.yml
- filename: thestochasticparrot-com-snapshot-api-openapi.yml
  format: yaml
  label: The Stochastic Parrot Snapshot API
  slug: thestochasticparrot-com-snapshot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thestochasticparrot-com/openapi/thestochasticparrot-com-snapshot-api-openapi.yml
- filename: thestochasticparrot-com-stream-api-openapi.yml
  format: yaml
  label: The Stochastic Parrot Stream API
  slug: thestochasticparrot-com-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thestochasticparrot-com/openapi/thestochasticparrot-com-stream-api-openapi.yml
consequence_counts:
  read: 12
  safety-critical: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: The Stochastic Parrot Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /reset
operation_count: 13
overview: 'The Stochastic Parrot exposes 13 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: The Stochastic Parrot
provider_slug: thestochasticparrot-com
slug: thestochasticparrot-com-agentic-access
source_filename: thestochasticparrot-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/polly-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 12\n    acting: 1\n  by_consequence:\n    read: 12\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /healthz\n  method: get\n  operationId: healthz_healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/snapshot\n  method: get\n  operationId: api_snapshot_api_snapshot_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/graph\n\
  \  method: get\n  operationId: api_graph_api_graph_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/events\n  method: get\n  operationId: api_events_api_events_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stream\n  method: get\n  operationId: api_stream_api_stream_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reset\n  method: post\n  operationId: reset_reset_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n\
  \    audit: required\n- path: /\n  method: get\n  operationId: index__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /experiments\n  method: get\n  operationId: experiments_experiments_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /epistemics\n  method: get\n  operationId: epistemics_page_epistemics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/epistemics\n  method: get\n  operationId: api_epistemics_api_epistemics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/replay\n  method: get\n  operationId: api_replay_api_replay_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /archive/index.json\n  method: get\n  operationId: archive_index_archive_index_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /archive/{exp_id}/{fname}\n  method: get\n  operationId: archive_file_archive__exp_id___fname__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/thestochasticparrot-com/agentic-access/thestochasticparrot-com-agentic-access.yml
summary_line: 13 operations · 1 acting · 1 human-in-the-loop
tags:
- Media Criticism
- Fact Checking
- News Analysis
- Transparency
- Bias
---
