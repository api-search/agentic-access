---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 6
api_specs:
- filename: transit-mcp-com-feedback-api-openapi.yml
  format: yaml
  label: Transit MCP Feedback API
  slug: transit-mcp-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transit-mcp-com/openapi/transit-mcp-com-feedback-api-openapi.yml
- filename: transit-mcp-com-maps-api-openapi.yml
  format: yaml
  label: Transit MCP Maps API
  slug: transit-mcp-com-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transit-mcp-com/openapi/transit-mcp-com-maps-api-openapi.yml
- filename: transit-mcp-com-transit-api-openapi.yml
  format: yaml
  label: Transit MCP Transit API
  slug: transit-mcp-com-transit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transit-mcp-com/openapi/transit-mcp-com-transit-api-openapi.yml
consequence_counts:
  physical: 1
  read: 6
  safety-critical: 1
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Transit MCP Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/transit_stops
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/feedback_send
operation_count: 12
overview: 'Transit MCP exposes 12 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read, 4 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Transit MCP
provider_slug: transit-mcp-com
slug: transit-mcp-com-agentic-access
source_filename: transit-mcp-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/transit-mcp-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 6\n    acting: 6\n  by_consequence:\n    read: 6\n    write: 4\n    safety-critical: 1\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/transit_alerts\n  method: get\n  operationId: transit_alerts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/transit_alerts\n  method: post\n  operationId: transit_alerts_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/transit_departures\n  method: get\n  operationId: transit_departures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/transit_departures\n  method: post\n  operationId: transit_departures_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/transit_stops\n  method: get\n  operationId: transit_stops\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/transit_stops\n  method:\
  \ post\n  operationId: transit_stops_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/maps_geocode\n  method: get\n  operationId: maps_geocode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/maps_geocode\n  method: post\n  operationId: maps_geocode_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/maps_reverse\n  method: get\n  operationId: maps_reverse\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/maps_reverse\n  method: post\n  operationId: maps_reverse_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/feedback_send\n  method: get\n  operationId: feedback_send\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/feedback_send\n  method: post\n  operationId: feedback_send_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/transit-mcp-com/agentic-access/transit-mcp-com-agentic-access.yml
summary_line: 12 operations · 6 acting · 1 human-in-the-loop
tags:
- Company
- Public Transport
- AI Integration
- Real-Time Data
---
