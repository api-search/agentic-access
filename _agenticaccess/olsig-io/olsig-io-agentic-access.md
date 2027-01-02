---
acting_count: 0
action_class_counts:
  connected: 17
api_specs:
- filename: olsig-io-fx-api-openapi.yml
  format: yaml
  label: Olsig Fx API
  slug: olsig-io-fx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olsig-io/openapi/olsig-io-fx-api-openapi.yml
- filename: olsig-io-health-api-openapi.yml
  format: yaml
  label: Olsig Health API
  slug: olsig-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olsig-io/openapi/olsig-io-health-api-openapi.yml
- filename: olsig-io-public-api-openapi.yml
  format: yaml
  label: Olsig Public API
  slug: olsig-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olsig-io/openapi/olsig-io-public-api-openapi.yml
consequence_counts:
  read: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Olsig Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'Olsig exposes 17 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Olsig
provider_slug: olsig-io
slug: olsig-io-agentic-access
source_filename: olsig-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/olsig-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 17\n  by_consequence:\n    read: 17\n  human_in_the_loop_required: 0\noperations:\n- path: /api/public/signals\n  method: get\n  operationId: getPublicSignals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/signals.csv\n  method: get\n  operationId: getPublicSignalsCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/track-record\n  method: get\n\
  \  operationId: getPublicTrackRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/track-record.csv\n  method: get\n  operationId: getPublicTrackRecordCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/briefings\n  method: get\n  operationId: listPublicBriefings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/briefings/{slug}\n  method: get\n  operationId: getPublicBriefingBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/ontology/graph\n  method: get\n  operationId: getPublicOntologyGraph\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/ontology/assets\n  method: get\n  operationId: listPublicOntologyAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/ontology/search\n  method: get\n  operationId: searchPublicOntology\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/ontology/paths\n  method: get\n  operationId: getPublicOntologyPaths\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/ontology/simulate\n  method: get\n  operationId: simulatePublicOntologyShock\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/ontology/smart-money\n  method: get\n  operationId: getPublicOntologySmartMoney\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/ontology/ask\n  method: get\n  operationId: askPublicOntology\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/ontology/contracts\n  method: get\n  operationId: listPublicSemanticContracts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/ontology/contracts/{contract_name}\n  method: get\n  operationId: runPublicSemanticContract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/fx\n  method: get\n  operationId: getPublicFxRate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health\n  method: get\n  operationId: getPublicHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/olsig-io/agentic-access/olsig-io-agentic-access.yml
summary_line: 17 operations
tags:
- Company
- Prediction Markets
- Market Data
- Financial Data
- MCP
- Causal Graph
- Open Data
- South Korea
---
