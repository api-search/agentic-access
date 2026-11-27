---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 18
api_specs:
- filename: norric-io-health-api-openapi.yml
  format: yaml
  label: Norric Health API
  slug: norric-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/norric-io/openapi/norric-io-health-api-openapi.yml
- filename: norric-io-intelligence-rest-api-openapi.yml
  format: yaml
  label: Norric Intelligence REST API
  slug: norric-io-intelligence-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/norric-io/openapi/norric-io-intelligence-rest-api-openapi.yml
- filename: norric-io-mcp-api-openapi.yml
  format: yaml
  label: Norric MCP API
  slug: norric-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/norric-io/openapi/norric-io-mcp-api-openapi.yml
- filename: norric-io-paid-danish-company-intelligence-api-openapi.yml
  format: yaml
  label: Norric Paid Danish company intelligence API
  slug: norric-io-paid-danish-company-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/norric-io/openapi/norric-io-paid-danish-company-intelligence-api-openapi.yml
- filename: norric-io-paid-estonian-company-intelligence-api-openapi.yml
  format: yaml
  label: Norric Paid Estonian company intelligence API
  slug: norric-io-paid-estonian-company-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/norric-io/openapi/norric-io-paid-estonian-company-intelligence-api-openapi.yml
- filename: norric-io-paid-finnish-company-intelligence-api-openapi.yml
  format: yaml
  label: Norric Paid Finnish company intelligence API
  slug: norric-io-paid-finnish-company-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/norric-io/openapi/norric-io-paid-finnish-company-intelligence-api-openapi.yml
- filename: norric-io-paid-french-company-intelligence-api-openapi.yml
  format: yaml
  label: Norric Paid French company intelligence API
  slug: norric-io-paid-french-company-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/norric-io/openapi/norric-io-paid-french-company-intelligence-api-openapi.yml
- filename: norric-io-paid-norwegian-company-intelligence-api-openapi.yml
  format: yaml
  label: Norric Paid Norwegian company intelligence API
  slug: norric-io-paid-norwegian-company-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/norric-io/openapi/norric-io-paid-norwegian-company-intelligence-api-openapi.yml
- filename: norric-io-paid-swedish-company-intelligence-api-openapi.yml
  format: yaml
  label: Norric Paid Swedish company intelligence API
  slug: norric-io-paid-swedish-company-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/norric-io/openapi/norric-io-paid-swedish-company-intelligence-api-openapi.yml
- filename: norric-io-service-api-openapi.yml
  format: yaml
  label: Norric Service API
  slug: norric-io-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/norric-io/openapi/norric-io-service-api-openapi.yml
consequence_counts:
  physical: 1
  read: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Norric Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /mcp
operation_count: 19
overview: 'Norric exposes 19 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Norric
provider_slug: norric-io
slug: norric-io-agentic-access
source_filename: norric-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/norric-io-mcp-openapi.json, openapi/norric-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 18\n    acting: 1\n  by_consequence:\n    read: 18\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/company/score\n  method: get\n  operationId: kreditvakt_score_company_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /x402/company/verify\n  method: get\n  operationId: swedish_company_verify_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/company/changes\n  method: get\n  operationId: swedish_company_changes_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/dk/company/verify\n  method: get\n  operationId: danish_company_verify_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/dk/company/changes\n  method: get\n  operationId: danish_company_changes_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/no/company/verify\n  method: get\n  operationId:\
  \ norwegian_company_verify_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/no/company/changes\n  method: get\n  operationId: norwegian_company_changes_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/fi/company/verify\n  method: get\n  operationId: finnish_company_verify_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/fi/company/changes\n  method: get\n  operationId: finnish_company_changes_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/ee/company/verify\n  method: get\n  operationId: estonian_company_verify_v1\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/ee/company/changes\n  method: get\n  operationId: estonian_company_changes_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/fr/company/verify\n  method: get\n  operationId: french_company_verify_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/fr/company/changes\n  method: get\n  operationId: french_company_changes_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: postMcpRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/score/{orgnr}\n  method: get\n  operationId: getCompanyScore\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search\n  method: get\n  operationId: searchCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/contagion-map/{orgnr}\n  method: get\n  operationId: getContagionMap\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/norric-io/agentic-access/norric-io-agentic-access.yml
summary_line: 19 operations · 1 acting
tags:
- Company
- Data
- EU
- Artificial Intelligence
- Registers
---
