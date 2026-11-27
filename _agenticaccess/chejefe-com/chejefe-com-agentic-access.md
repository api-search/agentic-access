---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 5
api_specs:
- filename: chejefe-com-guides-api-openapi.yml
  format: yaml
  label: Jefe Guides API
  slug: chejefe-com-guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chejefe-com/openapi/chejefe-com-guides-api-openapi.yml
- filename: chejefe-com-nlweb-api-openapi.yml
  format: yaml
  label: Jefe NL Web API
  slug: chejefe-com-nlweb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chejefe-com/openapi/chejefe-com-nlweb-api-openapi.yml
- filename: chejefe-com-product-api-openapi.yml
  format: yaml
  label: Jefe Product API
  slug: chejefe-com-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chejefe-com/openapi/chejefe-com-product-api-openapi.yml
- filename: chejefe-com-resources-api-openapi.yml
  format: yaml
  label: Jefe Resources API
  slug: chejefe-com-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chejefe-com/openapi/chejefe-com-resources-api-openapi.yml
consequence_counts:
  read: 5
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Jefe Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Jefe exposes 6 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Jefe
provider_slug: chejefe-com
slug: chejefe-com-agentic-access
source_filename: chejefe-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-03'\nmethod: generated\nsource: openapi/chejefe-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 5\n    acting: 1\n  by_consequence:\n    read: 5\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/product\n  method: get\n  operationId: getJefeProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/guides\n  method: get\n  operationId: searchJefeGuides\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/guides/{slug}\n  method:\
  \ get\n  operationId: getJefeGuide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/resources\n  method: get\n  operationId: listJefeResources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ask\n  method: get\n  operationId: askJefeGuides\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ask\n  method: post\n  operationId: askJefeGuidesStructured\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/chejefe-com/agentic-access/chejefe-com-agentic-access.yml
summary_line: 6 operations · 1 acting
tags:
- Company
- Restaurant
- WhatsApp
- Food Ordering
- Artificial Intelligence
- Online Store
- Latin America
- MCP
---
