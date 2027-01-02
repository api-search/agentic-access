---
acting_count: 0
action_class_counts:
  connected: 13
api_specs:
- filename: frankfurter-currencies-api-openapi.yml
  format: yaml
  label: Frankfurter Currencies API
  slug: frankfurter-currencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frankfurter/openapi/frankfurter-currencies-api-openapi.yml
- filename: frankfurter-providers-api-openapi.yml
  format: yaml
  label: Frankfurter Providers API
  slug: frankfurter-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frankfurter/openapi/frankfurter-providers-api-openapi.yml
- filename: frankfurter-rates-api-openapi.yml
  format: yaml
  label: Frankfurter Rates API
  slug: frankfurter-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frankfurter/openapi/frankfurter-rates-api-openapi.yml
- filename: frankfurter-coverage-api-openapi.yml
  format: yaml
  label: Frankfurter Coverage API
  slug: frankfurter-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frankfurter/openapi/frankfurter-coverage-api-openapi.yml
- filename: frankfurter-currency-api-openapi.yml
  format: yaml
  label: Frankfurter Currency API
  slug: frankfurter-currency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frankfurter/openapi/frankfurter-currency-api-openapi.yml
- filename: frankfurter-rate-api-openapi.yml
  format: yaml
  label: Frankfurter Rate API
  slug: frankfurter-rate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frankfurter/openapi/frankfurter-rate-api-openapi.yml
- filename: frankfurter-current-rates-api-openapi.yml
  format: yaml
  label: Frankfurter Current Rates API
  slug: frankfurter-current-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frankfurter/openapi/frankfurter-current-rates-api-openapi.yml
consequence_counts:
  read: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Frankfurter Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'Frankfurter exposes 13 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Frankfurter
provider_slug: frankfurter
slug: frankfurter-agentic-access
source_filename: frankfurter-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/frankfurter-coverage-api-openapi.yml, openapi/frankfurter-currencies-api-openapi.yml,\n  openapi/frankfurter-currency-api-openapi.yml, openapi/frankfurter-current-rates-api-openapi.yml,\n  openapi/frankfurter-historical-rates-api-openapi.yml, openapi/frankfurter-metadata-api-openapi.yml,\n  openapi/frankfurter-providers-api-openapi.yml, openapi/frankfurter-rate-api-openapi.yml, openapi/frankfurter-rates-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 13\n  by_consequence:\n    read: 13\n  human_in_the_loop_required: 0\noperations:\n- path: /coverage\n  method: get\n  operationId: getCoverage\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /currency/{code}\n  method: get\n  operationId: getCurrency\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /currencies\n  method: get\n  operationId: getCurrencies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /currency/{code}\n  method: get\n  operationId: getCurrency\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /latest\n  method: get\n  operationId: getLatest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{date}\n  method: get\n  operationId:\
  \ getByDate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{start_date}..\n  method: get\n  operationId: get{startDate}\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{start_date}..{end_date}\n  method: get\n  operationId: getByStartDate}{endDate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /currencies\n  method: get\n  operationId: getCurrencies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /providers\n  method: get\n  operationId: getProviders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /rate/{base}/{quote}\n  method: get\n  operationId: getRate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rates\n  method: get\n  operationId: getRates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rate/{base}/{quote}\n  method: get\n  operationId: getRate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/frankfurter/agentic-access/frankfurter-agentic-access.yml
summary_line: 13 operations
tags:
- Foreign Exchange
- Open Source
- MIT
- Self-Hosted
- Public APIs
- Exchange Rates
---
