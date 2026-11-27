---
acting_count: 0
action_class_counts:
  connected: 5
api_specs:
- filename: tickets-dev-capture-api-openapi.yml
  format: yaml
  label: Tickets.dev Capture API
  slug: tickets-dev-capture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickets-dev/openapi/tickets-dev-capture-api-openapi.yml
- filename: tickets-dev-events-api-openapi.yml
  format: yaml
  label: Tickets.dev Events API
  slug: tickets-dev-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickets-dev/openapi/tickets-dev-events-api-openapi.yml
- filename: tickets-dev-health-api-openapi.yml
  format: yaml
  label: Tickets.dev Health API
  slug: tickets-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickets-dev/openapi/tickets-dev-health-api-openapi.yml
consequence_counts:
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Tickets.dev Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'Tickets.dev exposes 5 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tickets.dev
provider_slug: tickets-dev
slug: tickets-dev-agentic-access
source_filename: tickets-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/tickets-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 5\n  by_consequence:\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/capture\n  method: get\n  operationId: capture\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/capture/{source}\n  method: get\n  operationId: captureFromSource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/capture/sources\n  method: get\n  operationId: listSources\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events\n  method: get\n  operationId: searchEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tickets-dev/agentic-access/tickets-dev-agentic-access.yml
summary_line: 5 operations
tags:
- Ticketing
- Market Data
- Pricing
- Inventory
- Seat Maps
- Resale
- Event
---
