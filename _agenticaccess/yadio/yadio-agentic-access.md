---
acting_count: 0
action_class_counts:
  connected: 12
api_specs:
- filename: yadio-conversion-api-openapi.yml
  format: yaml
  label: Yadio Conversion API
  slug: yadio-conversion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yadio/openapi/yadio-conversion-api-openapi.yml
- filename: yadio-historical-api-openapi.yml
  format: yaml
  label: Yadio Historical API
  slug: yadio-historical-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yadio/openapi/yadio-historical-api-openapi.yml
- filename: yadio-market-api-openapi.yml
  format: yaml
  label: Yadio Market API
  slug: yadio-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yadio/openapi/yadio-market-api-openapi.yml
- filename: yadio-metadata-api-openapi.yml
  format: yaml
  label: Yadio Metadata API
  slug: yadio-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yadio/openapi/yadio-metadata-api-openapi.yml
- filename: yadio-rates-api-openapi.yml
  format: yaml
  label: Yadio Rates API
  slug: yadio-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yadio/openapi/yadio-rates-api-openapi.yml
- filename: yadio-utilities-api-openapi.yml
  format: yaml
  label: Yadio Utilities API
  slug: yadio-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yadio/openapi/yadio-utilities-api-openapi.yml
consequence_counts:
  read: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Yadio Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'Yadio exposes 12 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Yadio
provider_slug: yadio
slug: yadio-agentic-access
source_filename: yadio-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-16'\nmethod: generated\nsource: openapi/yadio-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 12\n  by_consequence:\n    read: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /exrates\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exrates/{currency}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /convert/{amount}/{from}/{to}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rate/{quote}/{base}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /currencies\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchanges\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /today/{range}/{currency}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hist/{range}/{currency}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /compare/{range}/{currency}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market/ads\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market/stats\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ping\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/yadio/agentic-access/yadio-agentic-access.yml
summary_line: 12 operations
tags:
- Company
---
