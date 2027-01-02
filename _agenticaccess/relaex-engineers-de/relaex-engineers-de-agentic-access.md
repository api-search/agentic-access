---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 5
api_specs:
- filename: relaex-engineers-de-datasheet-api-openapi.yml
  format: yaml
  label: ReLaEx – Engineers Datasheet API
  slug: relaex-engineers-de-datasheet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaex-engineers-de/openapi/relaex-engineers-de-datasheet-api-openapi.yml
- filename: relaex-engineers-de-documents-api-openapi.yml
  format: yaml
  label: ReLaEx – Engineers Documents API
  slug: relaex-engineers-de-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaex-engineers-de/openapi/relaex-engineers-de-documents-api-openapi.yml
- filename: relaex-engineers-de-merchant-api-openapi.yml
  format: yaml
  label: ReLaEx – Engineers Merchant API
  slug: relaex-engineers-de-merchant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaex-engineers-de/openapi/relaex-engineers-de-merchant-api-openapi.yml
- filename: relaex-engineers-de-meta-api-openapi.yml
  format: yaml
  label: ReLaEx – Engineers Meta API
  slug: relaex-engineers-de-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaex-engineers-de/openapi/relaex-engineers-de-meta-api-openapi.yml
- filename: relaex-engineers-de-schema-api-openapi.yml
  format: yaml
  label: ReLaEx – Engineers Schema API
  slug: relaex-engineers-de-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaex-engineers-de/openapi/relaex-engineers-de-schema-api-openapi.yml
- filename: relaex-engineers-de-supplier-api-openapi.yml
  format: yaml
  label: ReLaEx – Engineers Supplier API
  slug: relaex-engineers-de-supplier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaex-engineers-de/openapi/relaex-engineers-de-supplier-api-openapi.yml
- filename: relaex-engineers-de-tables-api-openapi.yml
  format: yaml
  label: ReLaEx – Engineers Tables API
  slug: relaex-engineers-de-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaex-engineers-de/openapi/relaex-engineers-de-tables-api-openapi.yml
- filename: relaex-engineers-de-usage-api-openapi.yml
  format: yaml
  label: ReLaEx – Engineers Usage API
  slug: relaex-engineers-de-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaex-engineers-de/openapi/relaex-engineers-de-usage-api-openapi.yml
consequence_counts:
  read: 5
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ReLaEx – Engineers Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'ReLaEx – Engineers exposes 12 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ReLaEx – Engineers
provider_slug: relaex-engineers-de
slug: relaex-engineers-de-agentic-access
source_filename: relaex-engineers-de-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/relaex-engineers-de-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    acting: 7\n    connected: 5\n  by_consequence:\n    write: 7\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/documents/tables\n  method: post\n  operationId: documents_tables_v1_documents_tables_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/merchant/validate\n  method: post\n  operationId: merchant_validate_v1_merchant_validate_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/schema/normalize\n  method: post\n  operationId: schema_normalize_v1_schema_normalize_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tables/diff\n  method: post\n  operationId: table_diff_v1_tables_diff_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/datasheet/compare\n  method: post\n  operationId: datasheet_compare_v1_datasheet_compare_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/datasheet/changes\n  method: post\n  operationId: datasheet_changes_route_v1_datasheet_changes_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage/me\n  method: get\n  operationId: usage_me_v1_usage_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/usage/stats\n  method: get\n  operationId: usage_stats_v1_usage_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage/audience\n  method: get\n  operationId: usage_audience_v1_usage_audience_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/schemas/{name}\n  method: get\n  operationId: schema_v1_schemas__name__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/supplier/compare\n  method: post\n  operationId:\
  \ supplier_compare_v1_supplier_compare_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/relaex-engineers-de/agentic-access/relaex-engineers-de-agentic-access.yml
summary_line: 12 operations · 7 acting
tags:
- Engineering
- PCB
- Design
- Retrofit
- EU
- Company
---
