---
acting_count: 3
action_class_counts:
  acting: 3
api_specs:
- filename: reguscilabs-com-agent-tools-api-openapi.yml
  format: yaml
  label: reguscilabs-com Agent tools API
  slug: reguscilabs-com-agent-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reguscilabs-com/openapi/reguscilabs-com-agent-tools-api-openapi.yml
- filename: reguscilabs-com-sandbox-api-openapi.yml
  format: yaml
  label: reguscilabs-com Sandbox API
  slug: reguscilabs-com-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reguscilabs-com/openapi/reguscilabs-com-sandbox-api-openapi.yml
consequence_counts:
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: reguscilabs-com Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 3
overview: 'reguscilabs-com exposes 3 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: reguscilabs-com
provider_slug: reguscilabs-com
slug: reguscilabs-com-agentic-access
source_filename: reguscilabs-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/reguscilabs-com-agent-tools-api-openapi.yml, openapi/reguscilabs-com-sandbox-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    acting: 3\n  by_consequence:\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/agent/read_information\n  method: post\n  operationId: read_information\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/sandbox/submit_inquiry\n  method: post\n  operationId:\
  \ sandbox_submit_inquiry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/sandbox/subscribe_pulse\n  method: post\n  operationId: sandbox_subscribe_pulse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/reguscilabs-com/agentic-access/reguscilabs-com-agentic-access.yml
summary_line: 3 operations · 3 acting
tags:
- Innovation
- Artificial Intelligence
- Software
- Hardware
- Uruguay
- Company
---
