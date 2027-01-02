---
acting_count: 0
action_class_counts:
  connected: 7
api_specs:
- filename: kossinlabs-com-auctions-api-openapi.yml
  format: yaml
  label: Kossin Labs Auctions API
  slug: kossinlabs-com-auctions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kossinlabs-com/openapi/kossinlabs-com-auctions-api-openapi.yml
- filename: kossinlabs-com-health-api-openapi.yml
  format: yaml
  label: Kossin Labs Health API
  slug: kossinlabs-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kossinlabs-com/openapi/kossinlabs-com-health-api-openapi.yml
- filename: kossinlabs-com-keys-api-openapi.yml
  format: yaml
  label: Kossin Labs Keys API
  slug: kossinlabs-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kossinlabs-com/openapi/kossinlabs-com-keys-api-openapi.yml
- filename: kossinlabs-com-latest-api-openapi.yml
  format: yaml
  label: Kossin Labs Latest API
  slug: kossinlabs-com-latest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kossinlabs-com/openapi/kossinlabs-com-latest-api-openapi.yml
- filename: kossinlabs-com-prices-api-openapi.yml
  format: yaml
  label: Kossin Labs Prices API
  slug: kossinlabs-com-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kossinlabs-com/openapi/kossinlabs-com-prices-api-openapi.yml
- filename: kossinlabs-com-reports-api-openapi.yml
  format: yaml
  label: Kossin Labs Reports API
  slug: kossinlabs-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kossinlabs-com/openapi/kossinlabs-com-reports-api-openapi.yml
- filename: kossinlabs-com-sample-api-openapi.yml
  format: yaml
  label: Kossin Labs Sample API
  slug: kossinlabs-com-sample-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kossinlabs-com/openapi/kossinlabs-com-sample-api-openapi.yml
consequence_counts:
  read: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Kossin Labs Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Kossin Labs exposes 7 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Kossin Labs
provider_slug: kossinlabs-com
slug: kossinlabs-com-agentic-access
source_filename: kossinlabs-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/kossinlabs-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 7\n  by_consequence:\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auctions\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reports\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/prices\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/latest\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys/free\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sample\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/kossinlabs-com/agentic-access/kossinlabs-com-agentic-access.yml
summary_line: 7 operations
tags:
- Cattle
- Livestock
- Agriculture
- USDA
- auction prices
---
