---
acting_count: 0
action_class_counts:
  connected: 12
api_specs:
- filename: gembook-xyz-assets-api-openapi.yml
  format: yaml
  label: Gembook Assets API
  slug: gembook-xyz-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gembook-xyz/openapi/gembook-xyz-assets-api-openapi.yml
- filename: gembook-xyz-market-api-openapi.yml
  format: yaml
  label: Gembook Market API
  slug: gembook-xyz-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gembook-xyz/openapi/gembook-xyz-market-api-openapi.yml
- filename: gembook-xyz-meta-api-openapi.yml
  format: yaml
  label: Gembook Meta API
  slug: gembook-xyz-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gembook-xyz/openapi/gembook-xyz-meta-api-openapi.yml
- filename: gembook-xyz-sets-api-openapi.yml
  format: yaml
  label: Gembook Sets API
  slug: gembook-xyz-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gembook-xyz/openapi/gembook-xyz-sets-api-openapi.yml
- filename: gembook-xyz-webhooks-api-openapi.yml
  format: yaml
  label: Gembook Webhooks API
  slug: gembook-xyz-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gembook-xyz/openapi/gembook-xyz-webhooks-api-openapi.yml
consequence_counts:
  read: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Gembook Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'Gembook exposes 12 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Gembook
provider_slug: gembook-xyz
slug: gembook-xyz-agentic-access
source_filename: gembook-xyz-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-09'\nmethod: generated\nsource: openapi/gembook-xyz-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 12\n  by_consequence:\n    read: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/ping\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/methodology\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/system/health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/assets/{slug}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/assets/{slug}/comps\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/assets/{slug}/listings\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sets/{slug}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/market/snapshot\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/openapi.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/gembook-xyz/agentic-access/gembook-xyz-agentic-access.yml
summary_line: 12 operations
tags:
- Pokemon
- Pricing
- Collectibles
- PSA
---
