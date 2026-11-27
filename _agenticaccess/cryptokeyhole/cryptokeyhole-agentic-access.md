---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 32
api_specs:
- filename: cryptokeyhole-charts-api-openapi.yml
  format: yaml
  label: CryptoKeyhole Charts API
  slug: cryptokeyhole-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptokeyhole/openapi/cryptokeyhole-charts-api-openapi.yml
- filename: cryptokeyhole-indices-api-openapi.yml
  format: yaml
  label: CryptoKeyhole Indices API
  slug: cryptokeyhole-indices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptokeyhole/openapi/cryptokeyhole-indices-api-openapi.yml
- filename: cryptokeyhole-markets-api-openapi.yml
  format: yaml
  label: CryptoKeyhole Markets API
  slug: cryptokeyhole-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptokeyhole/openapi/cryptokeyhole-markets-api-openapi.yml
- filename: cryptokeyhole-platform-api-openapi.yml
  format: yaml
  label: CryptoKeyhole Platform API
  slug: cryptokeyhole-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptokeyhole/openapi/cryptokeyhole-platform-api-openapi.yml
- filename: cryptokeyhole-tools-api-openapi.yml
  format: yaml
  label: CryptoKeyhole Tools API
  slug: cryptokeyhole-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptokeyhole/openapi/cryptokeyhole-tools-api-openapi.yml
consequence_counts:
  read: 32
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CryptoKeyhole Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 35
overview: 'CryptoKeyhole exposes 35 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 32 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CryptoKeyhole
provider_slug: cryptokeyhole
slug: cryptokeyhole-agentic-access
source_filename: cryptokeyhole-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/cryptokeyhole-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 35\n  by_action_class:\n    connected: 32\n    acting: 3\n  by_consequence:\n    read: 32\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assets\n  method: get\n  operationId: listAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog\n  method: get\n  operationId: getCatalog\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /series\n  method: get\n  operationId: getSeries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /formula\n  method: get\n  operationId: getFormula\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /export\n  method: get\n  operationId: exportSeries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fear-and-greed\n  method: get\n  operationId: getFearAndGreed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fear-and-greed/coins\n\
  \  method: get\n  operationId: listFearAndGreedCoins\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /leverage\n  method: get\n  operationId: getLeverageGauge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/closes\n  method: get\n  operationId: getDailyCloses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /perps\n  method: get\n  operationId: getPerpsScreener\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /screener/fields\n  method: get\n  operationId: getScreenerFields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /screener/assets\n  method: get\n  operationId: getAssetScreen\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /carry\n  method: get\n  operationId: getCarryScanner\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /carry/pair\n  method: get\n  operationId: getCarryPair\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /perps/history\n  method: get\n  operationId: getPerpsHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /carry/history\n  method: get\n  operationId: getCarryHistory\n  x-agentic-access:\n \
  \   action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /carry/funding\n  method: get\n  operationId: getSettledFunding\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /moves/latest\n  method: get\n  operationId: getLatestMove\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /moves\n  method: get\n  operationId: listMoves\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sql\n  method: get\n  operationId: querySql\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sql\n  method: post\n  operationId: querySqlPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sql/schema\n  method: get\n  operationId: getSqlSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bulk/metric\n  method: get\n  operationId: getEveryCoin\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bulk/files\n  method: get\n  operationId: listBulkFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bulk/file/{name}\n  method: get\n  operationId: downloadBulkFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vintages\n  method: get\n  operationId: getVintages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vintages/charts\n  method: get\n  operationId: listVintageCharts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-webhooks\n  method:\
  \ get\n  operationId: listDataWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-webhooks\n  method: post\n  operationId: addDataWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data-webhooks/delete\n  method: post\n  operationId: deleteDataWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /live/stream\n  method: get\n  operationId: liveStream\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /live/channels\n  method: get\n  operationId: liveChannels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/cryptokeyhole/agentic-access/cryptokeyhole-agentic-access.yml
summary_line: 35 operations · 3 acting
tags:
- Cryptocurrency
- Blockchain
- Analytics
- Data
- Charts
---
