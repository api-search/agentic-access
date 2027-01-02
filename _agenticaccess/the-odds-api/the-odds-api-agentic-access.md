---
acting_count: 0
action_class_counts:
  connected: 10
api_specs:
- filename: the-odds-api-events-api-openapi.yml
  format: yaml
  label: The Odds API Events API
  slug: the-odds-api-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-odds-api/openapi/the-odds-api-events-api-openapi.yml
- filename: the-odds-api-historical-api-openapi.yml
  format: yaml
  label: The Odds API Historical API
  slug: the-odds-api-historical-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-odds-api/openapi/the-odds-api-historical-api-openapi.yml
- filename: the-odds-api-odds-api-openapi.yml
  format: yaml
  label: The Odds API Odds API
  slug: the-odds-api-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-odds-api/openapi/the-odds-api-odds-api-openapi.yml
- filename: the-odds-api-participants-api-openapi.yml
  format: yaml
  label: The Odds API Participants API
  slug: the-odds-api-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-odds-api/openapi/the-odds-api-participants-api-openapi.yml
- filename: the-odds-api-scores-api-openapi.yml
  format: yaml
  label: The Odds API Scores API
  slug: the-odds-api-scores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-odds-api/openapi/the-odds-api-scores-api-openapi.yml
- filename: the-odds-api-sports-api-openapi.yml
  format: yaml
  label: The Odds API Sports API
  slug: the-odds-api-sports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-odds-api/openapi/the-odds-api-sports-api-openapi.yml
- filename: the-odds-api-historical-events-api-openapi.yml
  format: yaml
  label: The Odds API historical events API
  slug: the-odds-api-historical-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-odds-api/openapi/the-odds-api-historical-events-api-openapi.yml
consequence_counts:
  read: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: The Odds API Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'The Odds API exposes 10 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: The Odds API
provider_slug: the-odds-api
slug: the-odds-api-agentic-access
source_filename: the-odds-api-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/the-odds-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 10\n  by_consequence:\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /v4/sports\n  method: get\n  operationId: getSports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/sports/{sport}/odds\n  method: get\n  operationId: getSportOdds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/sports/{sport}/scores\n  method: get\n  operationId: getSportScores\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/sports/{sport}/events\n  method: get\n  operationId: getSportEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/sports/{sport}/events/{eventId}/odds\n  method: get\n  operationId: getEventOdds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/sports/{sport}/events/{eventId}/markets\n  method: get\n  operationId: getEventMarkets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/sports/{sport}/participants\n  method: get\n  operationId: getSportParticipants\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/historical/sports/{sport}/odds\n  method: get\n  operationId: getHistoricalOdds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/historical/sports/{sport}/events\n  method: get\n  operationId: getHistoricalEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/historical/sports/{sport}/events/{eventId}/odds\n  method: get\n  operationId: getHistoricalEventOdds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/the-odds-api/agentic-access/the-odds-api-agentic-access.yml
summary_line: 10 operations
tags:
- Betting
- Odds
- Sports
- Scores
- Historical Data
---
