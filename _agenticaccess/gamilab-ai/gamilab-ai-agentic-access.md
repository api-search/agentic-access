---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 4
api_specs:
- filename: gamilab-ai-health-api-openapi.yml
  format: yaml
  label: Gami Lab Health API
  slug: gamilab-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gamilab-ai/openapi/gamilab-ai-health-api-openapi.yml
- filename: gamilab-ai-industries-api-openapi.yml
  format: yaml
  label: Gami Lab Industries API
  slug: gamilab-ai-industries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gamilab-ai/openapi/gamilab-ai-industries-api-openapi.yml
- filename: gamilab-ai-match-api-openapi.yml
  format: yaml
  label: Gami Lab Match API
  slug: gamilab-ai-match-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gamilab-ai/openapi/gamilab-ai-match-api-openapi.yml
- filename: gamilab-ai-search-api-openapi.yml
  format: yaml
  label: Gami Lab Search API
  slug: gamilab-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gamilab-ai/openapi/gamilab-ai-search-api-openapi.yml
consequence_counts:
  read: 4
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Gami Lab Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'Gami Lab exposes 5 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Gami Lab
provider_slug: gamilab-ai
slug: gamilab-ai-agentic-access
source_filename: gamilab-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/gamilab-ai-tenders-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    acting: 1\n    connected: 4\n  by_consequence:\n    write: 1\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /match\n  method: post\n  operationId: matchMyCompanyPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /match\n  method: get\n  operationId: matchMyCompanyGet\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  operationId: searchEuropeanTenders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /industries\n  method: get\n  operationId: listEuropeanIndustries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getTendersHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/gamilab-ai/agentic-access/gamilab-ai-agentic-access.yml
summary_line: 5 operations · 1 acting
tags:
- Company
- Public Procurement
- Tenders
- Government
- European Union
- Open Data
- MCP
- Business Processes
- AI Agents
---
