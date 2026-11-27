---
acting_count: 0
action_class_counts:
  connected: 14
api_specs:
- filename: mukoko-com-news-api-openapi.yml
  format: yaml
  label: Mukoko News API
  slug: mukoko-com-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mukoko-com/openapi/mukoko-com-news-api-openapi.yml
- filename: mukoko-com-service-api-openapi.yml
  format: yaml
  label: Mukoko Service API
  slug: mukoko-com-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mukoko-com/openapi/mukoko-com-service-api-openapi.yml
- filename: mukoko-com-weather-api-openapi.yml
  format: yaml
  label: Mukoko Weather API
  slug: mukoko-com-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mukoko-com/openapi/mukoko-com-weather-api-openapi.yml
consequence_counts:
  read: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Mukoko Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'Mukoko exposes 14 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Mukoko
provider_slug: mukoko-com
slug: mukoko-com-agentic-access
source_filename: mukoko-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/mukoko-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 14\n  by_consequence:\n    read: 14\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: getOpenApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/news/articles\n  method: get\n  operationId: listNewsArticles\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/news/articles/{id}\n  method: get\n  operationId: getNewsArticle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/news/publishers\n  method: get\n  operationId: listNewsPublishers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/news/authors\n  method: get\n  operationId: listNewsAuthors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/weather\n  method: get\n  operationId: getWeather\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/weather/forecast\n  method: get\n  operationId: getWeatherForecast\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/weather/air-quality\n  method: get\n  operationId: getWeatherAirQuality\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/weather/metar\n  method: get\n  operationId: getWeatherMetar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/weather/airports/nearest\n  method: get\n  operationId: getWeatherNearestAirports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/weather/search\n  method: get\n  operationId: searchWeatherLocations\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/weather/geo\n  method: get\n  operationId: getWeatherGeo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/weather/locations\n  method: get\n  operationId: listWeatherLocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/mukoko-com/agentic-access/mukoko-com-agentic-access.yml
summary_line: 14 operations
tags:
- Company
- Super App
- Africa
- Event
- Weather
- News
---
