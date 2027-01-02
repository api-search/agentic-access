---
acting_count: 0
action_class_counts:
  connected: 9
api_specs:
- filename: sentedge-historical-api-openapi.yml
  format: yaml
  label: SentEdge Historical API
  slug: sentedge-historical-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentedge/openapi/sentedge-historical-api-openapi.yml
- filename: sentedge-latest-api-openapi.yml
  format: yaml
  label: SentEdge Latest API
  slug: sentedge-latest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentedge/openapi/sentedge-latest-api-openapi.yml
- filename: sentedge-widget-api-openapi.yml
  format: yaml
  label: SentEdge Widget API
  slug: sentedge-widget-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentedge/openapi/sentedge-widget-api-openapi.yml
consequence_counts:
  read: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SentEdge Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'SentEdge exposes 9 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SentEdge
provider_slug: sentedge
slug: sentedge-agentic-access
source_filename: sentedge-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: generated\nsource: openapi/sentedge-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 9\n  by_consequence:\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /results\n  method: get\n  operationId: getResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /interval-count\n  method: get\n  operationId: getIntervalCount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /score\n  method: get\n  operationId: getScore\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bot-score\n  method: get\n  operationId: getBotScore\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /latest/score\n  method: get\n  operationId: getLatestScore\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /latest/interval-count\n  method: get\n  operationId: getLatestIntervalCount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /latest/results\n  method: get\n  operationId: getLatestResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /latest/bot-score\n  method: get\n  operationId: getLatestBotScore\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /widget-score\n  method: get\n  operationId: getWidgetScore\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/sentedge/agentic-access/sentedge-agentic-access.yml
summary_line: 9 operations
tags:
- Company
- Cryptocurrency
- Sentiment
- Data
---
