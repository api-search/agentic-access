---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: politecnico-di-milano-catalog-api-openapi.yml
  format: yaml
  label: Politecnico di Milano Catalog API
  slug: politecnico-di-milano-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/politecnico-di-milano/openapi/politecnico-di-milano-catalog-api-openapi.yml
- filename: politecnico-di-milano-distributions-api-openapi.yml
  format: yaml
  label: Politecnico di Milano Distributions API
  slug: politecnico-di-milano-distributions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/politecnico-di-milano/openapi/politecnico-di-milano-distributions-api-openapi.yml
- filename: politecnico-di-milano-federation-api-openapi.yml
  format: yaml
  label: Politecnico di Milano Federation API
  slug: politecnico-di-milano-federation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/politecnico-di-milano/openapi/politecnico-di-milano-federation-api-openapi.yml
- filename: politecnico-di-milano-harvesting-api-openapi.yml
  format: yaml
  label: Politecnico di Milano Harvesting API
  slug: politecnico-di-milano-harvesting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/politecnico-di-milano/openapi/politecnico-di-milano-harvesting-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Politecnico di Milano Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Politecnico di Milano exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Politecnico di Milano
provider_slug: politecnico-di-milano
slug: politecnico-di-milano-agentic-access
source_filename: politecnico-di-milano-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: generated\nsource: openapi/politecnico-di-milano-catalog-api-openapi.yml, openapi/politecnico-di-milano-distributions-api-openapi.yml,\n  openapi/politecnico-di-milano-federation-api-openapi.yml, openapi/politecnico-di-milano-harvesting-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /opendata_polimi.ttl\n  method: get\n  operationId: getCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataset/{dataset}/\n  method: get\n  operationId: getDatasetPage\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /distribution/{dataset}/json/{dataset}.json\n  method: get\n  operationId: getJsonDistribution\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /distribution/{dataset}/csv/{dataset}.csv\n  method: get\n  operationId: getCsvDistribution\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /idp/shibboleth\n  method: get\n  operationId: getIdpMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oai/request\n  method: get\n  operationId: oaiRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/politecnico-di-milano/agentic-access/politecnico-di-milano-agentic-access.yml
summary_line: 6 operations
tags:
- Education
- Higher Education
- University
- Technical University
- Research
- Open Data
- Research Repository
- Course Catalog
- Identity Federation
- OAI-PMH
- Shibboleth
- DCAT
- Italy
- Europe
---
