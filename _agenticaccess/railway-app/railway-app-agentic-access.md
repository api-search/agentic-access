---
acting_count: 1
action_class_counts:
  acting: 1
api_specs:
- filename: railway-app-asyncapi.yml
  format: yaml
  label: Railway Logs API
  slug: railway-app-logs-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/railway-app/asyncapi/railway-app-asyncapi.yml
- filename: railway-app-oauth-api-openapi.yml
  format: yaml
  label: Railway OAuth API
  slug: railway-app-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/railway-app/openapi/railway-app-oauth-api-openapi.yml
- filename: railway-app-graph-ql-api-openapi.yml
  format: yaml
  label: Railway Graph QL API
  slug: railway-app-graph-ql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/railway-app/openapi/railway-app-graph-ql-api-openapi.yml
consequence_counts:
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Railway Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 1
overview: 'Railway exposes 1 API operation that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Railway
provider_slug: railway-app
slug: railway-app-agentic-access
source_filename: railway-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: generated\nsource: openapi/railway-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 1\n  by_action_class:\n    acting: 1\n  by_consequence:\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /graphql/v2\n  method: post\n  operationId: executeGraphQL\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/railway-app/agentic-access/railway-app-agentic-access.yml
summary_line: 1 operation · 1 acting
tags:
- Deployment
- Platform-as-a-Service
- Cloud
- Infrastructure
- GraphQL
- DevOps
- Real-Time
---
