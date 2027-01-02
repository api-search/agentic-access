---
acting_count: 5
action_class_counts:
  acting: 5
api_specs:
- filename: thx93-dev-evidence-api-openapi.yml
  format: yaml
  label: THX93 Evidence API
  slug: thx93-dev-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thx93-dev/openapi/thx93-dev-evidence-api-openapi.yml
- filename: thx93-dev-mcp-api-openapi.yml
  format: yaml
  label: THX93 MCP API
  slug: thx93-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thx93-dev/openapi/thx93-dev-mcp-api-openapi.yml
- filename: thx93-dev-weather-api-openapi.yml
  format: yaml
  label: THX93 Weather API
  slug: thx93-dev-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thx93-dev/openapi/thx93-dev-weather-api-openapi.yml
consequence_counts:
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: THX93 Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'THX93 exposes 5 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: THX93
provider_slug: thx93-dev
slug: thx93-dev-agentic-access
source_filename: thx93-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/thx93-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    acting: 5\n  by_consequence:\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/evidence\n  method: post\n  operationId: postEvidence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  operationId: postEvidenceMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n   \
  \ audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/weather/alerts\n  method: post\n  operationId: postWeatherAlerts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/weather/forecast\n  method: post\n  operationId: postWeatherForecast\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /weather/mcp\n  method: post\n  operationId: postWeatherMcp\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/thx93-dev/agentic-access/thx93-dev-agentic-access.yml
summary_line: 5 operations · 5 acting
tags:
- Company
- AI Agents
- Claim Verification
- Fact Checking
- MCP
- x402
- Micropayments
- Weather
- Web Evidence
---
