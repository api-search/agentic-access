---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 16
api_specs:
- filename: perigeetides-com-astronomy-api-openapi.yml
  format: yaml
  label: Perigee Tides Astronomy API
  slug: perigeetides-com-astronomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perigeetides-com/openapi/perigeetides-com-astronomy-api-openapi.yml
- filename: perigeetides-com-coast-api-openapi.yml
  format: yaml
  label: Perigee Tides Coast API
  slug: perigeetides-com-coast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perigeetides-com/openapi/perigeetides-com-coast-api-openapi.yml
- filename: perigeetides-com-decisions-api-openapi.yml
  format: yaml
  label: Perigee Tides Decisions API
  slug: perigeetides-com-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perigeetides-com/openapi/perigeetides-com-decisions-api-openapi.yml
- filename: perigeetides-com-observations-api-openapi.yml
  format: yaml
  label: Perigee Tides Observations API
  slug: perigeetides-com-observations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perigeetides-com/openapi/perigeetides-com-observations-api-openapi.yml
- filename: perigeetides-com-platform-api-openapi.yml
  format: yaml
  label: Perigee Tides Platform API
  slug: perigeetides-com-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perigeetides-com/openapi/perigeetides-com-platform-api-openapi.yml
- filename: perigeetides-com-stations-api-openapi.yml
  format: yaml
  label: Perigee Tides Stations API
  slug: perigeetides-com-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perigeetides-com/openapi/perigeetides-com-stations-api-openapi.yml
consequence_counts:
  read: 16
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Perigee Tides Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 18
overview: 'Perigee Tides exposes 18 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Perigee Tides
provider_slug: perigeetides-com
slug: perigeetides-com-agentic-access
source_filename: perigeetides-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/perigeetides-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    connected: 16\n    acting: 2\n  by_consequence:\n    read: 16\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/tides\n  method: get\n  operationId: getTides\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/conditions\n  method: get\n  operationId: getCoastConditions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sun-moon\n  method:\
  \ get\n  operationId: getSunMoon\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/best-time\n  method: get\n  operationId: findBestTime\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/places\n  method: get\n  operationId: findPlaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stations\n  method: get\n  operationId: listStations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stations/nearest\n  method: get\n  operationId: findNearestStations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stations/{id}\n  method: get\n  operationId: getStation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stations/{id}/predictions\n  method: get\n  operationId: getTidePredictions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stations/{id}/water-levels\n  method: get\n  operationId: getWaterLevels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stations/{id}/conditions\n  method: get\n  operationId: getStationConditions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stations/{id}/forecast\n\
  \  method: get\n  operationId: getMarineForecast\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/astronomy\n  method: get\n  operationId: getAstronomy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/decisions/trip-health\n  method: post\n  operationId: getTripHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/decisions/best-window\n  method: post\n  operationId: findBestWindow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/decisions/evaluate-rules\n  method: post\n  operationId: evaluateDecisionRules\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/decisions/material-change\n  method: post\n  operationId: detectMaterialChange\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/developer/status\n  method: get\n  operationId: getDeveloperStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/perigeetides-com/agentic-access/perigeetides-com-agentic-access.yml
summary_line: 18 operations · 2 acting
tags:
- Company
- Tides
- NOAA
- Marine Weather
---
