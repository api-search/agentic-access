---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 14
api_specs:
- filename: penguin-stats-io-account-api-openapi.yml
  format: yaml
  label: Penguin Statistics Account API
  slug: penguin-stats-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penguin-stats-io/openapi/penguin-stats-io-account-api-openapi.yml
- filename: penguin-stats-io-eventperiod-api-openapi.yml
  format: yaml
  label: Penguin Statistics Event Period API
  slug: penguin-stats-io-eventperiod-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penguin-stats-io/openapi/penguin-stats-io-eventperiod-api-openapi.yml
- filename: penguin-stats-io-formula-api-openapi.yml
  format: yaml
  label: Penguin Statistics Formula API
  slug: penguin-stats-io-formula-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penguin-stats-io/openapi/penguin-stats-io-formula-api-openapi.yml
- filename: penguin-stats-io-frontendconfig-api-openapi.yml
  format: yaml
  label: Penguin Statistics Frontend Config API
  slug: penguin-stats-io-frontendconfig-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penguin-stats-io/openapi/penguin-stats-io-frontendconfig-api-openapi.yml
- filename: penguin-stats-io-item-api-openapi.yml
  format: yaml
  label: Penguin Statistics Item API
  slug: penguin-stats-io-item-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penguin-stats-io/openapi/penguin-stats-io-item-api-openapi.yml
- filename: penguin-stats-io-notice-api-openapi.yml
  format: yaml
  label: Penguin Statistics Notice API
  slug: penguin-stats-io-notice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penguin-stats-io/openapi/penguin-stats-io-notice-api-openapi.yml
- filename: penguin-stats-io-report-api-openapi.yml
  format: yaml
  label: Penguin Statistics Report API
  slug: penguin-stats-io-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penguin-stats-io/openapi/penguin-stats-io-report-api-openapi.yml
- filename: penguin-stats-io-result-api-openapi.yml
  format: yaml
  label: Penguin Statistics Result API
  slug: penguin-stats-io-result-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penguin-stats-io/openapi/penguin-stats-io-result-api-openapi.yml
- filename: penguin-stats-io-sitestats-api-openapi.yml
  format: yaml
  label: Penguin Statistics Site Stats API
  slug: penguin-stats-io-sitestats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penguin-stats-io/openapi/penguin-stats-io-sitestats-api-openapi.yml
- filename: penguin-stats-io-stage-api-openapi.yml
  format: yaml
  label: Penguin Statistics Stage API
  slug: penguin-stats-io-stage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penguin-stats-io/openapi/penguin-stats-io-stage-api-openapi.yml
- filename: penguin-stats-io-zone-api-openapi.yml
  format: yaml
  label: Penguin Statistics Zone API
  slug: penguin-stats-io-zone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penguin-stats-io/openapi/penguin-stats-io-zone-api-openapi.yml
consequence_counts:
  read: 14
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Penguin Statistics Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 19
overview: 'Penguin Statistics exposes 19 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Penguin Statistics
provider_slug: penguin-stats-io
slug: penguin-stats-io-agentic-access
source_filename: penguin-stats-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/penguin-stats-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 14\n    acting: 5\n  by_consequence:\n    read: 14\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /PenguinStats/api/v2/config\n  method: get\n  operationId: getFrontendConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /PenguinStats/api/v2/formula\n  method: get\n  operationId: getFormula\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /PenguinStats/api/v2/items\n  method: get\n  operationId: getAllItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /PenguinStats/api/v2/items/{itemId}\n  method: get\n  operationId: getAnItemWithID\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /PenguinStats/api/v2/notice\n  method: get\n  operationId: getAllNotices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /PenguinStats/api/v2/period\n  method: get\n  operationId: getAllEventPeriods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /PenguinStats/api/v2/report\n  method: post\n  operationId: submitADropReport\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /PenguinStats/api/v2/report/recall\n  method: post\n  operationId: recallADropReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /PenguinStats/api/v2/report/recognition\n  method: post\n  operationId: bulkSubmitWithFrontendRecognition\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /PenguinStats/api/v2/result/advanced\n  method: post\n  operationId: executeAdvancedQuery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /PenguinStats/api/v2/result/matrix\n  method: get\n  operationId: getDropMatrix\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /PenguinStats/api/v2/result/pattern\n  method: get\n  operationId: getPatternMatrix\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /PenguinStats/api/v2/result/trends\n  method: get\n  operationId: getTrends\n  x-agentic-access:\n \
  \   action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /PenguinStats/api/v2/stages\n  method: get\n  operationId: getAllStages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /PenguinStats/api/v2/stages/{stageId}\n  method: get\n  operationId: getAStageWithID\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /PenguinStats/api/v2/stats\n  method: get\n  operationId: getSiteStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /PenguinStats/api/v2/users\n  method: post\n  operationId: loginWithPenguinID\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /PenguinStats/api/v2/zones\n  method: get\n  operationId: getAllZones\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /PenguinStats/api/v2/zones/{zoneId}\n  method: get\n  operationId: getAZoneWithID\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/penguin-stats-io/agentic-access/penguin-stats-io-agentic-access.yml
summary_line: 19 operations · 5 acting
tags:
- Company
- Gaming
- Statistics
- Open Data
- Crowdsourcing
- MCP
- Arknights
---
