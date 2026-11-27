---
acting_count: 0
action_class_counts:
  connected: 24
api_specs:
- filename: open-factory-com-free-api-openapi.yml
  format: yaml
  label: Open Factory Free API
  slug: open-factory-com-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-factory-com/openapi/open-factory-com-free-api-openapi.yml
- filename: open-factory-com-institutional-api-openapi.yml
  format: yaml
  label: Open Factory Institutional API
  slug: open-factory-com-institutional-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-factory-com/openapi/open-factory-com-institutional-api-openapi.yml
- filename: open-factory-com-pro-api-openapi.yml
  format: yaml
  label: Open Factory Pro API
  slug: open-factory-com-pro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-factory-com/openapi/open-factory-com-pro-api-openapi.yml
consequence_counts:
  read: 24
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Open Factory Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 24
overview: 'Open Factory exposes 24 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Open Factory
provider_slug: open-factory-com
slug: open-factory-com-agentic-access
source_filename: open-factory-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/open-factory-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 24\n  by_action_class:\n    connected: 24\n  by_consequence:\n    read: 24\n  human_in_the_loop_required: 0\noperations:\n- path: /index.json\n  method: get\n  operationId: get_index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: get_openapi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /articles.json\n  method: get\n  operationId: get_articles\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /articles/{slug}.json\n  method: get\n  operationId: get_articles_slug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /models.json\n  method: get\n  operationId: get_models\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /indices.json\n  method: get\n  operationId: get_indices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lead-times.json\n  method: get\n  operationId: get_lead_times\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /price-bands.json\n  method: get\n  operationId: get_price_bands\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tariffs.json\n  method: get\n  operationId: get_tariffs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /large-load.json\n  method: get\n  operationId: get_large_load\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /book-to-bill.json\n  method: get\n  operationId: get_book_to_bill\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scorecard.json\n  method: get\n  operationId: get_scorecard\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /record.json\n  method: get\n  operationId: get_record\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasets.json\n  method: get\n  operationId: get_datasets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools.json\n  method: get\n  operationId: get_tools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tool-data/{tool}.json\n  method: get\n  operationId: get_tool_data_tool\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /roadmaps.json\n  method: get\n  operationId: get_roadmaps\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pro/articles/{slug}.json\n  method: get\n  operationId: get_pro_articles_slug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pro/lead-times/classes.json\n  method: get\n  operationId: get_pro_lead_times_classes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pro/lead-times/history.json\n  method: get\n  operationId: get_pro_lead_times_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pro/price-bands/awards.json\n  method: get\n  operationId: get_pro_price_bands_awards\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pro/book-to-bill/history.json\n  method: get\n  operationId: get_pro_book_to_bill_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pro/large-load/history.json\n  method: get\n  operationId: get_pro_large_load_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pro/mep/components.json\n  method: get\n  operationId: get_pro_mep_components\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/open-factory-com/agentic-access/open-factory-com-agentic-access.yml
summary_line: 24 operations
tags:
- Data
- Research
- Manufacturing
- Data Center
- Equipment
---
