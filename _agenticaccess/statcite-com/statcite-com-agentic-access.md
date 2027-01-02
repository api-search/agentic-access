---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 13
api_specs:
- filename: statcite-com-compare-api-openapi.yml
  format: yaml
  label: StatCite Compare API
  slug: statcite-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statcite-com/openapi/statcite-com-compare-api-openapi.yml
- filename: statcite-com-fx-api-openapi.yml
  format: yaml
  label: StatCite Fx API
  slug: statcite-com-fx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statcite-com/openapi/statcite-com-fx-api-openapi.yml
- filename: statcite-com-health-api-openapi.yml
  format: yaml
  label: StatCite Health API
  slug: statcite-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statcite-com/openapi/statcite-com-health-api-openapi.yml
- filename: statcite-com-indicator-api-openapi.yml
  format: yaml
  label: StatCite Indicator API
  slug: statcite-com-indicator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statcite-com/openapi/statcite-com-indicator-api-openapi.yml
- filename: statcite-com-indicators-api-openapi.yml
  format: yaml
  label: StatCite Indicators API
  slug: statcite-com-indicators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statcite-com/openapi/statcite-com-indicators-api-openapi.yml
- filename: statcite-com-inflation-api-openapi.yml
  format: yaml
  label: StatCite Inflation API
  slug: statcite-com-inflation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statcite-com/openapi/statcite-com-inflation-api-openapi.yml
- filename: statcite-com-search-api-openapi.yml
  format: yaml
  label: StatCite Search API
  slug: statcite-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statcite-com/openapi/statcite-com-search-api-openapi.yml
- filename: statcite-com-series-api-openapi.yml
  format: yaml
  label: StatCite Series API
  slug: statcite-com-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statcite-com/openapi/statcite-com-series-api-openapi.yml
- filename: statcite-com-snapshot-api-openapi.yml
  format: yaml
  label: StatCite Snapshot API
  slug: statcite-com-snapshot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statcite-com/openapi/statcite-com-snapshot-api-openapi.yml
- filename: statcite-com-sources-api-openapi.yml
  format: yaml
  label: StatCite Sources API
  slug: statcite-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statcite-com/openapi/statcite-com-sources-api-openapi.yml
- filename: statcite-com-statcite-api-api-openapi.yml
  format: yaml
  label: StatCite StatCite API
  slug: statcite-com-statcite-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statcite-com/openapi/statcite-com-statcite-api-api-openapi.yml
- filename: statcite-com-status-api-openapi.yml
  format: yaml
  label: StatCite Status API
  slug: statcite-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statcite-com/openapi/statcite-com-status-api-openapi.yml
- filename: statcite-com-verify-api-openapi.yml
  format: yaml
  label: StatCite Verify API
  slug: statcite-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statcite-com/openapi/statcite-com-verify-api-openapi.yml
- filename: statcite-com-verify-claims-api-openapi.yml
  format: yaml
  label: StatCite Verify Claims API
  slug: statcite-com-verify-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statcite-com/openapi/statcite-com-verify-claims-api-openapi.yml
consequence_counts:
  read: 13
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: StatCite Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'StatCite exposes 14 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: StatCite
provider_slug: statcite-com
slug: statcite-com-agentic-access
source_filename: statcite-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/statcite-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 13\n    acting: 1\n  by_consequence:\n    read: 13\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1\n  method: get\n  operationId: apiIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/indicators\n  method: get\n  operationId: listIndicators\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/indicator/{key}\n  method: get\n  operationId:\
  \ getIndicator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/series\n  method: get\n  operationId: getSeries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search\n  method: get\n  operationId: searchIndicators\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/snapshot/{country}\n  method: get\n  operationId: countrySnapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verify\n  method: get\n  operationId: verifyStat\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/verify_claims\n  method: post\n  operationId: verifyClaims\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/inflation\n  method: get\n  operationId: inflationAdjust\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fx\n  method: get\n  operationId: fxConvert\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources\n  method: get\n  operationId: listSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/compare\n  method: get\n  operationId: compareSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/status\n  method: get\n  operationId: status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/statcite-com/agentic-access/statcite-com-agentic-access.yml
summary_line: 14 operations · 1 acting
tags:
- Statistics
- Economics
- Free
- Open Data
---
