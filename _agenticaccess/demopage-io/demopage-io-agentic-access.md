---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 7
api_specs:
- filename: demopage-io-account-api-openapi.yml
  format: yaml
  label: DemoPage Account API
  slug: demopage-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demopage-io/openapi/demopage-io-account-api-openapi.yml
- filename: demopage-io-connections-api-openapi.yml
  format: yaml
  label: DemoPage Connections API
  slug: demopage-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demopage-io/openapi/demopage-io-connections-api-openapi.yml
- filename: demopage-io-d-api-openapi.yml
  format: yaml
  label: DemoPage D API
  slug: demopage-io-d-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demopage-io/openapi/demopage-io-d-api-openapi.yml
- filename: demopage-io-demos-api-openapi.yml
  format: yaml
  label: DemoPage Demos API
  slug: demopage-io-demos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demopage-io/openapi/demopage-io-demos-api-openapi.yml
- filename: demopage-io-events-api-openapi.yml
  format: yaml
  label: DemoPage Events API
  slug: demopage-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demopage-io/openapi/demopage-io-events-api-openapi.yml
- filename: demopage-io-leads-api-openapi.yml
  format: yaml
  label: DemoPage Leads API
  slug: demopage-io-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demopage-io/openapi/demopage-io-leads-api-openapi.yml
- filename: demopage-io-mcp-api-openapi.yml
  format: yaml
  label: DemoPage MCP API
  slug: demopage-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demopage-io/openapi/demopage-io-mcp-api-openapi.yml
- filename: demopage-io-members-api-openapi.yml
  format: yaml
  label: DemoPage Members API
  slug: demopage-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demopage-io/openapi/demopage-io-members-api-openapi.yml
consequence_counts:
  read: 7
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: DemoPage Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'DemoPage exposes 14 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: DemoPage
provider_slug: demopage-io
slug: demopage-io-agentic-access
source_filename: demopage-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/demopage-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 7\n    acting: 7\n  by_consequence:\n    read: 7\n    write: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/leads\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/leads/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/account\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/members\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/members\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/members/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/connections\n  method: get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/connections/{provider}\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/connections/{provider}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/events\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/events\n  method: post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/demos\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/d/{slug}/prepare\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/demopage-io/agentic-access/demopage-io-agentic-access.yml
summary_line: 14 operations · 7 acting
tags:
- Company
- AI Agents
- Product Demos
- Sales
- Lead Generation
- Software-as-a-Service
- MCP
---
