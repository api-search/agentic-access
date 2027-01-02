---
acting_count: 0
action_class_counts:
  connected: 10
api_specs:
- filename: isbn-io-barcode-api-openapi.yml
  format: yaml
  label: isbn.io Barcode API
  slug: isbn-io-barcode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isbn-io/openapi/isbn-io-barcode-api-openapi.yml
- filename: isbn-io-citations-api-openapi.yml
  format: yaml
  label: isbn.io Citations API
  slug: isbn-io-citations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isbn-io/openapi/isbn-io-citations-api-openapi.yml
- filename: isbn-io-downloads-api-openapi.yml
  format: yaml
  label: isbn.io Downloads API
  slug: isbn-io-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isbn-io/openapi/isbn-io-downloads-api-openapi.yml
- filename: isbn-io-records-api-openapi.yml
  format: yaml
  label: isbn.io Records API
  slug: isbn-io-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isbn-io/openapi/isbn-io-records-api-openapi.yml
- filename: isbn-io-search-api-openapi.yml
  format: yaml
  label: isbn.io Search API
  slug: isbn-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isbn-io/openapi/isbn-io-search-api-openapi.yml
consequence_counts:
  read: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: isbn.io Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'isbn.io exposes 10 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: isbn.io
provider_slug: isbn-io
slug: isbn-io-agentic-access
source_filename: isbn-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/isbn-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 10\n  by_consequence:\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /{isbn13}.json\n  method: get\n  operationId: getRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lookup\n  method: get\n  operationId: lookupRecords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search.json\n  method: get\n  operationId: searchBooks\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{isbn13}.bib\n  method: get\n  operationId: getBibTeX\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{isbn13}.ris\n  method: get\n  operationId: getRIS\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{isbn13}.csl.json\n  method: get\n  operationId: getCSLJSON\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{isbn13}.svg\n  method: get\n  operationId: getBarcode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataset.sqlite3.gz\n\
  \  method: get\n  operationId: downloadSQLite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataset.jsonl.gz\n  method: get\n  operationId: downloadJSONLines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /downloads/{file}\n  method: get\n  operationId: downloadFileMoved\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/isbn-io/agentic-access/isbn-io-agentic-access.yml
summary_line: 10 operations
tags:
- Books
- ISBN
- Bibliographic Data
- Library
- Metadata
- Open Data
- Citations
- MCP
---
