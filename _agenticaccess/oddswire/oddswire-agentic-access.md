---
acting_count: 0
action_class_counts:
  connected: 13
api_specs:
- filename: oddswire-account-api-openapi.yml
  format: yaml
  label: Oddswire Account API
  slug: oddswire-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddswire/openapi/oddswire-account-api-openapi.yml
- filename: oddswire-bookmakers-api-openapi.yml
  format: yaml
  label: Oddswire Bookmakers API
  slug: oddswire-bookmakers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddswire/openapi/oddswire-bookmakers-api-openapi.yml
- filename: oddswire-competitions-api-openapi.yml
  format: yaml
  label: Oddswire Competitions API
  slug: oddswire-competitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddswire/openapi/oddswire-competitions-api-openapi.yml
- filename: oddswire-fair-api-openapi.yml
  format: yaml
  label: Oddswire Fair API
  slug: oddswire-fair-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddswire/openapi/oddswire-fair-api-openapi.yml
- filename: oddswire-fixtures-api-openapi.yml
  format: yaml
  label: Oddswire Fixtures API
  slug: oddswire-fixtures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddswire/openapi/oddswire-fixtures-api-openapi.yml
- filename: oddswire-mappings-api-openapi.yml
  format: yaml
  label: Oddswire Mappings API
  slug: oddswire-mappings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddswire/openapi/oddswire-mappings-api-openapi.yml
- filename: oddswire-markets-api-openapi.yml
  format: yaml
  label: Oddswire Markets API
  slug: oddswire-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddswire/openapi/oddswire-markets-api-openapi.yml
- filename: oddswire-odds-api-openapi.yml
  format: yaml
  label: Oddswire Odds API
  slug: oddswire-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddswire/openapi/oddswire-odds-api-openapi.yml
- filename: oddswire-participants-api-openapi.yml
  format: yaml
  label: Oddswire Participants API
  slug: oddswire-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddswire/openapi/oddswire-participants-api-openapi.yml
- filename: oddswire-sports-api-openapi.yml
  format: yaml
  label: Oddswire Sports API
  slug: oddswire-sports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddswire/openapi/oddswire-sports-api-openapi.yml
consequence_counts:
  read: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Oddswire Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'Oddswire exposes 13 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Oddswire
provider_slug: oddswire
slug: oddswire-agentic-access
source_filename: oddswire-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: generated\nsource: openapi/oddswire-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 13\n  by_consequence:\n    read: 13\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/account/coverage\n  method: get\n  operationId: getAccountCoverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/entitlements\n  method: get\n  operationId: getEntitlements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/usage\n  method: get\n  operationId:\
  \ getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bookmakers\n  method: get\n  operationId: listSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/competitions\n  method: get\n  operationId: listCompetitions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fair\n  method: get\n  operationId: getFair\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fixtures\n  method: get\n  operationId: listFixtures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/fixtures/{fixture_id}\n  method: get\n  operationId: getFixture\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mappings\n  method: get\n  operationId: listMappings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/markets\n  method: get\n  operationId: listMarkets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/odds\n  method: get\n  operationId: listOdds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/participants\n  method: get\n  operationId: listParticipants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sports\n  method: get\n  operationId: listSports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/oddswire/agentic-access/oddswire-agentic-access.yml
summary_line: 13 operations
tags:
- Company
- Sports
- Odds
- Data
- Analytics
---
