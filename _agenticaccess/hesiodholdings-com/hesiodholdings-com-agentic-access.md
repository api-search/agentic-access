---
acting_count: 0
action_class_counts:
  connected: 15
api_specs:
- filename: hesiodholdings-com-compliance-api-openapi.yml
  format: yaml
  label: Hesiod Holdings Compliance API
  slug: hesiodholdings-com-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hesiodholdings-com/openapi/hesiodholdings-com-compliance-api-openapi.yml
- filename: hesiodholdings-com-coverage-api-openapi.yml
  format: yaml
  label: Hesiod Holdings Coverage API
  slug: hesiodholdings-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hesiodholdings-com/openapi/hesiodholdings-com-coverage-api-openapi.yml
- filename: hesiodholdings-com-datasets-api-openapi.yml
  format: yaml
  label: Hesiod Holdings Datasets API
  slug: hesiodholdings-com-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hesiodholdings-com/openapi/hesiodholdings-com-datasets-api-openapi.yml
- filename: hesiodholdings-com-documents-api-openapi.yml
  format: yaml
  label: Hesiod Holdings Documents API
  slug: hesiodholdings-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hesiodholdings-com/openapi/hesiodholdings-com-documents-api-openapi.yml
- filename: hesiodholdings-com-dot-bids-api-openapi.yml
  format: yaml
  label: Hesiod Holdings Dot Bids API
  slug: hesiodholdings-com-dot-bids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hesiodholdings-com/openapi/hesiodholdings-com-dot-bids-api-openapi.yml
- filename: hesiodholdings-com-dot-prices-api-openapi.yml
  format: yaml
  label: Hesiod Holdings Dot Prices API
  slug: hesiodholdings-com-dot-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hesiodholdings-com/openapi/hesiodholdings-com-dot-prices-api-openapi.yml
- filename: hesiodholdings-com-keys-api-openapi.yml
  format: yaml
  label: Hesiod Holdings Keys API
  slug: hesiodholdings-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hesiodholdings-com/openapi/hesiodholdings-com-keys-api-openapi.yml
- filename: hesiodholdings-com-lookup-api-openapi.yml
  format: yaml
  label: Hesiod Holdings Lookup API
  slug: hesiodholdings-com-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hesiodholdings-com/openapi/hesiodholdings-com-lookup-api-openapi.yml
- filename: hesiodholdings-com-nearby-api-openapi.yml
  format: yaml
  label: Hesiod Holdings Nearby API
  slug: hesiodholdings-com-nearby-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hesiodholdings-com/openapi/hesiodholdings-com-nearby-api-openapi.yml
- filename: hesiodholdings-com-search-api-openapi.yml
  format: yaml
  label: Hesiod Holdings Search API
  slug: hesiodholdings-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hesiodholdings-com/openapi/hesiodholdings-com-search-api-openapi.yml
- filename: hesiodholdings-com-series-api-openapi.yml
  format: yaml
  label: Hesiod Holdings Series API
  slug: hesiodholdings-com-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hesiodholdings-com/openapi/hesiodholdings-com-series-api-openapi.yml
- filename: hesiodholdings-com-summary-api-openapi.yml
  format: yaml
  label: Hesiod Holdings Summary API
  slug: hesiodholdings-com-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hesiodholdings-com/openapi/hesiodholdings-com-summary-api-openapi.yml
consequence_counts:
  read: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Hesiod Holdings Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'Hesiod Holdings exposes 15 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hesiod Holdings
provider_slug: hesiodholdings-com
slug: hesiodholdings-com-agentic-access
source_filename: hesiodholdings-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-29'\nmethod: generated\nsource: openapi/hesiodholdings-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 15\n  by_consequence:\n    read: 15\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/keys\n  method: post\n  operationId: createKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datasets\n  method: get\n  operationId: listDatasets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datasets/{dataset}\n  method: get\n  operationId: getDataset\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datasets/{dataset}/records\n  method: get\n  operationId: searchRecords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datasets/{dataset}/records/{id}\n  method: get\n  operationId: getRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search\n  method: get\n  operationId: searchNames\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/nearby\n  method: get\n  operationId: findNearby\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/dot-prices\n  method: get\n  operationId: dotPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dot-bids\n  method: get\n  operationId: dotBids\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lookup\n  method: get\n  operationId: lookUp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/summary\n  method: get\n  operationId: summarize\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/compliance\n  method: get\n  operationId: compliance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/documents\n  method: get\n  operationId: searchDocuments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/series\n  method: get\n  operationId: series\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/coverage\n  method: get\n  operationId: coverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/hesiodholdings-com/agentic-access/hesiodholdings-com-agentic-access.yml
summary_line: 15 operations
tags:
- AI
- Construction
- Engineering
- Infrastructure
- Data
---
