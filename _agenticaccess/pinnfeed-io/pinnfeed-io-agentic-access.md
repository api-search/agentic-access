---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 12
api_specs:
- filename: pinnfeed-io-account-api-openapi.yml
  format: yaml
  label: PinnFeed Account API
  slug: pinnfeed-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinnfeed-io/openapi/pinnfeed-io-account-api-openapi.yml
- filename: pinnfeed-io-closing-lines-api-openapi.yml
  format: yaml
  label: PinnFeed Closing lines API
  slug: pinnfeed-io-closing-lines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinnfeed-io/openapi/pinnfeed-io-closing-lines-api-openapi.yml
- filename: pinnfeed-io-mcp-api-openapi.yml
  format: yaml
  label: PinnFeed MCP API
  slug: pinnfeed-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinnfeed-io/openapi/pinnfeed-io-mcp-api-openapi.yml
- filename: pinnfeed-io-odds-api-openapi.yml
  format: yaml
  label: PinnFeed Odds API
  slug: pinnfeed-io-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinnfeed-io/openapi/pinnfeed-io-odds-api-openapi.yml
- filename: pinnfeed-io-opening-lines-api-openapi.yml
  format: yaml
  label: PinnFeed Opening lines API
  slug: pinnfeed-io-opening-lines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinnfeed-io/openapi/pinnfeed-io-opening-lines-api-openapi.yml
consequence_counts:
  read: 12
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PinnFeed Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'PinnFeed exposes 13 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PinnFeed
provider_slug: pinnfeed-io
slug: pinnfeed-io-agentic-access
source_filename: pinnfeed-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/pinnfeed-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 12\n    acting: 1\n  by_consequence:\n    read: 12\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sports\n  method: get\n  operationId: listSports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events\n  method: get\n  operationId: listEvents\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/odds\n  method: get\n  operationId: listOdds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/{id}\n  method: get\n  operationId: getEvent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/drops\n  method: get\n  operationId: listDrops\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/drops/stream\n  method: get\n  operationId: streamDrops\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/closing/{eventId}\n\
  \  method: get\n  operationId: getClosingForEvent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/closing\n  method: get\n  operationId: listClosingByDay\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/opening/{eventId}\n  method: get\n  operationId: getOpeningForEvent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/opening\n  method: get\n  operationId: listOpeningByDay\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcpJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/demo/stream\n  method: get\n  operationId: wsDemoStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pinnfeed-io/agentic-access/pinnfeed-io-agentic-access.yml
summary_line: 13 operations · 1 acting
tags:
- Company
- Sports Betting
- Odds
- Sports Data
- Real-Time
- WebSocket
- MCP
---
