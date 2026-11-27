---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 15
api_specs:
- filename: formulasignal-com-category-api-openapi.yml
  format: yaml
  label: FormulaSignal Category API
  slug: formulasignal-com-category-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formulasignal-com/openapi/formulasignal-com-category-api-openapi.yml
- filename: formulasignal-com-context-api-openapi.yml
  format: yaml
  label: FormulaSignal Context API
  slug: formulasignal-com-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formulasignal-com/openapi/formulasignal-com-context-api-openapi.yml
- filename: formulasignal-com-ledger-api-openapi.yml
  format: yaml
  label: FormulaSignal Ledger API
  slug: formulasignal-com-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formulasignal-com/openapi/formulasignal-com-ledger-api-openapi.yml
- filename: formulasignal-com-meta-api-openapi.yml
  format: yaml
  label: FormulaSignal Meta API
  slug: formulasignal-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formulasignal-com/openapi/formulasignal-com-meta-api-openapi.yml
- filename: formulasignal-com-products-api-openapi.yml
  format: yaml
  label: FormulaSignal Products API
  slug: formulasignal-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formulasignal-com/openapi/formulasignal-com-products-api-openapi.yml
- filename: formulasignal-com-record-api-openapi.yml
  format: yaml
  label: FormulaSignal Record API
  slug: formulasignal-com-record-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formulasignal-com/openapi/formulasignal-com-record-api-openapi.yml
- filename: formulasignal-com-signals-api-openapi.yml
  format: yaml
  label: FormulaSignal Signals API
  slug: formulasignal-com-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formulasignal-com/openapi/formulasignal-com-signals-api-openapi.yml
- filename: formulasignal-com-watch-api-openapi.yml
  format: yaml
  label: FormulaSignal Watch API
  slug: formulasignal-com-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formulasignal-com/openapi/formulasignal-com-watch-api-openapi.yml
consequence_counts:
  read: 15
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: FormulaSignal Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 19
overview: 'FormulaSignal exposes 19 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FormulaSignal
provider_slug: formulasignal-com
slug: formulasignal-com-agentic-access
source_filename: formulasignal-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-08'\nmethod: generated\nsource: openapi/formulasignal-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 15\n    acting: 4\n  by_consequence:\n    read: 15\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/record/search\n  method: post\n  operationId: search_record\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products/resolve\n\
  \  method: post\n  operationId: resolve_product\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/products/{product_id}\n  method: get\n  operationId: get_product_record\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products/{product_id}/history\n  method: get\n  operationId: get_formula_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/signals/{signal_id}\n  method: get\n  operationId: explain_signal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /api/v1/signals\n  method: get\n  operationId: list_signal_changes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products/compare\n  method: post\n  operationId: compare_products\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/products/{product_id}/serving-economics\n  method: get\n  operationId: get_serving_economics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/research/context\n  method: post\n  operationId: get_research_context\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/regulatory/context\n  method: post\n  operationId: get_regulatory_context\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/category/snapshot\n  method: get\n  operationId: get_category_snapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ledger\n  method: get\n  operationId: list_ledger_editions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ledger/{edition_id}\n  method: get\n  operationId: get_ledger_edition\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /api/v1/watch\n  method: get\n  operationId: list_watched_products\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/watch\n  method: post\n  operationId: watch_product\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/watch/{product_id}\n  method: delete\n  operationId: unwatch_product\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/watch/receipt\n\
  \  method: get\n  operationId: get_watch_receipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/record/version\n  method: get\n  operationId: get_record_version\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/formulasignal-com/agentic-access/formulasignal-com-agentic-access.yml
summary_line: 19 operations · 4 acting
tags:
- Health
- Supplements
- Monitoring
- Consumer App
- Nutrition
---
