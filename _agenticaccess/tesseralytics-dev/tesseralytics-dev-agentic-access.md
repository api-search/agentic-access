---
acting_count: 0
action_class_counts:
  connected: 7
api_specs:
- filename: tesseralytics-dev-catalog-api-openapi.yml
  format: yaml
  label: Tessera Analytics Catalog API
  slug: tesseralytics-dev-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tesseralytics-dev/openapi/tesseralytics-dev-catalog-api-openapi.yml
- filename: tesseralytics-dev-datasets-api-openapi.yml
  format: yaml
  label: Tessera Analytics Datasets API
  slug: tesseralytics-dev-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tesseralytics-dev/openapi/tesseralytics-dev-datasets-api-openapi.yml
consequence_counts:
  read: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Tessera Analytics Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Tessera Analytics exposes 7 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tessera Analytics
provider_slug: tesseralytics-dev
slug: tesseralytics-dev-agentic-access
source_filename: tesseralytics-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/tesseralytics-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 7\n  by_consequence:\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/bundles\n  method: get\n  operationId: bundle_catalogue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog\n  method: get\n  operationId: catalog_index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog/{asset}\n  method: get\n  operationId: catalog_dataset\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datasets\n  method: get\n  operationId: list_datasets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datasets/{asset}\n  method: get\n  operationId: list_partitions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datasets/{asset}/{coin}/{month}/download\n  method: get\n  operationId: download_url\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datasets/{asset}/{month}/download\n  method: get\n  operationId: download_url_coinless\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tesseralytics-dev/agentic-access/tesseralytics-dev-agentic-access.yml
summary_line: 7 operations
tags:
- Company
- Data
- Finance
- Cryptocurrency
- Analytics
---
