---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 4
api_specs:
- filename: nycu-profile-api-openapi.yml
  format: yaml
  label: National Yang Ming Chiao Tung University Profile API
  slug: nycu-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nycu/openapi/nycu-profile-api-openapi.yml
- filename: nycu-oauth-api-openapi.yml
  format: yaml
  label: National Yang Ming Chiao Tung University O Auth API
  slug: nycu-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nycu/openapi/nycu-oauth-api-openapi.yml
consequence_counts:
  read: 4
  safety-critical: 1
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: National Yang Ming Chiao Tung University Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /o/revoke_token/
operation_count: 6
overview: 'National Yang Ming Chiao Tung University exposes 6 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read, 1 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: National Yang Ming Chiao Tung University
provider_slug: nycu
slug: nycu-agentic-access
source_filename: nycu-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: generated\nsource: openapi/nycu-oauth-api-openapi.yml, openapi/nycu-profile-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 4\n    acting: 2\n  by_consequence:\n    read: 4\n    write: 1\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /o/authorize/\n  method: get\n  operationId: authorize\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /o/token/\n  method: post\n  operationId: token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /o/revoke_token/\n  method: post\n  operationId: revokeToken\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/profile/\n  method: get\n  operationId: getProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - profile\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/name/\n  method: get\n  operationId: getName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - name\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/status/\n\
  \  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - status\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/nycu/agentic-access/nycu-agentic-access.yml
summary_line: 6 operations · 2 acting · 1 human-in-the-loop
tags:
- Education
- Higher Education
- University
- Taiwan
- Identity
- OAuth
- Authentication
- SSO
- Research Data
- Institutional Repository
- Library
- Metadata
- OAI-PMH
- Identity Federation
---
