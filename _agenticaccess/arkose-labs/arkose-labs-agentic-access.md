---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 2
api_specs:
- filename: arkose-labs-edge-api-openapi.yml
  format: yaml
  label: Arkose Labs Edge API
  slug: arkose-labs-edge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arkose-labs/openapi/arkose-labs-edge-api-openapi.yml
- filename: arkose-labs-schema-api-openapi.yml
  format: yaml
  label: Arkose Labs Schema API
  slug: arkose-labs-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arkose-labs/openapi/arkose-labs-schema-api-openapi.yml
- filename: arkose-labs-verify-api-openapi.yml
  format: yaml
  label: Arkose Labs Verify API
  slug: arkose-labs-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arkose-labs/openapi/arkose-labs-verify-api-openapi.yml
consequence_counts:
  read: 2
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Arkose Labs Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'Arkose Labs exposes 4 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Arkose Labs
provider_slug: arkose-labs
slug: arkose-labs-agentic-access
source_filename: arkose-labs-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: generated\nsource: openapi/arkose-labs-edge-api-openapi.yml, openapi/arkose-labs-schema-api-openapi.yml,\n  openapi/arkose-labs-verify-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    acting: 2\n    connected: 2\n  by_consequence:\n    write: 2\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/edge/v1/{public_key}\n  method: post\n  operationId: edgeAssess\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v4/verify/schema/request\n\
  \  method: get\n  operationId: getVerifyRequestSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v4/verify/schema/response\n  method: get\n  operationId: getVerifyResponseSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v4/verify/\n  method: post\n  operationId: verifySession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/arkose-labs/agentic-access/arkose-labs-agentic-access.yml
summary_line: 4 operations · 2 acting
tags:
- Company
- Enterprise
- Security
- Bot Management
- Fraud Prevention
- Authentication
- Account Security
- Bot Detection
- Risk Scoring
- CAPTCHA
---
