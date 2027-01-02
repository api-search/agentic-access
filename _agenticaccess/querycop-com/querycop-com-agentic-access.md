---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 2
api_specs:
- filename: querycop-com-arena-api-openapi.yml
  format: yaml
  label: Japan Business & Legal Intel MCP Arena API
  slug: querycop-com-arena-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querycop-com/openapi/querycop-com-arena-api-openapi.yml
- filename: querycop-com-health-api-openapi.yml
  format: yaml
  label: Japan Business & Legal Intel MCP Health API
  slug: querycop-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querycop-com/openapi/querycop-com-health-api-openapi.yml
- filename: querycop-com-leaderboard-api-openapi.yml
  format: yaml
  label: Japan Business & Legal Intel MCP Leaderboard API
  slug: querycop-com-leaderboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querycop-com/openapi/querycop-com-leaderboard-api-openapi.yml
- filename: querycop-com-practice-api-openapi.yml
  format: yaml
  label: Japan Business & Legal Intel MCP Practice API
  slug: querycop-com-practice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querycop-com/openapi/querycop-com-practice-api-openapi.yml
- filename: querycop-com-review-api-openapi.yml
  format: yaml
  label: Japan Business & Legal Intel MCP Review API
  slug: querycop-com-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querycop-com/openapi/querycop-com-review-api-openapi.yml
- filename: querycop-com-review-batch-api-openapi.yml
  format: yaml
  label: Japan Business & Legal Intel MCP Review Batch API
  slug: querycop-com-review-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querycop-com/openapi/querycop-com-review-batch-api-openapi.yml
consequence_counts:
  read: 2
  safety-critical: 3
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: Japan Business & Legal Intel MCP Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/arena/free/start
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/arena/start
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/review
operation_count: 9
overview: 'Japan Business & Legal Intel MCP exposes 9 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read, 4 write, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Japan Business & Legal Intel MCP
provider_slug: querycop-com
slug: querycop-com-agentic-access
source_filename: querycop-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: generated\nsource: openapi/querycop-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 2\n    acting: 7\n  by_consequence:\n    read: 2\n    write: 4\n    safety-critical: 3\n  human_in_the_loop_required: 3\noperations:\n- path: /health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/practice\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /api/v1/review\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/review-batch\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/arena/ci\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/v1/arena/start\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/arena/free/start\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/arena/submit\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/leaderboard\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/querycop-com/agentic-access/querycop-com-agentic-access.yml
summary_line: 9 operations · 7 acting · 3 human-in-the-loop
tags:
- Company
---
