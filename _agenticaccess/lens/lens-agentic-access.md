---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 13
api_specs:
- filename: lens-patents-api-openapi.yml
  format: yaml
  label: Lens Patents API
  slug: lens-patents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lens/openapi/lens-patents-api-openapi.yml
- filename: lens-scholarly-api-openapi.yml
  format: yaml
  label: Lens Scholarly API
  slug: lens-scholarly-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lens/openapi/lens-scholarly-api-openapi.yml
- filename: lens-bulk-api-openapi.yml
  format: yaml
  label: Lens Bulk API
  slug: lens-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lens/openapi/lens-bulk-api-openapi.yml
- filename: lens-collections-api-openapi.yml
  format: yaml
  label: Lens Collections API
  slug: lens-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lens/openapi/lens-collections-api-openapi.yml
consequence_counts:
  read: 13
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Lens Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'Lens exposes 15 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Lens
provider_slug: lens
slug: lens-agentic-access
source_filename: lens-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/lens-bulk-api-openapi.yml, openapi/lens-collections-api-openapi.yml, openapi/lens-patents-api-openapi.yml,\n  openapi/lens-scholarly-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 13\n    acting: 2\n  by_consequence:\n    read: 13\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /bulk/scholarly/releases\n  method: get\n  operationId: bulk_get_scholar_releases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bulk/patent/releases\n  method: get\n  operationId: bulk_get_patent_releases\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bulk/scholarly/release\n  method: get\n  operationId: bulk_get_scholar_release\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bulk/patent/release\n  method: get\n  operationId: bulk_get_patent_release\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bulk/download/{downloadAccessKey}\n  method: get\n  operationId: bulk_download_file\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collections/{collection_id}\n  method: post\n  operationId: collections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collections/{collection_id}\n  method: get\n  operationId: collection_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /patent/search\n  method: post\n  operationId: search_patent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /patent/search\n  method: get\n  operationId: search_get_patents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /patent/aggregate\n  method: post\n  operationId: aggregate_patent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schema/patent\n  method: get\n  operationId: schema_patent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scholarly/search\n  method: post\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scholarly/search\n  method: get\n  operationId: search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scholarly/aggregate\n  method: post\n  operationId: aggregate_scholarly\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schema/scholarly\n  method: get\n  operationId: schema_scholarly\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/lens/agentic-access/lens-agentic-access.yml
summary_line: 15 operations · 2 acting
tags:
- Scholarly
- Patents
- Research
- Science
- Open Data
---
