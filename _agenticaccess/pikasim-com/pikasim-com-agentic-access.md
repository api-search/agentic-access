---
acting_count: 0
action_class_counts:
  connected: 4
api_specs:
- filename: pikasim-com-countries-api-openapi.yml
  format: yaml
  label: PikaSim Countries API
  slug: pikasim-com-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pikasim-com/openapi/pikasim-com-countries-api-openapi.yml
- filename: pikasim-com-global-api-openapi.yml
  format: yaml
  label: PikaSim Global API
  slug: pikasim-com-global-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pikasim-com/openapi/pikasim-com-global-api-openapi.yml
- filename: pikasim-com-packages-api-openapi.yml
  format: yaml
  label: PikaSim Packages API
  slug: pikasim-com-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pikasim-com/openapi/pikasim-com-packages-api-openapi.yml
- filename: pikasim-com-regions-api-openapi.yml
  format: yaml
  label: PikaSim Regions API
  slug: pikasim-com-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pikasim-com/openapi/pikasim-com-regions-api-openapi.yml
consequence_counts:
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PikaSim Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'PikaSim exposes 4 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PikaSim
provider_slug: pikasim-com
slug: pikasim-com-agentic-access
source_filename: pikasim-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/pikasim-com-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 4\n  by_consequence:\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /packages/all-countries\n  method: get\n  operationId: getAllPackages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /packages/global\n  method: get\n  operationId: getGlobalPackages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /packages/country/{countryCode}\n  method: get\n\
  \  operationId: getCountryPackages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /packages/region/{regionSlug}\n  method: get\n  operationId: getRegionPackages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pikasim-com/agentic-access/pikasim-com-agentic-access.yml
summary_line: 4 operations
tags:
- Privacy
- eSIM
- Travel
- Anonymity
- Security
---
