---
acting_count: 0
action_class_counts:
  connected: 7
api_specs:
- filename: surgeflows-capital-companies-api-openapi.yml
  format: yaml
  label: SurgeFlow Public Data API Companies API
  slug: surgeflows-capital-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surgeflows-capital/openapi/surgeflows-capital-companies-api-openapi.yml
- filename: surgeflows-capital-meta-api-openapi.yml
  format: yaml
  label: SurgeFlow Public Data API Meta API
  slug: surgeflows-capital-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surgeflows-capital/openapi/surgeflows-capital-meta-api-openapi.yml
- filename: surgeflows-capital-signature-api-openapi.yml
  format: yaml
  label: SurgeFlow Public Data API Signature API
  slug: surgeflows-capital-signature-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surgeflows-capital/openapi/surgeflows-capital-signature-api-openapi.yml
- filename: surgeflows-capital-snapshots-api-openapi.yml
  format: yaml
  label: SurgeFlow Public Data API Snapshots API
  slug: surgeflows-capital-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surgeflows-capital/openapi/surgeflows-capital-snapshots-api-openapi.yml
consequence_counts:
  read: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SurgeFlow Public Data API Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'SurgeFlow Public Data API exposes 7 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SurgeFlow Public Data API
provider_slug: surgeflows-capital
slug: surgeflows-capital-agentic-access
source_filename: surgeflows-capital-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/surgeflows-capital-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 7\n  by_consequence:\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /api/public/manifest.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/openapi.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/snapshots/{snapshot}.json\n  method: get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/snapshots/{snapshot}.csv\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/signature/{source}.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/companies/{market}.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/company-preview\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/surgeflows-capital/agentic-access/surgeflows-capital-agentic-access.yml
summary_line: 7 operations
tags:
- Stock Research
- Market Data
- Institutional Ownership
- Macro Indicators
- Factor Models
---
