---
acting_count: 0
action_class_counts:
  connected: 8
api_specs:
- filename: groo-cz-aktuality-api-openapi.yml
  format: yaml
  label: GROO reality Aktuality API
  slug: groo-cz-aktuality-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groo-cz/openapi/groo-cz-aktuality-api-openapi.yml
- filename: groo-cz-ciselniky-api-openapi.yml
  format: yaml
  label: GROO reality Ciselniky API
  slug: groo-cz-ciselniky-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groo-cz/openapi/groo-cz-ciselniky-api-openapi.yml
- filename: groo-cz-kontakt-api-openapi.yml
  format: yaml
  label: GROO reality Kontakt API
  slug: groo-cz-kontakt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groo-cz/openapi/groo-cz-kontakt-api-openapi.yml
- filename: groo-cz-nabidky-api-openapi.yml
  format: yaml
  label: GROO reality Nabidky API
  slug: groo-cz-nabidky-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groo-cz/openapi/groo-cz-nabidky-api-openapi.yml
- filename: groo-cz-poptavky-api-openapi.yml
  format: yaml
  label: GROO reality Poptavky API
  slug: groo-cz-poptavky-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groo-cz/openapi/groo-cz-poptavky-api-openapi.yml
- filename: groo-cz-projekty-api-openapi.yml
  format: yaml
  label: GROO reality Projekty API
  slug: groo-cz-projekty-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groo-cz/openapi/groo-cz-projekty-api-openapi.yml
- filename: groo-cz-reference-api-openapi.yml
  format: yaml
  label: GROO reality Reference API
  slug: groo-cz-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groo-cz/openapi/groo-cz-reference-api-openapi.yml
consequence_counts:
  read: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: GROO reality Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'GROO reality exposes 8 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GROO reality
provider_slug: groo-cz
slug: groo-cz-agentic-access
source_filename: groo-cz-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/groo-cz-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 8\n  by_consequence:\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /nabidky\n  method: get\n  operationId: vypisNabidek\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /nabidky/{id}\n  method: get\n  operationId: detailNabidky\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ciselniky\n  method: get\n  operationId: ciselniky\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /poptavky\n  method: get\n  operationId: poptavky\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projekty\n  method: get\n  operationId: projekty\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /aktuality\n  method: get\n  operationId: aktuality\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reference\n  method: get\n  operationId: reference\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /kontakt\n  method: get\n  operationId: kontakt\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/groo-cz/agentic-access/groo-cz-agentic-access.yml
summary_line: 8 operations
tags:
- Real Estate
- Brokerage
- Prague
- Property Listings
---
