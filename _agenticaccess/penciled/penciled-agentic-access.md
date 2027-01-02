---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 8
api_specs:
- filename: penciled-agents-api-openapi.yml
  format: yaml
  label: Penciled Agents API
  slug: penciled-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penciled/openapi/penciled-agents-api-openapi.yml
- filename: penciled-call-api-openapi.yml
  format: yaml
  label: Penciled Call API
  slug: penciled-call-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penciled/openapi/penciled-call-api-openapi.yml
- filename: penciled-calls-api-openapi.yml
  format: yaml
  label: Penciled Calls API
  slug: penciled-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penciled/openapi/penciled-calls-api-openapi.yml
- filename: penciled-outcomes-api-openapi.yml
  format: yaml
  label: Penciled Outcomes API
  slug: penciled-outcomes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penciled/openapi/penciled-outcomes-api-openapi.yml
- filename: penciled-patients-api-openapi.yml
  format: yaml
  label: Penciled Patients API
  slug: penciled-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penciled/openapi/penciled-patients-api-openapi.yml
- filename: penciled-variables-api-openapi.yml
  format: yaml
  label: Penciled Variables API
  slug: penciled-variables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penciled/openapi/penciled-variables-api-openapi.yml
- filename: penciled-waitlist-api-openapi.yml
  format: yaml
  label: Penciled Waitlist API
  slug: penciled-waitlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penciled/openapi/penciled-waitlist-api-openapi.yml
- filename: penciled-waitlist-runs-api-openapi.yml
  format: yaml
  label: Penciled Waitlist Runs API
  slug: penciled-waitlist-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penciled/openapi/penciled-waitlist-runs-api-openapi.yml
- filename: penciled-waitlistruns-api-openapi.yml
  format: yaml
  label: Penciled Waitlistruns API
  slug: penciled-waitlistruns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penciled/openapi/penciled-waitlistruns-api-openapi.yml
consequence_counts:
  read: 8
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Penciled Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Penciled exposes 10 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Penciled
provider_slug: penciled
slug: penciled-agentic-access
source_filename: penciled-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/penciled-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 8\n    acting: 2\n  by_consequence:\n    read: 8\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/call\n  method: get\n  operationId: getCall\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/call\n  method: post\n  operationId: createCall\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/call\n  method: delete\n  operationId: deleteCall\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/call/list\n  method: get\n  operationId: listCalls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/variables\n  method: get\n  operationId: getVariables\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/outcomes\n  method: get\n  operationId: getOutcomes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /v1/agents\n  method: get\n  operationId: getAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/patients\n  method: get\n  operationId: getPatients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/waitlist\n  method: get\n  operationId: getWaitlist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/waitlistruns\n  method: get\n  operationId: getWaitlistRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/penciled/agentic-access/penciled-agentic-access.yml
summary_line: 10 operations · 2 acting
tags:
- Healthcare
- Physical Therapy
- AI Scheduling
- Voice AI
- Patient Communication
- WebPT Integration
- Webhook
---
