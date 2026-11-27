---
acting_count: 0
action_class_counts:
  connected: 12
api_specs:
- filename: avoindata-prh-fi-all-companies-api-openapi.yml
  format: yaml
  label: PRH Open Data (Finland) All Companies API
  slug: avoindata-prh-fi-all-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoindata-prh-fi/openapi/avoindata-prh-fi-all-companies-api-openapi.yml
- filename: avoindata-prh-fi-all-financial-statements-api-openapi.yml
  format: yaml
  label: PRH Open Data (Finland) All Financial Statements API
  slug: avoindata-prh-fi-all-financial-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoindata-prh-fi/openapi/avoindata-prh-fi-all-financial-statements-api-openapi.yml
- filename: avoindata-prh-fi-all-financials-api-openapi.yml
  format: yaml
  label: PRH Open Data (Finland) All Financials API
  slug: avoindata-prh-fi-all-financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoindata-prh-fi/openapi/avoindata-prh-fi-all-financials-api-openapi.yml
- filename: avoindata-prh-fi-companies-api-openapi.yml
  format: yaml
  label: PRH Open Data (Finland) Companies API
  slug: avoindata-prh-fi-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoindata-prh-fi/openapi/avoindata-prh-fi-companies-api-openapi.yml
- filename: avoindata-prh-fi-description-api-openapi.yml
  format: yaml
  label: PRH Open Data (Finland) Description API
  slug: avoindata-prh-fi-description-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoindata-prh-fi/openapi/avoindata-prh-fi-description-api-openapi.yml
- filename: avoindata-prh-fi-financial-api-openapi.yml
  format: yaml
  label: PRH Open Data (Finland) Financial API
  slug: avoindata-prh-fi-financial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoindata-prh-fi/openapi/avoindata-prh-fi-financial-api-openapi.yml
- filename: avoindata-prh-fi-financials-api-openapi.yml
  format: yaml
  label: PRH Open Data (Finland) Financials API
  slug: avoindata-prh-fi-financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoindata-prh-fi/openapi/avoindata-prh-fi-financials-api-openapi.yml
- filename: avoindata-prh-fi-opendata-registered-notices-api-api-openapi.yml
  format: yaml
  label: PRH Open Data (Finland) Opendata Registered Notices API
  slug: avoindata-prh-fi-opendata-registered-notices-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoindata-prh-fi/openapi/avoindata-prh-fi-opendata-registered-notices-api-api-openapi.yml
- filename: avoindata-prh-fi-post-codes-api-openapi.yml
  format: yaml
  label: PRH Open Data (Finland) Post Codes API
  slug: avoindata-prh-fi-post-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoindata-prh-fi/openapi/avoindata-prh-fi-post-codes-api-openapi.yml
- filename: avoindata-prh-fi-publicnotices-api-openapi.yml
  format: yaml
  label: PRH Open Data (Finland) Publicnotices API
  slug: avoindata-prh-fi-publicnotices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avoindata-prh-fi/openapi/avoindata-prh-fi-publicnotices-api-openapi.yml
consequence_counts:
  read: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PRH Open Data (Finland) Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'PRH Open Data (Finland) exposes 12 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PRH Open Data (Finland)
provider_slug: avoindata-prh-fi
slug: avoindata-prh-fi-agentic-access
source_filename: avoindata-prh-fi-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/avoindata-prh-fi-registerednotices-openapi.yml, openapi/avoindata-prh-fi-xbrl-openapi.yml,\n  openapi/avoindata-prh-fi-ytj-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 12\n  by_consequence:\n    read: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /{businessId}\n  method: get\n  operationId: GetCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: GetCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /publicnotices/{recordYear}/{recordNumber}\n  method: get\n  operationId: GetPublicNotices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /description\n  method: get\n  operationId: GetDescription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /financials\n  method: get\n  operationId: GetFinancials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /all_financials\n  method: get\n  operationId: GetAllFinancials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /all_financial_statements\n  method: get\n  operationId: GetAllFinancialStatements\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /financial\n  method: get\n  operationId: GetFinancial\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies\n  method: get\n  operationId: GetCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /all_companies\n  method: get\n  operationId: GetAllCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /description\n  method: get\n  operationId: GetDescription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /post_codes\n  method: get\n  operationId: GetPostCodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/avoindata-prh-fi/agentic-access/avoindata-prh-fi-agentic-access.yml
summary_line: 12 operations
tags:
- Company
- Government
- Finland
- Business Registry
- Open Data
- Financial Statements
- XBRL
---
