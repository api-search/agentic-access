---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 11
api_specs:
- filename: arstdata-com-catalog-api-openapi.yml
  format: yaml
  label: ARST Data Catalog API
  slug: arstdata-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arstdata-com/openapi/arstdata-com-catalog-api-openapi.yml
- filename: arstdata-com-certificates-api-openapi.yml
  format: yaml
  label: ARST Data Certificates API
  slug: arstdata-com-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arstdata-com/openapi/arstdata-com-certificates-api-openapi.yml
- filename: arstdata-com-meta-api-openapi.yml
  format: yaml
  label: ARST Data Meta API
  slug: arstdata-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arstdata-com/openapi/arstdata-com-meta-api-openapi.yml
- filename: arstdata-com-valuation-api-openapi.yml
  format: yaml
  label: ARST Data Valuation API
  slug: arstdata-com-valuation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arstdata-com/openapi/arstdata-com-valuation-api-openapi.yml
consequence_counts:
  read: 11
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ARST Data Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 18
overview: 'ARST Data exposes 18 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ARST Data
provider_slug: arstdata-com
slug: arstdata-com-agentic-access
source_filename: arstdata-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: generated\nsource: openapi/arstdata-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    connected: 11\n    acting: 7\n  by_consequence:\n    read: 11\n    write: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/health\n  method: get\n  operationId: get_health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/countries\n  method: get\n  operationId: get_countries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/valuation\n  method:\
  \ post\n  operationId: post_valuation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/batch\n  method: post\n  operationId: post_batch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/batch/async\n  method: post\n  operationId: post_batch_async\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/v1/batch/async/{job_id}\n  method: get\n  operationId: get_batch_async_job_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/comparable\n  method: post\n  operationId: post_comparable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/buyback\n  method: post\n  operationId: post_buyback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/lease-check\n  method: post\n  operationId:\
  \ post_lease_check\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/pdf\n  method: post\n  operationId: post_pdf\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/certificates/{code}\n  method: get\n  operationId: get_certificates_code\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/certificates/{code}/pdf\n  method: get\n  operationId: get_certificates_code_pdf\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pvpr\n  method: get\n  operationId: get_pvpr\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/catalog/brands\n  method: get\n  operationId: get_catalog_brands\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/catalog/models\n  method: get\n  operationId: get_catalog_models\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/catalog/versions\n  method: get\n  operationId: get_catalog_versions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v1/market-index\n  method: get\n  operationId: get_market_index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/usage\n  method: get\n  operationId: get_usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/arstdata-com/agentic-access/arstdata-com-agentic-access.yml
summary_line: 18 operations · 7 acting
tags:
- Company
- Automotive
- Valuation
- Data
---
