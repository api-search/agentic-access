---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 5
api_specs:
- filename: open-plant-data-company-internal-data-api-openapi.yml
  format: yaml
  label: Open Plant Data Company internal data API
  slug: open-plant-data-company-internal-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-plant-data/openapi/open-plant-data-company-internal-data-api-openapi.yml
- filename: open-plant-data-lists-api-openapi.yml
  format: yaml
  label: Open Plant Data Lists API
  slug: open-plant-data-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-plant-data/openapi/open-plant-data-lists-api-openapi.yml
- filename: open-plant-data-plants-api-openapi.yml
  format: yaml
  label: Open Plant Data Plants API
  slug: open-plant-data-plants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-plant-data/openapi/open-plant-data-plants-api-openapi.yml
- filename: open-plant-data-pos-exports-api-openapi.yml
  format: yaml
  label: Open Plant Data POS Exports API
  slug: open-plant-data-pos-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-plant-data/openapi/open-plant-data-pos-exports-api-openapi.yml
- filename: open-plant-data-pos-templates-api-openapi.yml
  format: yaml
  label: Open Plant Data POS Templates API
  slug: open-plant-data-pos-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-plant-data/openapi/open-plant-data-pos-templates-api-openapi.yml
- filename: open-plant-data-wishlist-api-openapi.yml
  format: yaml
  label: Open Plant Data Wishlist API
  slug: open-plant-data-wishlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-plant-data/openapi/open-plant-data-wishlist-api-openapi.yml
consequence_counts:
  read: 5
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Open Plant Data Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Open Plant Data exposes 9 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Open Plant Data
provider_slug: open-plant-data
slug: open-plant-data-agentic-access
source_filename: open-plant-data-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: generated\nsource: openapi/open-plant-data-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    acting: 4\n    connected: 5\n  by_consequence:\n    write: 4\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/plants/internal-data/batch\n  method: post\n  operationId: batchCompanyInternalData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/companies-lists\n  method: get\n  operationId: 623cb9054eeb8fe42be2fcce6e5f5740\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/plants\n  method: get\n  operationId: 2f8c037036e3a7214fbd07cc014c2e12\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/plants/{id}\n  method: get\n  operationId: 0ae7faa4162fa57f54a5a067e163a80d\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/plants/match\n  method: post\n  operationId: 6ed467a9344b6bf72f762adf7b6cd2a9\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/pos/export-batches\n\
  \  method: post\n  operationId: aeabb27452fbd315af1c89130257be8c\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/pos/export-batches/{jobId}\n  method: get\n  operationId: 895b952982a2eea1e25cedd5927f8134\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pos/templates\n  method: get\n  operationId: 8de8035fd004e3e8e73700c48c5205ee\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/wishlist\n  method: post\n  operationId: 4d737863e1e2109ef861ed056c61ac2b\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/open-plant-data/agentic-access/open-plant-data-agentic-access.yml
summary_line: 9 operations · 4 acting
tags:
- Company
- Horticulture
- Plant Data
- E-Commerce
---
