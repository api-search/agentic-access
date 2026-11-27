---
acting_count: 0
action_class_counts:
  connected: 13
api_specs:
- filename: gammaflip-io-data-api-openapi.yml
  format: yaml
  label: GammaFlip.io Data API
  slug: gammaflip-io-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gammaflip-io/openapi/gammaflip-io-data-api-openapi.yml
- filename: gammaflip-io-discovery-api-openapi.yml
  format: yaml
  label: GammaFlip.io Discovery API
  slug: gammaflip-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gammaflip-io/openapi/gammaflip-io-discovery-api-openapi.yml
- filename: gammaflip-io-history-api-openapi.yml
  format: yaml
  label: GammaFlip.io History API
  slug: gammaflip-io-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gammaflip-io/openapi/gammaflip-io-history-api-openapi.yml
consequence_counts:
  read: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: GammaFlip.io Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'GammaFlip.io exposes 13 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GammaFlip.io
provider_slug: gammaflip-io
slug: gammaflip-io-agentic-access
source_filename: gammaflip-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-09'\nmethod: generated\nsource: openapi/gammaflip-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 13\n  by_consequence:\n    read: 13\n  human_in_the_loop_required: 0\noperations:\n- path: /exchanges\n  method: get\n  operationId: listExchanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /coins\n  method: get\n  operationId: listCoins\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /expirations/{exchange}/{coin}\n  method: get\n  operationId: listExpirations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /levels/{exchange}/{coin}\n  method: get\n  operationId: getLevels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gex/term-oi/{exchange}/{coin}\n  method: get\n  operationId: getTermOi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gex/by-strike-enhanced/{exchange}/{coin}/{expiration}\n  method: get\n  operationId: getByStrikeEnhanced\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /history/levels/{exchange}/{coin}\n  method: get\n  operationId: getHistoryLevels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /history/timestamps/{exchange}/{coin}\n  method: get\n  operationId: getHistoryTimestamps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /history/snapshot/{exchange}/{coin}\n  method: get\n  operationId: getHistorySnapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /history/coverage\n  method: get\n  operationId: getHistoryCoverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /history/files/{exchange}/{coin}\n  method: get\n  operationId: listHistoryFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /history/files/{exchange}/{coin}/{date}/{file}\n  method: get\n  operationId: downloadHistoryFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/gammaflip-io/agentic-access/gammaflip-io-agentic-access.yml
summary_line: 13 operations
tags:
- Company
- Finance
- Cryptocurrency
- Market Data
- Trading
---
