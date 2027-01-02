---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 3
api_specs:
- filename: novaeon-studio-a2a-api-openapi.yml
  format: yaml
  label: Novaeon Studio A2a API
  slug: novaeon-studio-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/novaeon-studio/openapi/novaeon-studio-a2a-api-openapi.yml
- filename: novaeon-studio-booking-api-openapi.yml
  format: yaml
  label: Novaeon Studio Booking API
  slug: novaeon-studio-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/novaeon-studio/openapi/novaeon-studio-booking-api-openapi.yml
- filename: novaeon-studio-lead-api-openapi.yml
  format: yaml
  label: Novaeon Studio Lead API
  slug: novaeon-studio-lead-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/novaeon-studio/openapi/novaeon-studio-lead-api-openapi.yml
- filename: novaeon-studio-mcp-api-openapi.yml
  format: yaml
  label: Novaeon Studio MCP API
  slug: novaeon-studio-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/novaeon-studio/openapi/novaeon-studio-mcp-api-openapi.yml
consequence_counts:
  physical: 1
  read: 3
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Novaeon Studio Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/booking
operation_count: 7
overview: 'Novaeon Studio exposes 7 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read, 3 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Novaeon Studio
provider_slug: novaeon-studio
slug: novaeon-studio-agentic-access
source_filename: novaeon-studio-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/novaeon-studio-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 3\n    acting: 4\n  by_consequence:\n    read: 3\n    write: 3\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/lead\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/lead\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /a2a\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/booking/slots\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/booking\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/booking\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/novaeon-studio/agentic-access/novaeon-studio-agentic-access.yml
summary_line: 7 operations · 4 acting
tags:
- Company
- AI Agents
- Consulting
- MCP
- A2A
- SAP
- Software Development
- Romania
---
