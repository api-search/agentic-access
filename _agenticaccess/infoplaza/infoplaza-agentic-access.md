---
acting_count: 0
action_class_counts:
  connected: 37
api_specs:
- filename: infoplaza-geo-api-openapi.yml
  format: yaml
  label: Infoplaza Geo API
  slug: infoplaza-geo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infoplaza/openapi/infoplaza-geo-api-openapi.yml
- filename: infoplaza-marine-api-openapi.yml
  format: yaml
  label: Infoplaza Marine API
  slug: infoplaza-marine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infoplaza/openapi/infoplaza-marine-api-openapi.yml
- filename: infoplaza-observations-api-openapi.yml
  format: yaml
  label: Infoplaza Observations API
  slug: infoplaza-observations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infoplaza/openapi/infoplaza-observations-api-openapi.yml
- filename: infoplaza-port-api-openapi.yml
  format: yaml
  label: Infoplaza Port API
  slug: infoplaza-port-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infoplaza/openapi/infoplaza-port-api-openapi.yml
- filename: infoplaza-storms-api-openapi.yml
  format: yaml
  label: Infoplaza Storms API
  slug: infoplaza-storms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infoplaza/openapi/infoplaza-storms-api-openapi.yml
- filename: infoplaza-traffic-api-openapi.yml
  format: yaml
  label: Infoplaza Traffic API
  slug: infoplaza-traffic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infoplaza/openapi/infoplaza-traffic-api-openapi.yml
- filename: infoplaza-transit-api-openapi.yml
  format: yaml
  label: Infoplaza Transit API
  slug: infoplaza-transit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infoplaza/openapi/infoplaza-transit-api-openapi.yml
- filename: infoplaza-weather-api-openapi.yml
  format: yaml
  label: Infoplaza Weather API
  slug: infoplaza-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infoplaza/openapi/infoplaza-weather-api-openapi.yml
consequence_counts:
  read: 37
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Infoplaza Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 37
overview: 'Infoplaza exposes 37 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 37 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Infoplaza
provider_slug: infoplaza
slug: infoplaza-agentic-access
source_filename: infoplaza-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/infoplaza-geo-api-openapi.yml, openapi/infoplaza-marine-api-openapi.yml, openapi/infoplaza-observations-api-openapi.yml,\n  openapi/infoplaza-port-api-openapi.yml, openapi/infoplaza-storms-api-openapi.yml, openapi/infoplaza-traffic-api-openapi.yml,\n  openapi/infoplaza-transit-api-openapi.yml, openapi/infoplaza-weather-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 37\n  by_action_class:\n    connected: 37\n  by_consequence:\n    read: 37\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/geo/nearby\n  method: get\n  operationId: getV1GeoNearby\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /v1/geo/search\n  method: get\n  operationId: getV1GeoSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/marine/shipping/point\n  method: get\n  operationId: getV1MarineShippingPoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/marine/shipping/route\n  method: get\n  operationId: getV1MarineShippingRoute\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/marine/ensemble/models\n  method: get\n  operationId: getV1MarineEnsembleModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/marine/timeseries/models\n\
  \  method: get\n  operationId: getV1MarineTimeseriesModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/marine/timeseries/point\n  method: get\n  operationId: getV1MarineTimeseriesPoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/marine/timeseries/route\n  method: get\n  operationId: getV1MarineTimeseriesRoute\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/marine/ensemble/point\n  method: get\n  operationId: getV1MarineEnsemblePoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/observations/sources\n  method: get\n  operationId: getV1ObservationsSources\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/observations/area\n  method: get\n  operationId: getV1ObservationsArea\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/observations/point\n  method: get\n  operationId: getV1ObservationsPoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/observations/station\n  method: get\n  operationId: getV1ObservationsStation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/observations/stations\n  method: get\n  operationId: getV1ObservationsStations\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/port/list\n  method: get\n  operationId: getV1PortList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/port/info\n  method: get\n  operationId: getV1PortInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/storms\n  method: get\n  operationId: getV1Storms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/traffic/overview\n  method: get\n  operationId: getV1TrafficOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/traffic/geo\n  method: get\n  operationId:\
  \ getV1TrafficGeo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transit/planner/search\n  method: get\n  operationId: getV1TransitPlannerSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transit/implanner\n  method: get\n  operationId: getV1TransitImplanner\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transit/stop/nearby\n  method: get\n  operationId: getV1TransitStopNearby\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transit/stop/departures\n  method: get\n  operationId: getV1TransitStopDepartures\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/weather/forecast\n  method: get\n  operationId: getV1WeatherForecast\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/weather/radar\n  method: get\n  operationId: getV1WeatherRadar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/weather/climate\n  method: get\n  operationId: getV1WeatherClimate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/weather/warnings\n  method: get\n  operationId: getV1WeatherWarnings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /v1/weather/text/nl\n  method: get\n  operationId: getV1WeatherTextNl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/weather/ensemble/models\n  method: get\n  operationId: getV1WeatherEnsembleModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/weather/maps/models\n  method: get\n  operationId: getV1WeatherMapsModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/weather/timeseries/models\n  method: get\n  operationId: getV1WeatherTimeseriesModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/weather/maps/layers\n  method:\
  \ get\n  operationId: getV1WeatherMapsLayers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/weather/timeseries/point\n  method: get\n  operationId: getV1WeatherTimeseriesPoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/weather/timeseries/route\n  method: get\n  operationId: getV1WeatherTimeseriesRoute\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/weather/ensemble/point\n  method: get\n  operationId: getV1WeatherEnsemblePoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/weather/maps/nowcast/info\n  method: get\n  operationId: getV1WeatherMapsNowcastInfo\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/weather/maps/nowcast/layers\n  method: get\n  operationId: getV1WeatherMapsNowcastLayers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/infoplaza/agentic-access/infoplaza-agentic-access.yml
summary_line: 37 operations
tags:
- Company
- Weather
- Mobility
- Forecasting
- Event Planning
- Data Analytics
- Weather Data
- Marine
- Meteorology
- Geospatial
---
