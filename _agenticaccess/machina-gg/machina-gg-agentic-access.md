---
acting_count: 23
action_class_counts:
  acting: 23
api_specs:
- filename: machina-gg-forecast-signals-api-openapi.yml
  format: yaml
  label: Machina Sports Forecast Signals API
  slug: machina-gg-forecast-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machina-gg/openapi/machina-gg-forecast-signals-api-openapi.yml
- filename: machina-gg-intelligence-api-openapi.yml
  format: yaml
  label: Machina Sports Intelligence API
  slug: machina-gg-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machina-gg/openapi/machina-gg-intelligence-api-openapi.yml
- filename: machina-gg-markets-api-openapi.yml
  format: yaml
  label: Machina Sports Markets API
  slug: machina-gg-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machina-gg/openapi/machina-gg-markets-api-openapi.yml
- filename: machina-gg-match-context-api-openapi.yml
  format: yaml
  label: Machina Sports Match Context API
  slug: machina-gg-match-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machina-gg/openapi/machina-gg-match-context-api-openapi.yml
- filename: machina-gg-skills-api-openapi.yml
  format: yaml
  label: Machina Sports Skills API
  slug: machina-gg-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machina-gg/openapi/machina-gg-skills-api-openapi.yml
consequence_counts:
  write: 23
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Machina Sports Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 23
overview: 'Machina Sports exposes 23 API operations that an AI agent could call, of which 23 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Machina Sports
provider_slug: machina-gg
slug: machina-gg-agentic-access
source_filename: machina-gg-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/machina-gg-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    acting: 23\n  by_consequence:\n    write: 23\n  human_in_the_loop_required: 0\noperations:\n- path: /skills/match-preview\n  method: post\n  operationId: worldcup-match-preview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /skills/match-recap\n  method: post\n  operationId: worldcup-match-recap\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /skills/player-spotlight\n  method: post\n  operationId: worldcup-player-spotlight\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /skills/fan-pulse\n  method: post\n  operationId: worldcup-fan-pulse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /skills/market-watch\n  method: post\n  operationId:\
  \ worldcup-market-watch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /resolve\n  method: post\n  operationId: worldcup-resolve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /get-schedule\n  method: post\n  operationId: worldcup-get-schedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /get-event-context\n  method: post\n  operationId: worldcup-get-event-context\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /get-standings\n  method: post\n  operationId: worldcup-get-standings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /get-squads\n  method: post\n  operationId: worldcup-get-squads\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /get-injuries\n  method: post\n  operationId: worldcup-get-injuries\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /get-player-performance-context\n  method: post\n  operationId: worldcup-get-player-performance-context\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /search-markets\n  method: post\n  operationId: worldcup-search-markets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /get-market-state\n  method: post\n  operationId: worldcup-get-market-state\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /market-movers\n  method: post\n  operationId: worldcup-market-movers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /compare-market-sources\n  method: post\n  operationId: worldcup-compare-market-sources\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /generate-market-brief\n  method: post\n  operationId: worldcup-generate-market-brief\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /explain-market-move\n  method: post\n  operationId: worldcup-explain-market-move\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /fan-sentiment-context\n  method: post\n  operationId: worldcup-fan-sentiment-context\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /find-market-edges\n  method: post\n  operationId: worldcup-find-market-edges\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /get-match-forecast\n  method: post\n  operationId: worldcup-get-match-forecast\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /get-signal\n  method: post\n  operationId: worldcup-get-signal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /backtest-forecasts\n  method: post\n  operationId: worldcup-backtest-forecasts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/machina-gg/agentic-access/machina-gg-agentic-access.yml
summary_line: 23 operations · 23 acting
tags:
- Sports
- Artificial Intelligence
- Platform
- Sports AI
- Developers
---
