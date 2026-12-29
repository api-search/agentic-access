---
acting_count: 0
action_class_counts:
  connected: 12
api_specs:
- filename: quantumdev-io-events-api-openapi.yml
  format: yaml
  label: QDEV Events API
  slug: quantumdev-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumdev-io/openapi/quantumdev-io-events-api-openapi.yml
- filename: quantumdev-io-members-api-openapi.yml
  format: yaml
  label: QDEV Members API
  slug: quantumdev-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumdev-io/openapi/quantumdev-io-members-api-openapi.yml
- filename: quantumdev-io-quantum-computers-api-openapi.yml
  format: yaml
  label: QDEV Quantum computers API
  slug: quantumdev-io-quantum-computers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumdev-io/openapi/quantumdev-io-quantum-computers-api-openapi.yml
consequence_counts:
  read: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: QDEV Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'QDEV exposes 12 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: QDEV
provider_slug: quantumdev-io
slug: quantumdev-io-agentic-access
source_filename: quantumdev-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/quantumdev-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 12\n  by_consequence:\n    read: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /events/events.json\n  method: get\n  operationId: getEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events/events.ics\n  method: get\n  operationId: getEventsCalendar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /e/index.json\n  method: get\n  operationId: getEventIndex\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /e/{id}.json\n  method: get\n  operationId: getEventPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /e/{id}.ics\n  method: get\n  operationId: getEventCalendar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /e/sitemap.xml\n  method: get\n  operationId: getEventSitemap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events/talks/index.json\n  method: get\n  operationId: getTalksIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /qpus/qpus.json\n  method: get\n  operationId: getQpus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /qpus/notes.json\n  method: get\n  operationId: getQpuNotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /u/{handle}.json\n  method: get\n  operationId: getProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /u/index.json\n  method: get\n  operationId: getDirectory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /u/sitemap.xml\n  method: get\n  operationId: getDirectorySitemap\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/quantumdev-io/agentic-access/quantumdev-io-agentic-access.yml
summary_line: 12 operations
tags:
- Company
- Quantum Computing
- Developer Education
- Events
- MCP
- Model Context Protocol
- QPU Directory
---
