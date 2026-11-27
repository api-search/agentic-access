---
acting_count: 0
action_class_counts:
  connected: 20
api_specs:
- filename: artificialwatch-cutoffs-api-openapi.yml
  format: yaml
  label: ArtificialWatch Cutoffs API
  slug: artificialwatch-cutoffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artificialwatch/openapi/artificialwatch-cutoffs-api-openapi.yml
- filename: artificialwatch-leaderboards-api-openapi.yml
  format: yaml
  label: ArtificialWatch Leaderboards API
  slug: artificialwatch-leaderboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artificialwatch/openapi/artificialwatch-leaderboards-api-openapi.yml
- filename: artificialwatch-open-weights-api-openapi.yml
  format: yaml
  label: ArtificialWatch Open Weights API
  slug: artificialwatch-open-weights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artificialwatch/openapi/artificialwatch-open-weights-api-openapi.yml
- filename: artificialwatch-prices-api-openapi.yml
  format: yaml
  label: ArtificialWatch Prices API
  slug: artificialwatch-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artificialwatch/openapi/artificialwatch-prices-api-openapi.yml
- filename: artificialwatch-releases-api-openapi.yml
  format: yaml
  label: ArtificialWatch Releases API
  slug: artificialwatch-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artificialwatch/openapi/artificialwatch-releases-api-openapi.yml
- filename: artificialwatch-retirements-api-openapi.yml
  format: yaml
  label: ArtificialWatch Retirements API
  slug: artificialwatch-retirements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artificialwatch/openapi/artificialwatch-retirements-api-openapi.yml
- filename: artificialwatch-stealth-api-openapi.yml
  format: yaml
  label: ArtificialWatch Stealth API
  slug: artificialwatch-stealth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artificialwatch/openapi/artificialwatch-stealth-api-openapi.yml
consequence_counts:
  read: 20
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ArtificialWatch Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 20
overview: 'ArtificialWatch exposes 20 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ArtificialWatch
provider_slug: artificialwatch
slug: artificialwatch-agentic-access
source_filename: artificialwatch-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/artificialwatch-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 20\n  by_consequence:\n    read: 20\n  human_in_the_loop_required: 0\noperations:\n- path: /data/releases.json\n  method: get\n  operationId: getReleases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/releases.csv\n  method: get\n  operationId: getReleasesCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/releases.ics\n  method: get\n  operationId:\
  \ getReleasesCalendar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/llm-prices.json\n  method: get\n  operationId: getLlmPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/llm-prices.csv\n  method: get\n  operationId: getLlmPricesCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/bench-index.json\n  method: get\n  operationId: getBenchIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/bench-index.csv\n  method: get\n  operationId: getBenchIndexCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/coding-index.json\n  method: get\n  operationId: getCodingIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/coding-index.csv\n  method: get\n  operationId: getCodingIndexCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/lead-time.json\n  method: get\n  operationId: getLeadTime\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/lead-time.csv\n  method: get\n  operationId: getLeadTimeCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/model-retirements.json\n  method:\
  \ get\n  operationId: getModelRetirements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/model-retirements.csv\n  method: get\n  operationId: getModelRetirementsCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/model-retirements.ics\n  method: get\n  operationId: getModelRetirementsCalendar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/knowledge-cutoffs.json\n  method: get\n  operationId: getKnowledgeCutoffs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/knowledge-cutoffs.csv\n  method: get\n  operationId: getKnowledgeCutoffsCsv\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/open-weights.json\n  method: get\n  operationId: getOpenWeights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/open-weights.csv\n  method: get\n  operationId: getOpenWeightsCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/stealth-models.json\n  method: get\n  operationId: getStealthModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/stealth-models.csv\n  method: get\n  operationId: getStealthModelsCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/artificialwatch/agentic-access/artificialwatch-agentic-access.yml
summary_line: 20 operations
tags:
- AI MODEL DATA
- Leaderboards
- Benchmarks
- RSS feed
- Open Data
---
