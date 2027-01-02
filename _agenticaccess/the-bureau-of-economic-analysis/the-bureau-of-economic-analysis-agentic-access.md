---
acting_count: 0
action_class_counts:
  connected: 10
api_specs:
- filename: the-bureau-of-economic-analysis-industry-api-openapi.yml
  format: yaml
  label: The Bureau of Economic Analysis Industry API
  slug: the-bureau-of-economic-analysis-industry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bureau-of-economic-analysis/openapi/the-bureau-of-economic-analysis-industry-api-openapi.yml
- filename: the-bureau-of-economic-analysis-international-api-openapi.yml
  format: yaml
  label: The Bureau of Economic Analysis International API
  slug: the-bureau-of-economic-analysis-international-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bureau-of-economic-analysis/openapi/the-bureau-of-economic-analysis-international-api-openapi.yml
- filename: the-bureau-of-economic-analysis-metadata-api-openapi.yml
  format: yaml
  label: The Bureau of Economic Analysis Metadata API
  slug: the-bureau-of-economic-analysis-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bureau-of-economic-analysis/openapi/the-bureau-of-economic-analysis-metadata-api-openapi.yml
- filename: the-bureau-of-economic-analysis-national-accounts-api-openapi.yml
  format: yaml
  label: The Bureau of Economic Analysis National Accounts API
  slug: the-bureau-of-economic-analysis-national-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bureau-of-economic-analysis/openapi/the-bureau-of-economic-analysis-national-accounts-api-openapi.yml
- filename: the-bureau-of-economic-analysis-regional-api-openapi.yml
  format: yaml
  label: The Bureau of Economic Analysis Regional API
  slug: the-bureau-of-economic-analysis-regional-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bureau-of-economic-analysis/openapi/the-bureau-of-economic-analysis-regional-api-openapi.yml
- filename: the-bureau-of-economic-analysis-getdata-api-openapi.yml
  format: yaml
  label: The Bureau of Economic Analysis Get Data API
  slug: the-bureau-of-economic-analysis-getdata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bureau-of-economic-analysis/openapi/the-bureau-of-economic-analysis-getdata-api-openapi.yml
- filename: the-bureau-of-economic-analysis-getdatasetlist-api-openapi.yml
  format: yaml
  label: The Bureau of Economic Analysis Get Dataset List API
  slug: the-bureau-of-economic-analysis-getdatasetlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bureau-of-economic-analysis/openapi/the-bureau-of-economic-analysis-getdatasetlist-api-openapi.yml
- filename: the-bureau-of-economic-analysis-getparameterlist-api-openapi.yml
  format: yaml
  label: The Bureau of Economic Analysis Get Parameter List API
  slug: the-bureau-of-economic-analysis-getparameterlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bureau-of-economic-analysis/openapi/the-bureau-of-economic-analysis-getparameterlist-api-openapi.yml
- filename: the-bureau-of-economic-analysis-getparametervalues-api-openapi.yml
  format: yaml
  label: The Bureau of Economic Analysis Get Parameter Values API
  slug: the-bureau-of-economic-analysis-getparametervalues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bureau-of-economic-analysis/openapi/the-bureau-of-economic-analysis-getparametervalues-api-openapi.yml
- filename: the-bureau-of-economic-analysis-getparametervaluesfiltered-api-openapi.yml
  format: yaml
  label: The Bureau of Economic Analysis Get Parameter Values Filtered API
  slug: the-bureau-of-economic-analysis-getparametervaluesfiltered-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-bureau-of-economic-analysis/openapi/the-bureau-of-economic-analysis-getparametervaluesfiltered-api-openapi.yml
consequence_counts:
  read: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: The Bureau of Economic Analysis Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'The Bureau of Economic Analysis exposes 10 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: The Bureau of Economic Analysis
provider_slug: the-bureau-of-economic-analysis
slug: the-bureau-of-economic-analysis-agentic-access
source_filename: the-bureau-of-economic-analysis-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/the-bureau-of-economic-analysis-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 10\n  by_consequence:\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: getDatasetList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /parameters\n  method: get\n  operationId: getParameterList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /parameter-values\n  method: get\n  operationId: getParameterValues\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /nipa-data\n  method: get\n  operationId: getNIPAData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /regional-data\n  method: get\n  operationId: getRegionalData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gdp-by-industry-data\n  method: get\n  operationId: getGDPByIndustryData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ita-data\n  method: get\n  operationId: getITAData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /fixed-assets-data\n  method: get\n  operationId: getFixedAssetsData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /input-output-data\n  method: get\n  operationId: getInputOutputData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mne-data\n  method: get\n  operationId: getMNEData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/the-bureau-of-economic-analysis/agentic-access/the-bureau-of-economic-analysis-agentic-access.yml
summary_line: 10 operations
tags:
- Economics
- Federal Government
- GDP
- National Accounts
- Open Data
- Statistics
---
