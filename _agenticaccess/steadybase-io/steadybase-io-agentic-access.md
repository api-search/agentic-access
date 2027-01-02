---
acting_count: 0
action_class_counts:
  connected: 19
api_specs:
- filename: steadybase-io-accounts-api-openapi.yml
  format: yaml
  label: Steadybase Accounts API
  slug: steadybase-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steadybase-io/openapi/steadybase-io-accounts-api-openapi.yml
- filename: steadybase-io-calendar-api-openapi.yml
  format: yaml
  label: Steadybase Calendar API
  slug: steadybase-io-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steadybase-io/openapi/steadybase-io-calendar-api-openapi.yml
- filename: steadybase-io-changes-api-openapi.yml
  format: yaml
  label: Steadybase Changes API
  slug: steadybase-io-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steadybase-io/openapi/steadybase-io-changes-api-openapi.yml
- filename: steadybase-io-companies-api-openapi.yml
  format: yaml
  label: Steadybase Companies API
  slug: steadybase-io-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steadybase-io/openapi/steadybase-io-companies-api-openapi.yml
- filename: steadybase-io-coverage-api-openapi.yml
  format: yaml
  label: Steadybase Coverage API
  slug: steadybase-io-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steadybase-io/openapi/steadybase-io-coverage-api-openapi.yml
- filename: steadybase-io-events-8k-api-openapi.yml
  format: yaml
  label: Steadybase Events 8k API
  slug: steadybase-io-events-8k-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steadybase-io/openapi/steadybase-io-events-8k-api-openapi.yml
- filename: steadybase-io-rules-api-openapi.yml
  format: yaml
  label: Steadybase Rules API
  slug: steadybase-io-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steadybase-io/openapi/steadybase-io-rules-api-openapi.yml
- filename: steadybase-io-search-api-openapi.yml
  format: yaml
  label: Steadybase Search API
  slug: steadybase-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steadybase-io/openapi/steadybase-io-search-api-openapi.yml
- filename: steadybase-io-signals-api-openapi.yml
  format: yaml
  label: Steadybase Signals API
  slug: steadybase-io-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steadybase-io/openapi/steadybase-io-signals-api-openapi.yml
- filename: steadybase-io-usage-api-openapi.yml
  format: yaml
  label: Steadybase Usage API
  slug: steadybase-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steadybase-io/openapi/steadybase-io-usage-api-openapi.yml
consequence_counts:
  read: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Steadybase Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 19
overview: 'Steadybase exposes 19 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Steadybase
provider_slug: steadybase-io
slug: steadybase-io-agentic-access
source_filename: steadybase-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-31'\nmethod: generated\nsource: openapi/steadybase-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 19\n  by_consequence:\n    read: 19\n  human_in_the_loop_required: 0\noperations:\n- path: /companies\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{id}/page\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{id}/coverage\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{id}/metrics\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{id}/concepts\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{id}/facts\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{id}/people\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /companies/{id}/insider_trades\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{id}/filings\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /signals\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/find\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /changes\n  method: get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rules\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events_8k\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calendar\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /coverage\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n"
source_yaml_url: https://artifacts.apis.io/steadybase-io/agentic-access/steadybase-io-agentic-access.yml
summary_line: 19 operations
tags:
- SEC filings
- Company data
- API
- Public companies
- Financial signals
---
