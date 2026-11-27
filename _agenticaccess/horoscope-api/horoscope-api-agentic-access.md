---
acting_count: 0
action_class_counts:
  connected: 22
api_specs:
- filename: horoscope-api-calendar-api-openapi.yml
  format: yaml
  label: Horoscope API Calendar API
  slug: horoscope-api-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/horoscope-api/openapi/horoscope-api-calendar-api-openapi.yml
- filename: horoscope-api-horoscopes-api-openapi.yml
  format: yaml
  label: Horoscope API Horoscopes API
  slug: horoscope-api-horoscopes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/horoscope-api/openapi/horoscope-api-horoscopes-api-openapi.yml
- filename: horoscope-api-planetary-data-api-openapi.yml
  format: yaml
  label: Horoscope API Planetary data API
  slug: horoscope-api-planetary-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/horoscope-api/openapi/horoscope-api-planetary-data-api-openapi.yml
- filename: horoscope-api-tarot-api-openapi.yml
  format: yaml
  label: Horoscope API Tarot API
  slug: horoscope-api-tarot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/horoscope-api/openapi/horoscope-api-tarot-api-openapi.yml
consequence_counts:
  read: 22
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Horoscope API Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 22
overview: 'Horoscope API exposes 22 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Horoscope API
provider_slug: horoscope-api
slug: horoscope-api-agentic-access
source_filename: horoscope-api-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/horoscope-api-calendar-api-openapi.yml, openapi/horoscope-api-horoscopes-api-openapi.yml,\n  openapi/horoscope-api-planetary-data-api-openapi.yml, openapi/horoscope-api-tarot-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    connected: 22\n  by_consequence:\n    read: 22\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/panchang\n  method: get\n  operationId: getPanchang\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/panchang\n  method: options\n  operationId: getPanchangPreflight\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/times\n  method: get\n  operationId: getSunMoonTimes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/times\n  method: options\n  operationId: getSunMoonTimesPreflight\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/get-horoscope/daily\n  method: get\n  operationId: getDailyHoroscope\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/get-horoscope/daily\n  method: options\n  operationId: getDailyHoroscopePreflight\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/get-horoscope/weekly\n  method: get\n  operationId: getWeeklyHoroscope\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/get-horoscope/weekly\n  method: options\n  operationId: getWeeklyHoroscopePreflight\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/get-horoscope/monthly\n  method: get\n  operationId: getMonthlyHoroscope\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/get-horoscope/monthly\n  method: options\n  operationId: getMonthlyHoroscopePreflight\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/planetary-positions\n\
  \  method: get\n  operationId: getPlanetaryPositions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/planetary-positions\n  method: options\n  operationId: getPlanetaryPositionsPreflight\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/astrology\n  method: get\n  operationId: getAstrology\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/astrology\n  method: options\n  operationId: getAstrologyPreflight\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tarot/cards\n  method: get\n  operationId: getTarotCards\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tarot/cards\n  method: options\n  operationId: getTarotCardsPreflight\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tarot/cards/major\n  method: get\n  operationId: getMajorArcana\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tarot/cards/major\n  method: options\n  operationId: getMajorArcanaPreflight\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tarot/cards/minor\n  method: get\n  operationId: getMinorArcana\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /api/v1/tarot/cards/minor\n  method: options\n  operationId: getMinorArcanaPreflight\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tarot/cards/random\n  method: get\n  operationId: drawTarotCards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tarot/cards/random\n  method: options\n  operationId: drawTarotCardsPreflight\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/horoscope-api/agentic-access/horoscope-api-agentic-access.yml
summary_line: 22 operations
tags:
- Astrology
- Content
- Horoscope
- Zodiac
---
