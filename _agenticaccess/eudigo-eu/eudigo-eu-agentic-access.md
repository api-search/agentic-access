---
acting_count: 0
action_class_counts:
  connected: 13
api_specs:
- filename: eudigo-eu-deadlines-api-openapi.yml
  format: yaml
  label: Eudigo Deadlines API
  slug: eudigo-eu-deadlines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eudigo-eu/openapi/eudigo-eu-deadlines-api-openapi.yml
- filename: eudigo-eu-developers-api-openapi.yml
  format: yaml
  label: Eudigo Developers API
  slug: eudigo-eu-developers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eudigo-eu/openapi/eudigo-eu-developers-api-openapi.yml
- filename: eudigo-eu-index-api-openapi.yml
  format: yaml
  label: Eudigo Index API
  slug: eudigo-eu-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eudigo-eu/openapi/eudigo-eu-index-api-openapi.yml
- filename: eudigo-eu-knowledge-api-openapi.yml
  format: yaml
  label: Eudigo Knowledge API
  slug: eudigo-eu-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eudigo-eu/openapi/eudigo-eu-knowledge-api-openapi.yml
- filename: eudigo-eu-registers-api-openapi.yml
  format: yaml
  label: Eudigo Registers API
  slug: eudigo-eu-registers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eudigo-eu/openapi/eudigo-eu-registers-api-openapi.yml
consequence_counts:
  read: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Eudigo Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'Eudigo exposes 13 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Eudigo
provider_slug: eudigo-eu
slug: eudigo-eu-agentic-access
source_filename: eudigo-eu-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-15'\nmethod: generated\nsource: openapi/eudigo-eu-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 13\n  by_consequence:\n    read: 13\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/countries\n  method: get\n  operationId: countries_v1_countries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/countries/{code}\n  method: get\n  operationId: country_v1_countries__code__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/registers\n  method:\
  \ get\n  operationId: registers_v1_registers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/registers/stats\n  method: get\n  operationId: register_stats_v1_registers_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/deadlines\n  method: get\n  operationId: deadlines_v1_deadlines_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/standards\n  method: get\n  operationId: standards_v1_standards_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/standards/{key}\n  method: get\n  operationId: standard_v1_standards__key__get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/spec-versions\n  method: get\n  operationId: spec_versions_v1_spec_versions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reference-implementation\n  method: get\n  operationId: reference_v1_reference_implementation_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/glossary\n  method: get\n  operationId: glossary_v1_glossary_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/glossary/{term_id}\n  method: get\n  operationId: glossary_term_v1_glossary__term_id__get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/articles\n  method: get\n  operationId: articles_v1_articles_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/news\n  method: get\n  operationId: news_v1_news_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/eudigo-eu/agentic-access/eudigo-eu-agentic-access.yml
summary_line: 13 operations
tags:
- Digital Identity
- EUDI Wallet
- EU
- Open Data
- Guides
---
