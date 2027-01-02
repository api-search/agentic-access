---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 3
api_specs:
- filename: shapesoda-com-account-api-openapi.yml
  format: yaml
  label: Shapesoda Account API
  slug: shapesoda-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shapesoda-com/openapi/shapesoda-com-account-api-openapi.yml
- filename: shapesoda-com-mcp-api-openapi.yml
  format: yaml
  label: Shapesoda MCP API
  slug: shapesoda-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shapesoda-com/openapi/shapesoda-com-mcp-api-openapi.yml
- filename: shapesoda-com-plans-api-openapi.yml
  format: yaml
  label: Shapesoda Plans API
  slug: shapesoda-com-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shapesoda-com/openapi/shapesoda-com-plans-api-openapi.yml
- filename: shapesoda-com-results-api-openapi.yml
  format: yaml
  label: Shapesoda Results API
  slug: shapesoda-com-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shapesoda-com/openapi/shapesoda-com-results-api-openapi.yml
- filename: shapesoda-com-vectorize-api-openapi.yml
  format: yaml
  label: Shapesoda Vectorize API
  slug: shapesoda-com-vectorize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shapesoda-com/openapi/shapesoda-com-vectorize-api-openapi.yml
consequence_counts:
  read: 3
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Shapesoda Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Shapesoda exposes 7 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Shapesoda
provider_slug: shapesoda-com
slug: shapesoda-com-agentic-access
source_filename: shapesoda-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/shapesoda-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    acting: 4\n    connected: 3\n  by_consequence:\n    write: 4\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/vectorize\n  method: post\n  operationId: vectorize\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/results/{id}\n  method: get\n  operationId: getResult\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/results/{id}\n  method: delete\n  operationId: deleteResult\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/plans\n  method: get\n  operationId: getPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/uploads/{upload_id}\n  method: put\n  operationId: putUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/shapesoda-com/agentic-access/shapesoda-com-agentic-access.yml
summary_line: 7 operations · 4 acting
tags:
- Company
- Image Conversion
- Vector Graphics
- Software-as-a-Service
---
