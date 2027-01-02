---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 6
api_specs:
- filename: angelwood-io-clients-api-openapi.yml
  format: yaml
  label: Angelwood Clients API
  slug: angelwood-io-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelwood-io/openapi/angelwood-io-clients-api-openapi.yml
- filename: angelwood-io-invoices-api-openapi.yml
  format: yaml
  label: Angelwood Invoices API
  slug: angelwood-io-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelwood-io/openapi/angelwood-io-invoices-api-openapi.yml
- filename: angelwood-io-me-api-openapi.yml
  format: yaml
  label: Angelwood Me API
  slug: angelwood-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelwood-io/openapi/angelwood-io-me-api-openapi.yml
- filename: angelwood-io-projects-api-openapi.yml
  format: yaml
  label: Angelwood Projects API
  slug: angelwood-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelwood-io/openapi/angelwood-io-projects-api-openapi.yml
- filename: angelwood-io-tasks-api-openapi.yml
  format: yaml
  label: Angelwood Tasks API
  slug: angelwood-io-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelwood-io/openapi/angelwood-io-tasks-api-openapi.yml
consequence_counts:
  read: 6
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Angelwood Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Angelwood exposes 8 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Angelwood
provider_slug: angelwood-io
slug: angelwood-io-agentic-access
source_filename: angelwood-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/angelwood-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 6\n    acting: 2\n  by_consequence:\n    read: 6\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients\n  method: get\n  operationId: listClients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clients\n  method: post\n  operationId: createClient\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clients/{client_id}\n  method: get\n  operationId: getClient\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks\n  method: get\n  operationId: listTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks\n  method: post\n  operationId: createTask\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /invoices\n  method: get\n  operationId: listInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/angelwood-io/agentic-access/angelwood-io-agentic-access.yml
summary_line: 8 operations · 2 acting
tags:
- Company
- Client Portals
- Professional Services
- Project Management
- Invoicing
- Time Tracking
- MCP
- Agencies
---
