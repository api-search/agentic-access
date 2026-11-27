---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 3
api_specs:
- filename: oqda-de-docs-api-openapi.yml
  format: yaml
  label: oqda Docs API
  slug: oqda-de-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oqda-de/openapi/oqda-de-docs-api-openapi.yml
- filename: oqda-de-katalog-api-openapi.yml
  format: yaml
  label: oqda Katalog API
  slug: oqda-de-katalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oqda-de/openapi/oqda-de-katalog-api-openapi.yml
- filename: oqda-de-kontakt-api-openapi.yml
  format: yaml
  label: oqda Kontakt API
  slug: oqda-de-kontakt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oqda-de/openapi/oqda-de-kontakt-api-openapi.yml
- filename: oqda-de-mcp-api-openapi.yml
  format: yaml
  label: oqda MCP API
  slug: oqda-de-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oqda-de/openapi/oqda-de-mcp-api-openapi.yml
- filename: oqda-de-oqda-api-api-openapi.yml
  format: yaml
  label: oqda Oqda API
  slug: oqda-de-oqda-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oqda-de/openapi/oqda-de-oqda-api-api-openapi.yml
- filename: oqda-de-warteliste-api-openapi.yml
  format: yaml
  label: oqda Warteliste API
  slug: oqda-de-warteliste-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oqda-de/openapi/oqda-de-warteliste-api-openapi.yml
consequence_counts:
  physical: 1
  read: 3
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: oqda Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/kontakt
operation_count: 6
overview: 'oqda exposes 6 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read, 2 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: oqda
provider_slug: oqda-de
slug: oqda-de-agentic-access
source_filename: oqda-de-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/oqda-de-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 3\n    acting: 3\n  by_consequence:\n    read: 3\n    write: 2\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1\n  method: get\n  operationId: getApiIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/katalog\n  method: get\n  operationId: getCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/warteliste\n  method:\
  \ post\n  operationId: joinWaitlist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/kontakt\n  method: post\n  operationId: sendMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /llms.txt\n  method: get\n  operationId: getLlmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/oqda-de/agentic-access/oqda-de-agentic-access.yml
summary_line: 6 operations · 3 acting
tags:
- Business-OS
- Scheduling
- AI Assistant
- GDPR
- Germany
---
