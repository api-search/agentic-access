---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 17
api_specs:
- filename: peakcam-io-ask-api-openapi.yml
  format: yaml
  label: Peak Cam Resorts Ask API
  slug: peakcam-io-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peakcam-io/openapi/peakcam-io-ask-api-openapi.yml
- filename: peakcam-io-batch-api-openapi.yml
  format: yaml
  label: Peak Cam Resorts Batch API
  slug: peakcam-io-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peakcam-io/openapi/peakcam-io-batch-api-openapi.yml
- filename: peakcam-io-cams-api-openapi.yml
  format: yaml
  label: Peak Cam Resorts Cams API
  slug: peakcam-io-cams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peakcam-io/openapi/peakcam-io-cams-api-openapi.yml
- filename: peakcam-io-forecast-api-openapi.yml
  format: yaml
  label: Peak Cam Resorts Forecast API
  slug: peakcam-io-forecast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peakcam-io/openapi/peakcam-io-forecast-api-openapi.yml
- filename: peakcam-io-history-api-openapi.yml
  format: yaml
  label: Peak Cam Resorts History API
  slug: peakcam-io-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peakcam-io/openapi/peakcam-io-history-api-openapi.yml
- filename: peakcam-io-leaderboards-api-openapi.yml
  format: yaml
  label: Peak Cam Resorts Leaderboards API
  slug: peakcam-io-leaderboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peakcam-io/openapi/peakcam-io-leaderboards-api-openapi.yml
- filename: peakcam-io-powder-api-openapi.yml
  format: yaml
  label: Peak Cam Resorts Powder API
  slug: peakcam-io-powder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peakcam-io/openapi/peakcam-io-powder-api-openapi.yml
- filename: peakcam-io-resorts-api-openapi.yml
  format: yaml
  label: Peak Cam Resorts Resorts API
  slug: peakcam-io-resorts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peakcam-io/openapi/peakcam-io-resorts-api-openapi.yml
- filename: peakcam-io-score-api-openapi.yml
  format: yaml
  label: Peak Cam Resorts Score API
  slug: peakcam-io-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peakcam-io/openapi/peakcam-io-score-api-openapi.yml
- filename: peakcam-io-status-api-openapi.yml
  format: yaml
  label: Peak Cam Resorts Status API
  slug: peakcam-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peakcam-io/openapi/peakcam-io-status-api-openapi.yml
consequence_counts:
  read: 17
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Peak Cam Resorts Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 19
overview: 'Peak Cam Resorts exposes 19 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Peak Cam Resorts
provider_slug: peakcam-io
slug: peakcam-io-agentic-access
source_filename: peakcam-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/peakcam-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 17\n    acting: 2\n  by_consequence:\n    read: 17\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /resorts\n  method: get\n  operationId: listResorts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /snow-report\n  method: get\n  operationId: getSnowReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /resorts/{slug}/score-components\n  method:\
  \ get\n  operationId: getResortScoreComponents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /resorts/{slug}\n  method: get\n  operationId: getResort\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /resorts/{slug}/cams\n  method: get\n  operationId: getResortCams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /resorts/{slug}/conditions\n  method: get\n  operationId: getResortConditions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /resorts/{slug}/timelapses\n  method: get\n  operationId: getResortTimelapses\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /resorts/{slug}/forecast\n  method: get\n  operationId: getResortForecast\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /resorts/{slug}/forecast-accuracy\n  method: get\n  operationId: getResortForecastAccuracy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /resorts/search-index\n  method: get\n  operationId: getSearchIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /powder\n  method: get\n  operationId: findPowder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /status\n  method: get\n  operationId: getServiceStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ask\n  method: get\n  operationId: getAsk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ask\n  method: post\n  operationId: postAsk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /resorts/{slug}/history\n  method: get\n  operationId: getResortHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /resorts/{slug}/season-stats\n\
  \  method: get\n  operationId: getResortSeasonStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /resorts/{slug}/monthly\n  method: get\n  operationId: getResortMonthly\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /leaderboards/{kind}\n  method: get\n  operationId: getLeaderboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /batch\n  method: post\n  operationId: batchRead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/peakcam-io/agentic-access/peakcam-io-agentic-access.yml
summary_line: 19 operations · 2 acting
tags:
- Ski
- Webcams
- Snow Report
- Weather
- Outdoors
---
