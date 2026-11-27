---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 1
api_specs:
- filename: frayt-match-estimates-api-openapi.yml
  format: yaml
  label: FRAYT match estimates API
  slug: frayt-match-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frayt/openapi/frayt-match-estimates-api-openapi.yml
- filename: frayt-matches-api-openapi.yml
  format: yaml
  label: FRAYT Matches API
  slug: frayt-matches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frayt/openapi/frayt-matches-api-openapi.yml
- filename: frayt-oauth-api-openapi.yml
  format: yaml
  label: FRAYT OAUTH API
  slug: frayt-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frayt/openapi/frayt-oauth-api-openapi.yml
consequence_counts:
  read: 1
  safety-critical: 1
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: FRAYT Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /api/v2.2/matches/{match_id}/stops/{stop_id}
operation_count: 8
overview: 'FRAYT exposes 8 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read, 6 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FRAYT
provider_slug: frayt
slug: frayt-agentic-access
source_filename: frayt-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/frayt-match-estimates-api-openapi.yml, openapi/frayt-matches-api-openapi.yml,\n  openapi/frayt-oauth-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    acting: 7\n    connected: 1\n  by_consequence:\n    write: 6\n    read: 1\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v2.2/matches/estimate\n  method: post\n  operationId: FraytElixirWeb.API.V2x2.MatchEstimateController.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/v2.2/matches/estimate/{id}\n  method: patch\n  operationId: FraytElixirWeb.API.V2x2.MatchEstimateController.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2.2/matches\n  method: post\n  operationId: FraytElixirWeb.API.V2x2.MatchController.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2.2/matches/{id}\n  method: delete\n  operationId: FraytElixirWeb.API.V2x2.MatchController.delete\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2.2/matches/{id}\n  method: get\n  operationId: FraytElixirWeb.API.V2x2.MatchController.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2.2/matches/{id}\n  method: patch\n  operationId: FraytElixirWeb.API.V2x2.MatchController.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2.2/matches/{match_id}/stops/{stop_id}\n  method: patch\n  operationId: FraytElixirWeb.API.V2x2.MatchStopController.update\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v2.2/oauth/token\n  method: post\n  operationId: FraytElixirWeb.API.OauthController.authenticate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/frayt/agentic-access/frayt-agentic-access.yml
summary_line: 8 operations · 7 acting · 1 human-in-the-loop
tags:
- Company
- Last Mile Delivery
- Logistics
- Couriers
- On-Demand Delivery
- Shipping
- Freight
- Supply Chain
- Transportation
- Third Party Logistics
- Delivery Tracking
- Webhook
---
