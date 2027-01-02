---
acting_count: 0
action_class_counts:
  connected: 38
api_specs:
- filename: truthbear-co-gauge-api-openapi.yml
  format: yaml
  label: Truth Bear Gauge API
  slug: truthbear-co-gauge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truthbear-co/openapi/truthbear-co-gauge-api-openapi.yml
- filename: truthbear-co-pay-api-openapi.yml
  format: yaml
  label: Truth Bear Pay API
  slug: truthbear-co-pay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truthbear-co/openapi/truthbear-co-pay-api-openapi.yml
- filename: truthbear-co-resolve-api-openapi.yml
  format: yaml
  label: Truth Bear Resolve API
  slug: truthbear-co-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truthbear-co/openapi/truthbear-co-resolve-api-openapi.yml
- filename: truthbear-co-stable-api-openapi.yml
  format: yaml
  label: Truth Bear Stable API
  slug: truthbear-co-stable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truthbear-co/openapi/truthbear-co-stable-api-openapi.yml
- filename: truthbear-co-stablecoin-api-openapi.yml
  format: yaml
  label: Truth Bear Stablecoin API
  slug: truthbear-co-stablecoin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truthbear-co/openapi/truthbear-co-stablecoin-api-openapi.yml
- filename: truthbear-co-trust-api-openapi.yml
  format: yaml
  label: Truth Bear Trust API
  slug: truthbear-co-trust-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truthbear-co/openapi/truthbear-co-trust-api-openapi.yml
consequence_counts:
  read: 38
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Truth Bear Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 38
overview: 'Truth Bear exposes 38 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 38 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Truth Bear
provider_slug: truthbear-co
slug: truthbear-co-agentic-access
source_filename: truthbear-co-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/truthbear-co-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 38\n  by_action_class:\n    connected: 38\n  by_consequence:\n    read: 38\n  human_in_the_loop_required: 0\noperations:\n- path: /stablecoin-deaths\n  method: get\n  operationId: stablecoin_deaths\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trust/precheck\n  method: get\n  operationId: trust_precheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trust/scorecard\n  method: get\n  operationId:\
  \ trust_scorecard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trust/graveyard\n  method: get\n  operationId: trust_graveyard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stable/coin\n  method: get\n  operationId: stable_coin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stable/census\n  method: get\n  operationId: stable_census\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stable/graveyard\n  method: get\n  operationId: stable_graveyard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /resolve\n  method: get\n  operationId: resolve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /resolve/proposer\n  method: get\n  operationId: resolve_proposer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gauge\n  method: get\n  operationId: gauge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gauge/ruler\n  method: get\n  operationId: gauge_ruler\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gauge/calibrated\n  method: get\n  operationId: gauge_calibrated\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gauge/strata\n  method: get\n  operationId: gauge_strata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gauge/history\n  method: get\n  operationId: gauge_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gauge/air\n  method: get\n  operationId: gauge_air\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gauge/precip\n  method: get\n  operationId: gauge_precip\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gauge/region\n  method: get\n  operationId: gauge_region\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gauge/taiwan-region\n  method: get\n  operationId: gauge_taiwan_region\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gauge/japan-region\n  method: get\n  operationId: gauge_japan_region\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gauge/agri-region\n  method: get\n  operationId: gauge_agri_region\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gauge/grid-region\n  method: get\n  operationId: gauge_grid_region\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /gauge/filing-company\n  method: get\n  operationId: gauge_filing_company\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gauge/wildfire-region\n  method: get\n  operationId: gauge_wildfire_region\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gauge/nas-region\n  method: get\n  operationId: gauge_nas_region\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gauge/border-wait-region\n  method: get\n  operationId: gauge_border_wait_region\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gauge/earthquake-region\n  method: get\n  operationId:\
  \ gauge_earthquake_region\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gauge/drug-shortage-region\n  method: get\n  operationId: gauge_drug_shortage_region\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gauge/drug-detail-region\n  method: get\n  operationId: gauge_drug_detail_region\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gauge/grid-reliability-region\n  method: get\n  operationId: gauge_grid_reliability_region\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gauge/severe-convection-region\n  method: get\n  operationId: gauge_severe_convection_region\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gauge/hurricane-region\n  method: get\n  operationId: gauge_hurricane_region\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gauge/drought-region\n  method: get\n  operationId: gauge_drought_region\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gauge/census\n  method: get\n  operationId: gauge_census\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gauge/macro-reconcile-full\n  method: get\n  operationId: gauge_macro_reconcile_full\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gauge/history-series\n  method: get\n  operationId: gauge_history_series\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gauge/triangle\n  method: get\n  operationId: gauge_triangle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pay/tier2\n  method: get\n  operationId: pay_tier2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pay/tier3\n  method: get\n  operationId: pay_tier3\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/truthbear-co/agentic-access/truthbear-co-agentic-access.yml
summary_line: 38 operations
tags:
- Verifiable Data
- Reports
- One-time Purchase
- Data Service
---
