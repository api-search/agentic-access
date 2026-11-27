---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 8
api_specs:
- filename: long-events-discovery-api-openapi.yml
  format: yaml
  label: LONG Events Discovery API
  slug: long-events-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/long-events/openapi/long-events-discovery-api-openapi.yml
- filename: long-events-event-weeks-api-openapi.yml
  format: yaml
  label: LONG Events Event weeks API
  slug: long-events-event-weeks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/long-events/openapi/long-events-event-weeks-api-openapi.yml
- filename: long-events-events-and-artists-api-openapi.yml
  format: yaml
  label: LONG Events Events and artists API
  slug: long-events-events-and-artists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/long-events/openapi/long-events-events-and-artists-api-openapi.yml
- filename: long-events-long-5-api-openapi.yml
  format: yaml
  label: LONG Events LONG 5 API
  slug: long-events-long-5-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/long-events/openapi/long-events-long-5-api-openapi.yml
- filename: long-events-mcp-api-openapi.yml
  format: yaml
  label: LONG Events MCP API
  slug: long-events-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/long-events/openapi/long-events-mcp-api-openapi.yml
consequence_counts:
  physical: 1
  read: 8
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: LONG Events Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /mcp-server/mcp
operation_count: 11
overview: 'LONG Events exposes 11 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 2 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: LONG Events
provider_slug: long-events
slug: long-events-agentic-access
source_filename: long-events-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/long-events-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 8\n    acting: 3\n  by_consequence:\n    read: 8\n    write: 2\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api-events\n  method: get\n  operationId: getEventsAction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-events\n  method: post\n  operationId: postEventsAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-events\n  method: options\n  operationId: optionsEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /long-five\n  method: get\n  operationId: getLongFiveEdition\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-event-weeks\n  method: get\n  operationId: getEventWeeksAction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-event-weeks\n  method: post\n  operationId: postEventWeeksAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-event-weeks\n  method: options\n  operationId: optionsEventWeeks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-pricing\n  method: get\n  operationId: getApiPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402-discovery\n  method: get\n  operationId: getX402Discovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp-server\n  method: get\n  operationId: getMcpServerCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp-server/mcp\n\
  \  method: post\n  operationId: callMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/long-events/agentic-access/long-events-agentic-access.yml
summary_line: 11 operations · 3 acting
tags:
- Event
- Artificial Intelligence
- Data
- MCP
- REST
---
