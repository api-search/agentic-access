---
acting_count: 7
action_class_counts:
  acting: 7
api_specs:
- filename: 7it-co-il-7maps-api-openapi.yml
  format: yaml
  label: 7IT Solutions 7 Maps API
  slug: 7it-co-il-7maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/7it-co-il/openapi/7it-co-il-7maps-api-openapi.yml
consequence_counts:
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: 7IT Solutions Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: '7IT Solutions exposes 7 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: 7IT Solutions
provider_slug: 7it-co-il
slug: 7it-co-il-agentic-access
source_filename: 7it-co-il-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/7it-co-il-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    acting: 7\n  by_consequence:\n    write: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /7maps/x402/route\n  method: post\n  operationId: route\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /7maps/x402/road_conditions\n  method: post\n  operationId: road_conditions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /7maps/x402/watch\n  method: post\n  operationId: watch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /7maps/x402/tool_card\n  method: post\n  operationId: tool_card\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /7maps/x402/preflight\n  method: post\n  operationId: preflight\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /7maps/x402/verify_lock\n  method: post\n  operationId: verify_lock\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /7maps/x402/changes_since\n  method: post\n  operationId: changes_since\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/7it-co-il/agentic-access/7it-co-il-agentic-access.yml
summary_line: 7 operations · 7 acting
tags:
- Company
- MCP
- AI Agents
- A2A
- x402
- Agentic Payments
- Monitoring
- Security
- Developer Tools
- Israel
---
