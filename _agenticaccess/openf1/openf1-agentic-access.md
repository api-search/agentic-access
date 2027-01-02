---
acting_count: 0
action_class_counts:
  connected: 13
api_specs:
- filename: openf1-drivers-api-openapi.yml
  format: yaml
  label: OpenF1 Drivers API
  slug: openf1-drivers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openf1/openapi/openf1-drivers-api-openapi.yml
- filename: openf1-laps-api-openapi.yml
  format: yaml
  label: OpenF1 Laps API
  slug: openf1-laps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openf1/openapi/openf1-laps-api-openapi.yml
- filename: openf1-meetings-api-openapi.yml
  format: yaml
  label: OpenF1 Meetings API
  slug: openf1-meetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openf1/openapi/openf1-meetings-api-openapi.yml
- filename: openf1-pit-api-openapi.yml
  format: yaml
  label: OpenF1 Pit API
  slug: openf1-pit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openf1/openapi/openf1-pit-api-openapi.yml
- filename: openf1-position-api-openapi.yml
  format: yaml
  label: OpenF1 Position API
  slug: openf1-position-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openf1/openapi/openf1-position-api-openapi.yml
- filename: openf1-racecontrol-api-openapi.yml
  format: yaml
  label: OpenF1 RaceControl API
  slug: openf1-racecontrol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openf1/openapi/openf1-racecontrol-api-openapi.yml
- filename: openf1-sessions-api-openapi.yml
  format: yaml
  label: OpenF1 Sessions API
  slug: openf1-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openf1/openapi/openf1-sessions-api-openapi.yml
- filename: openf1-stints-api-openapi.yml
  format: yaml
  label: OpenF1 Stints API
  slug: openf1-stints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openf1/openapi/openf1-stints-api-openapi.yml
- filename: openf1-teamradio-api-openapi.yml
  format: yaml
  label: OpenF1 TeamRadio API
  slug: openf1-teamradio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openf1/openapi/openf1-teamradio-api-openapi.yml
- filename: openf1-telemetry-api-openapi.yml
  format: yaml
  label: OpenF1 Telemetry API
  slug: openf1-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openf1/openapi/openf1-telemetry-api-openapi.yml
- filename: openf1-weather-api-openapi.yml
  format: yaml
  label: OpenF1 Weather API
  slug: openf1-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openf1/openapi/openf1-weather-api-openapi.yml
- filename: openf1-fastapi-api-openapi.yml
  format: yaml
  label: OpenF1 Fast API
  slug: openf1-fastapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openf1/openapi/openf1-fastapi-api-openapi.yml
- filename: openf1-metrics-api-openapi.yml
  format: yaml
  label: OpenF1 Metrics API
  slug: openf1-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openf1/openapi/openf1-metrics-api-openapi.yml
- filename: openf1-mqtt-api-openapi.yml
  format: yaml
  label: OpenF1 Mqtt API
  slug: openf1-mqtt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openf1/openapi/openf1-mqtt-api-openapi.yml
- filename: openf1-race-lap-api-openapi.yml
  format: yaml
  label: OpenF1 Race Lap API
  slug: openf1-race-lap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openf1/openapi/openf1-race-lap-api-openapi.yml
- filename: openf1-stripe-api-openapi.yml
  format: yaml
  label: OpenF1 Stripe API
  slug: openf1-stripe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openf1/openapi/openf1-stripe-api-openapi.yml
- filename: openf1-subscription-cancel-api-openapi.yml
  format: yaml
  label: OpenF1 Subscription Cancel API
  slug: openf1-subscription-cancel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openf1/openapi/openf1-subscription-cancel-api-openapi.yml
- filename: openf1-subscription-success-api-openapi.yml
  format: yaml
  label: OpenF1 Subscription Success API
  slug: openf1-subscription-success-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openf1/openapi/openf1-subscription-success-api-openapi.yml
- filename: openf1-token-api-openapi.yml
  format: yaml
  label: OpenF1 Token API
  slug: openf1-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openf1/openapi/openf1-token-api-openapi.yml
consequence_counts:
  read: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: OpenF1 Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'OpenF1 exposes 13 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: OpenF1
provider_slug: openf1
slug: openf1-agentic-access
source_filename: openf1-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/openf1-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 13\n  by_consequence:\n    read: 13\n  human_in_the_loop_required: 0\noperations:\n- path: /sessions\n  method: get\n  operationId: listSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /meetings\n  method: get\n  operationId: listMeetings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /drivers\n  method: get\n  operationId: listDrivers\n  x-agentic-access:\n \
  \   action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /laps\n  method: get\n  operationId: listLaps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /car_data\n  method: get\n  operationId: getCarData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /location\n  method: get\n  operationId: getLocation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /position\n  method: get\n  operationId: getPosition\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /intervals\n  method: get\n  operationId: getIntervals\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pit\n  method: get\n  operationId: listPitStops\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stints\n  method: get\n  operationId: listStints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /weather\n  method: get\n  operationId: getWeather\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /race_control\n  method: get\n  operationId: listRaceControl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /team_radio\n\
  \  method: get\n  operationId: listTeamRadio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/openf1/agentic-access/openf1-agentic-access.yml
summary_line: 13 operations
tags:
- Formula 1
- Motorsports
- Telemetry
- Real-Time
- Sports
---
