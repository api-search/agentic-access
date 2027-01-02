---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 35
api_specs:
- filename: fchq-io-creators-api-openapi.yml
  format: yaml
  label: FCHQ Creators API
  slug: fchq-io-creators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fchq-io/openapi/fchq-io-creators-api-openapi.yml
- filename: fchq-io-discover-api-openapi.yml
  format: yaml
  label: FCHQ Discover API
  slug: fchq-io-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fchq-io/openapi/fchq-io-discover-api-openapi.yml
- filename: fchq-io-fortnite-api-openapi.yml
  format: yaml
  label: FCHQ Fortnite API
  slug: fchq-io-fortnite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fchq-io/openapi/fchq-io-fortnite-api-openapi.yml
- filename: fchq-io-genres-api-openapi.yml
  format: yaml
  label: FCHQ Genres API
  slug: fchq-io-genres-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fchq-io/openapi/fchq-io-genres-api-openapi.yml
- filename: fchq-io-maps-api-openapi.yml
  format: yaml
  label: FCHQ Maps API
  slug: fchq-io-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fchq-io/openapi/fchq-io-maps-api-openapi.yml
- filename: fchq-io-meta-api-openapi.yml
  format: yaml
  label: FCHQ Meta API
  slug: fchq-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fchq-io/openapi/fchq-io-meta-api-openapi.yml
- filename: fchq-io-search-api-openapi.yml
  format: yaml
  label: FCHQ Search API
  slug: fchq-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fchq-io/openapi/fchq-io-search-api-openapi.yml
consequence_counts:
  read: 35
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: FCHQ Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 36
overview: 'FCHQ exposes 36 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 35 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FCHQ
provider_slug: fchq-io
slug: fchq-io-agentic-access
source_filename: fchq-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/fchq-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 36\n  by_action_class:\n    connected: 35\n    acting: 1\n  by_consequence:\n    read: 35\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/maps/{code}\n  method: get\n  operationId: getMap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/maps/{code}/ccu\n  method: get\n  operationId: getMapCcu\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/maps/{code}/changelog\n  method: get\n\
  \  operationId: getMapChangelog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/maps/{code}/social\n  method: get\n  operationId: getMapSocial\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/maps/{code}/metrics\n  method: get\n  operationId: getMapMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/maps/{code}/metrics/ccu-10min\n  method: get\n  operationId: getMapCcu10min\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/maps/{code}/metrics/ccu-1min\n  method: get\n  operationId: getMapCcu1min\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/maps/{code}/metrics/ccu-realtime\n  method: get\n  operationId: getMapCcuRealtime\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/maps/{code}/ranks\n  method: get\n  operationId: getMapRanks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/maps/{code}/genre-ranks\n  method: get\n  operationId: getMapGenreRanks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/maps/{code}/discovery\n  method: get\n  operationId: getMapDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n- path: /v1/maps/{code}/retention\n  method: get\n  operationId: getMapRetention\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/maps/{code}/earnings-estimate\n  method: get\n  operationId: getMapEarnings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/maps\n  method: get\n  operationId: listMaps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/maps/batch\n  method: post\n  operationId: batchMaps\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/search\n  method: get\n  operationId: searchMaps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/genres\n  method: get\n  operationId: listGenres\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/genres/{slug}/rankings\n  method: get\n  operationId: getGenreRankings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/creators\n  method: get\n  operationId: searchCreators\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/creators/{code}\n  method: get\n  operationId: getCreator\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/creators/{code}/ccu\n  method: get\n  operationId: getCreatorCcu\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/creators/{code}/followers\n  method: get\n  operationId: getCreatorFollowers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/creators/{code}/maps\n  method: get\n  operationId: getCreatorMaps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/creators/{code}/ranks\n  method: get\n  operationId: getCreatorRanks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/creators/{code}/earnings-estimate\n  method: get\n  operationId: getCreatorEarnings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/discover\n  method: get\n  operationId: getDiscover\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/discover/panels\n  method: get\n  operationId: getDiscoverPanels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/discover/panels/{id}/history\n  method: get\n  operationId: getDiscoverPanelHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fortnite/ccu\n  method: get\n  operationId: getFortniteCcu\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fortnite/players\n  method: get\n  operationId: getFortnitePlayers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fortnite/metrics\n  method: get\n  operationId: getFortniteMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fortnite/status\n  method: get\n  operationId: getFortniteStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/taxonomy\n  method: get\n  operationId: getTaxonomy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/features\n  method: get\n  operationId: listFeatures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/types\n  method: get\n  operationId: listTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/fchq-io/agentic-access/fchq-io-agentic-access.yml
summary_line: 36 operations · 1 acting
tags:
- Company
- Gaming
- Fortnite
- Analytics
- Game Data
- MCP
- Creators
- Metrics
---
