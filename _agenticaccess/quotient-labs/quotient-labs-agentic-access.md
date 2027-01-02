---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 2
api_specs:
- filename: quotient-labs-health-api-openapi.yml
  format: yaml
  label: Quotient Labs Health API
  slug: quotient-labs-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotient-labs/openapi/quotient-labs-health-api-openapi.yml
- filename: quotient-labs-me-api-openapi.yml
  format: yaml
  label: Quotient Labs Me API
  slug: quotient-labs-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotient-labs/openapi/quotient-labs-me-api-openapi.yml
- filename: quotient-labs-stage2-api-openapi.yml
  format: yaml
  label: Quotient Labs Stage2 API
  slug: quotient-labs-stage2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotient-labs/openapi/quotient-labs-stage2-api-openapi.yml
consequence_counts:
  read: 2
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Quotient Labs Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 3
overview: 'Quotient Labs exposes 3 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Quotient Labs
provider_slug: quotient-labs
slug: quotient-labs-agentic-access
source_filename: quotient-labs-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/quotient-labs-fermat-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    connected: 2\n    acting: 1\n  by_consequence:\n    read: 2\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method: get\n  operationId: me_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stage2/compress\n  method: post\n  operationId:\
  \ stage2_compress_stage2_compress_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/quotient-labs/agentic-access/quotient-labs-agentic-access.yml
summary_line: 3 operations · 1 acting
tags:
- Company
- Artificial Intelligence
- Developer Tools
- Claude Code
- Token Optimization
- Context Compression
- LLM Cost Optimization
---
