---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 4
api_specs:
- filename: topheads-ai-candidates-api-openapi.yml
  format: yaml
  label: TOPHEADS Candidates API
  slug: topheads-ai-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topheads-ai/openapi/topheads-ai-candidates-api-openapi.yml
- filename: topheads-ai-health-api-openapi.yml
  format: yaml
  label: TOPHEADS Health API
  slug: topheads-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topheads-ai/openapi/topheads-ai-health-api-openapi.yml
- filename: topheads-ai-intro-requests-api-openapi.yml
  format: yaml
  label: TOPHEADS Intro Requests API
  slug: topheads-ai-intro-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topheads-ai/openapi/topheads-ai-intro-requests-api-openapi.yml
consequence_counts:
  read: 4
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TOPHEADS Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'TOPHEADS exposes 5 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TOPHEADS
provider_slug: topheads-ai
slug: topheads-ai-agentic-access
source_filename: topheads-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/topheads-ai-agent-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 4\n    acting: 1\n  by_consequence:\n    read: 4\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/candidates\n  method: get\n  operationId: searchCandidates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/candidates/{candidate_id}\n\
  \  method: get\n  operationId: getCandidate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/candidates/{candidate_id}/intro-requests\n  method: post\n  operationId: createIntroRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/intro-requests\n  method: get\n  operationId: listIntroRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/topheads-ai/agentic-access/topheads-ai-agentic-access.yml
summary_line: 5 operations · 1 acting
tags:
- Company
- Executive Search
- Recruiting
- Talent Marketplace
- Careers
- Human Resources
- MCP
- AI Agents
---
