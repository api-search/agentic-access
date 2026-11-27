---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 33
api_specs:
- filename: openwaters-io-authentication-api-openapi.yml
  format: yaml
  label: Open Waters Authentication API
  slug: openwaters-io-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openwaters-io/openapi/openwaters-io-authentication-api-openapi.yml
- filename: openwaters-io-contributing-api-openapi.yml
  format: yaml
  label: Open Waters Contributing API
  slug: openwaters-io-contributing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openwaters-io/openapi/openwaters-io-contributing-api-openapi.yml
- filename: openwaters-io-currents-api-openapi.yml
  format: yaml
  label: Open Waters Currents API
  slug: openwaters-io-currents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openwaters-io/openapi/openwaters-io-currents-api-openapi.yml
- filename: openwaters-io-stations-api-openapi.yml
  format: yaml
  label: Open Waters Stations API
  slug: openwaters-io-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openwaters-io/openapi/openwaters-io-stations-api-openapi.yml
- filename: openwaters-io-status-api-openapi.yml
  format: yaml
  label: Open Waters Status API
  slug: openwaters-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openwaters-io/openapi/openwaters-io-status-api-openapi.yml
- filename: openwaters-io-tides-api-openapi.yml
  format: yaml
  label: Open Waters Tides API
  slug: openwaters-io-tides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openwaters-io/openapi/openwaters-io-tides-api-openapi.yml
- filename: openwaters-io-vessels-api-openapi.yml
  format: yaml
  label: Open Waters Vessels API
  slug: openwaters-io-vessels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openwaters-io/openapi/openwaters-io-vessels-api-openapi.yml
consequence_counts:
  read: 33
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Open Waters Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 35
overview: 'Open Waters exposes 35 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 33 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Open Waters
provider_slug: openwaters-io
slug: openwaters-io-agentic-access
source_filename: openwaters-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/ais-openapi.json, openapi/openwaters-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 35\n  by_action_class:\n    connected: 33\n    acting: 2\n  by_consequence:\n    read: 33\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/vessels\n  method: get\n  operationId: getVessels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vessels/{mmsi}\n  method: get\n  operationId: getVessel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vessels/{mmsi}/track\n\
  \  method: get\n  operationId: getVesselTrack\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vessels/tiles.json\n  method: get\n  operationId: getVesselTileJSON\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vessels/tiles/{z}/{x}/{y}\n  method: get\n  operationId: getVesselTile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stations\n  method: get\n  operationId: listStations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stations/{id}\n  method: get\n  operationId: getStation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/coverage/tiles.json\n  method: get\n  operationId: getCoverageTileJSON\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/coverage/tiles/{z}/{x}/{y}\n  method: get\n  operationId: getCoverageTile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys\n  method: post\n  operationId: mintKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/receive\n  method: post\n  operationId: receive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/nmea\n  method: get\n  operationId: nmeaStream\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: getOpenAPI\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /tides\n  method: get\n  operationId: getTides\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tides/extremes\n  method: get\n  operationId: getTidesExtremes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tides/timeline\n  method: get\n  operationId: getTidesTimeline\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tides/stations/{id}\n  method: get\n  operationId: getTidesStationsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tides/stations/{source}/{id}\n  method: get\n  operationId: getTidesStationsBySourceAndId\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tides/stations\n  method: get\n  operationId: getTidesStations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tides/stations/{source}/{id}/extremes\n  method: get\n  operationId: getTidesStationsBySourceAndIdExtremes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tides/stations/{source}/{id}/timeline\n  method: get\n  operationId: getTidesStationsBySourceAndIdTimeline\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tides/openapi.json\n  method: get\n  operationId: getTidesOpenapi\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /currents\n  method: get\n  operationId: getCurrents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /currents/openapi.json\n  method: get\n  operationId: getCurrentsOpenapi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /currents/events\n  method: get\n  operationId: getCurrentsEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /currents/timeline\n  method: get\n  operationId: getCurrentsTimeline\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /currents/stations\n\
  \  method: get\n  operationId: getCurrentsStations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /currents/stations/{source}/{id}\n  method: get\n  operationId: getCurrentsStationsBySourceAndId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /currents/stations/{id}\n  method: get\n  operationId: getCurrentsStationsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /currents/stations/{source}/{id}/events\n  method: get\n  operationId: getCurrentsStationsBySourceAndIdEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /currents/stations/{id}/events\n  method: get\n\
  \  operationId: getCurrentsStationsByIdEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /currents/stations/{source}/{id}/timeline\n  method: get\n  operationId: getCurrentsStationsBySourceAndIdTimeline\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /currents/stations/{id}/timeline\n  method: get\n  operationId: getCurrentsStationsByIdTimeline\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/openwaters-io/agentic-access/openwaters-io-agentic-access.yml
summary_line: 35 operations · 2 acting
tags:
- Marine
- Open Source
- Data
- Navigation
---
