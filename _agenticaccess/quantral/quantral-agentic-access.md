---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 2
api_specs:
- filename: quantral-agent-api-openapi.yml
  format: yaml
  label: Quantral Agent API
  slug: quantral-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantral/openapi/quantral-agent-api-openapi.yml
- filename: quantral-authors-api-openapi.yml
  format: yaml
  label: Quantral Authors API
  slug: quantral-authors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantral/openapi/quantral-authors-api-openapi.yml
- filename: quantral-companies-api-openapi.yml
  format: yaml
  label: Quantral Companies API
  slug: quantral-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantral/openapi/quantral-companies-api-openapi.yml
- filename: quantral-events-api-openapi.yml
  format: yaml
  label: Quantral Events API
  slug: quantral-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantral/openapi/quantral-events-api-openapi.yml
- filename: quantral-industries-api-openapi.yml
  format: yaml
  label: Quantral Industries API
  slug: quantral-industries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantral/openapi/quantral-industries-api-openapi.yml
- filename: quantral-me-api-openapi.yml
  format: yaml
  label: Quantral Me API
  slug: quantral-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantral/openapi/quantral-me-api-openapi.yml
- filename: quantral-signals-api-openapi.yml
  format: yaml
  label: Quantral Signals API
  slug: quantral-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantral/openapi/quantral-signals-api-openapi.yml
- filename: quantral-stories-api-openapi.yml
  format: yaml
  label: Quantral Stories API
  slug: quantral-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantral/openapi/quantral-stories-api-openapi.yml
consequence_counts:
  read: 2
  safety-critical: 2
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Quantral Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/agent/key
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/agent/key
operation_count: 5
overview: 'Quantral exposes 5 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read, 1 write, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Quantral
provider_slug: quantral
slug: quantral-agentic-access
source_filename: quantral-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: generated\nsource: openapi/quantral-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 2\n    acting: 3\n  by_consequence:\n    read: 2\n    write: 1\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /api/agent/sample\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/pass\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n \
  \     - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/pass\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/key\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/agent/key\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/quantral/agentic-access/quantral-agentic-access.yml
summary_line: 5 operations · 3 acting · 2 human-in-the-loop
tags:
- Company
- Finance
- Data
- Analytics
- Artificial Intelligence
---
