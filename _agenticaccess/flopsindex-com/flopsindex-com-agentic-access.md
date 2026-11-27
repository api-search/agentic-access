---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 12
api_specs:
- filename: flopsindex-com-catalog-api-openapi.yml
  format: yaml
  label: FLOPS Catalog API
  slug: flopsindex-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flopsindex-com/openapi/flopsindex-com-catalog-api-openapi.yml
- filename: flopsindex-com-contributor-api-openapi.yml
  format: yaml
  label: FLOPS Contributor API
  slug: flopsindex-com-contributor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flopsindex-com/openapi/flopsindex-com-contributor-api-openapi.yml
- filename: flopsindex-com-health-api-openapi.yml
  format: yaml
  label: FLOPS Health API
  slug: flopsindex-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flopsindex-com/openapi/flopsindex-com-health-api-openapi.yml
- filename: flopsindex-com-healthz-api-openapi.yml
  format: yaml
  label: FLOPS Healthz API
  slug: flopsindex-com-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flopsindex-com/openapi/flopsindex-com-healthz-api-openapi.yml
- filename: flopsindex-com-metrics-api-openapi.yml
  format: yaml
  label: FLOPS Metrics API
  slug: flopsindex-com-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flopsindex-com/openapi/flopsindex-com-metrics-api-openapi.yml
- filename: flopsindex-com-public-api-openapi.yml
  format: yaml
  label: FLOPS Public API
  slug: flopsindex-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flopsindex-com/openapi/flopsindex-com-public-api-openapi.yml
- filename: flopsindex-com-readyz-api-openapi.yml
  format: yaml
  label: FLOPS Readyz API
  slug: flopsindex-com-readyz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flopsindex-com/openapi/flopsindex-com-readyz-api-openapi.yml
- filename: flopsindex-com-sla-api-openapi.yml
  format: yaml
  label: FLOPS Sla API
  slug: flopsindex-com-sla-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flopsindex-com/openapi/flopsindex-com-sla-api-openapi.yml
- filename: flopsindex-com-submit-api-openapi.yml
  format: yaml
  label: FLOPS Submit API
  slug: flopsindex-com-submit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flopsindex-com/openapi/flopsindex-com-submit-api-openapi.yml
- filename: flopsindex-com-verify-api-openapi.yml
  format: yaml
  label: FLOPS Verify API
  slug: flopsindex-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flopsindex-com/openapi/flopsindex-com-verify-api-openapi.yml
consequence_counts:
  read: 12
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: FLOPS Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 23
overview: 'FLOPS exposes 23 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 11 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FLOPS
provider_slug: flopsindex-com
slug: flopsindex-com-agentic-access
source_filename: flopsindex-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-08'\nmethod: generated\nsource: openapi/flopsindex-com-app-openapi.json, openapi/flopsindex-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 12\n    acting: 11\n  by_consequence:\n    read: 12\n    write: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /healthz\n  method: get\n  operationId: healthz_healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /readyz\n  method: get\n  operationId: readyz_readyz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/price/{slug}\n  method: get\n  operationId: public_price_v1_price__slug__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/price/{slug}.txt\n  method: get\n  operationId: public_price_txt_v1_price__slug__txt_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search\n  method: get\n  operationId: public_search_v1_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verify\n  method: get\n  operationId: verify_index_value_v1_verify_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/catalog/public\n  method: get\n  operationId:\
  \ catalog_public_route_v2_catalog_public_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sla\n  method: get\n  operationId: sla_html_sla_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /healthz\n  method: get\n  operationId: healthz_healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/contributor/status\n  method: get\n  operationId: contributor_status_v2_contributor_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/health\n  method: get\n  operationId: health_v2_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metrics\n  method: get\n  operationId: metrics_metrics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/submit/fleet\n  method: post\n  operationId: submit_fleet_v2_submit_fleet_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/submit/cpu/fleet\n  method: post\n  operationId: submit_cpu_fleet_v2_submit_cpu_fleet_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v2/submit/cpu-contract\n  method: post\n  operationId: submit_cpu_contract_v2_submit_cpu_contract_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/submit/lender\n  method: post\n  operationId: submit_lender_v2_submit_lender_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/submit/smpi\n  method: post\n  operationId: submit_smpi_v2_submit_smpi_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/submit/clri\n  method: post\n  operationId: submit_clri_v2_submit_clri_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/submit/correct\n  method: post\n  operationId: submit_correct_v2_submit_correct_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/submit/validate\n  method: post\n  operationId: submit_validate_v2_submit_validate_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/submit/sei\n  method: post\n  operationId: submit_sei_v2_submit_sei_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/submit/facility\n  method: post\n  operationId: submit_facility_v2_submit_facility_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n \
  \   audit: required\n- path: /v2/submit/facility/event\n  method: post\n  operationId: submit_facility_event_v2_submit_facility_event_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/flopsindex-com/agentic-access/flopsindex-com-agentic-access.yml
summary_line: 23 operations · 11 acting
tags:
- GPU
- Pricing
- Artificial Intelligence
- Compute
- Index
---
