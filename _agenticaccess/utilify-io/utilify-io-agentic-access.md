---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 5
api_specs:
- filename: utilify-io-checklist-api-openapi.yml
  format: yaml
  label: Utilify Checklist API
  slug: utilify-io-checklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utilify-io/openapi/utilify-io-checklist-api-openapi.yml
- filename: utilify-io-health-api-openapi.yml
  format: yaml
  label: Utilify Health API
  slug: utilify-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utilify-io/openapi/utilify-io-health-api-openapi.yml
- filename: utilify-io-promotions-api-openapi.yml
  format: yaml
  label: Utilify Promotions API
  slug: utilify-io-promotions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utilify-io/openapi/utilify-io-promotions-api-openapi.yml
- filename: utilify-io-providers-api-openapi.yml
  format: yaml
  label: Utilify Providers API
  slug: utilify-io-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utilify-io/openapi/utilify-io-providers-api-openapi.yml
consequence_counts:
  read: 5
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Utilify Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Utilify exposes 6 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Utilify
provider_slug: utilify-io
slug: utilify-io-agentic-access
source_filename: utilify-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/utilify-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 5\n    acting: 1\n  by_consequence:\n    read: 5\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/providers/search\n  method: get\n  operationId: searchProviders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/providers/{slug}\n  method:\
  \ get\n  operationId: getProviderDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/providers/compare\n  method: post\n  operationId: compareProviders\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/checklist\n  method: get\n  operationId: getMoveChecklist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/promotions\n  method: get\n  operationId: getPromotions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/utilify-io/agentic-access/utilify-io-agentic-access.yml
summary_line: 6 operations · 1 acting
tags:
- Company
- Utilities
- Comparison
- Texas
---
