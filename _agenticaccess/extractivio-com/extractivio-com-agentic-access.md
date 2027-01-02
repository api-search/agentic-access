---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 2
api_specs:
- filename: extractivio-com-conversions-api-openapi.yml
  format: yaml
  label: Extractivio Conversions API
  slug: extractivio-com-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extractivio-com/openapi/extractivio-com-conversions-api-openapi.yml
- filename: extractivio-com-convert-api-openapi.yml
  format: yaml
  label: Extractivio Convert API
  slug: extractivio-com-convert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extractivio-com/openapi/extractivio-com-convert-api-openapi.yml
- filename: extractivio-com-usage-api-openapi.yml
  format: yaml
  label: Extractivio Usage API
  slug: extractivio-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extractivio-com/openapi/extractivio-com-usage-api-openapi.yml
consequence_counts:
  read: 2
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Extractivio Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 3
overview: 'Extractivio exposes 3 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Extractivio
provider_slug: extractivio-com
slug: extractivio-com-agentic-access
source_filename: extractivio-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: generated\nsource: openapi/extractivio-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    acting: 1\n    connected: 2\n  by_consequence:\n    write: 1\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/convert\n  method: post\n  operationId: convertStatement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/conversions\n  method: get\n  operationId: listConversions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/extractivio-com/agentic-access/extractivio-com-agentic-access.yml
summary_line: 3 operations · 1 acting
tags:
- Finance
- Data Extraction
- Automation
- Banking
---
