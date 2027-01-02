---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 2
api_specs:
- filename: namingsignal-com-account-api-openapi.yml
  format: yaml
  label: NamingSignal Account API
  slug: namingsignal-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namingsignal-com/openapi/namingsignal-com-account-api-openapi.yml
- filename: namingsignal-com-brief-api-openapi.yml
  format: yaml
  label: NamingSignal Brief API
  slug: namingsignal-com-brief-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namingsignal-com/openapi/namingsignal-com-brief-api-openapi.yml
- filename: namingsignal-com-check-api-openapi.yml
  format: yaml
  label: NamingSignal Check API
  slug: namingsignal-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namingsignal-com/openapi/namingsignal-com-check-api-openapi.yml
- filename: namingsignal-com-generate-api-openapi.yml
  format: yaml
  label: NamingSignal Generate API
  slug: namingsignal-com-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namingsignal-com/openapi/namingsignal-com-generate-api-openapi.yml
- filename: namingsignal-com-health-api-openapi.yml
  format: yaml
  label: NamingSignal Health API
  slug: namingsignal-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namingsignal-com/openapi/namingsignal-com-health-api-openapi.yml
- filename: namingsignal-com-mcp-api-openapi.yml
  format: yaml
  label: NamingSignal MCP API
  slug: namingsignal-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namingsignal-com/openapi/namingsignal-com-mcp-api-openapi.yml
- filename: namingsignal-com-rank-api-openapi.yml
  format: yaml
  label: NamingSignal Rank API
  slug: namingsignal-com-rank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namingsignal-com/openapi/namingsignal-com-rank-api-openapi.yml
- filename: namingsignal-com-research-api-openapi.yml
  format: yaml
  label: NamingSignal Research API
  slug: namingsignal-com-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/namingsignal-com/openapi/namingsignal-com-research-api-openapi.yml
consequence_counts:
  read: 2
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: NamingSignal Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'NamingSignal exposes 8 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: NamingSignal
provider_slug: namingsignal-com
slug: namingsignal-com-agentic-access
source_filename: namingsignal-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/namingsignal-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 2\n    acting: 6\n  by_consequence:\n    read: 2\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/brief\n  method: post\n  operationId: compileBrief\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/generate\n  method: post\n  operationId: generateCandidates\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/check\n  method: post\n  operationId: checkNames\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/rank\n  method: post\n  operationId: rankDomainSurvivors\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/research\n  method: post\n  operationId: researchFinalists\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/account/usage\n  method: get\n  operationId: getAccountUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcpStreamableHttp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n  \
  \    - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/namingsignal-com/agentic-access/namingsignal-com-agentic-access.yml
summary_line: 8 operations · 6 acting
tags:
- Naming
- Artificial Intelligence
- Naming Tools
- Domain Check
- Software-as-a-Service
---
