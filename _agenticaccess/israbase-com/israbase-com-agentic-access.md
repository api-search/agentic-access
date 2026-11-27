---
acting_count: 0
action_class_counts:
  connected: 10
api_specs:
- filename: israbase-com-companies-api-openapi.yml
  format: yaml
  label: IsraBase Companies API
  slug: israbase-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/israbase-com/openapi/israbase-com-companies-api-openapi.yml
- filename: israbase-com-company-api-openapi.yml
  format: yaml
  label: IsraBase Company API
  slug: israbase-com-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/israbase-com/openapi/israbase-com-company-api-openapi.yml
- filename: israbase-com-marketplace-api-openapi.yml
  format: yaml
  label: IsraBase Marketplace API
  slug: israbase-com-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/israbase-com/openapi/israbase-com-marketplace-api-openapi.yml
- filename: israbase-com-nonprofit-api-openapi.yml
  format: yaml
  label: IsraBase Nonprofit API
  slug: israbase-com-nonprofit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/israbase-com/openapi/israbase-com-nonprofit-api-openapi.yml
- filename: israbase-com-partnership-api-openapi.yml
  format: yaml
  label: IsraBase Partnership API
  slug: israbase-com-partnership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/israbase-com/openapi/israbase-com-partnership-api-openapi.yml
- filename: israbase-com-search-api-openapi.yml
  format: yaml
  label: IsraBase Search API
  slug: israbase-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/israbase-com/openapi/israbase-com-search-api-openapi.yml
- filename: israbase-com-stats-api-openapi.yml
  format: yaml
  label: IsraBase Stats API
  slug: israbase-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/israbase-com/openapi/israbase-com-stats-api-openapi.yml
consequence_counts:
  read: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: IsraBase Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'IsraBase exposes 10 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: IsraBase
provider_slug: israbase-com
slug: israbase-com-agentic-access
source_filename: israbase-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/israbase-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 10\n  by_consequence:\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/company/{id}\n  method: get\n  operationId: getCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/nonprofit/{id}\n  method: get\n  operationId: getNonprofit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/partnership/{id}\n  method: get\n  operationId:\
  \ getPartnership\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search\n  method: get\n  operationId: searchCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/by-city\n  method: get\n  operationId: listCompaniesByCity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/by-year\n  method: get\n  operationId: listCompaniesByYear\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/by-type\n  method: get\n  operationId: listCompaniesByType\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/recent\n  method: get\n  operationId: listRecentCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/marketplace/listings\n  method: get\n  operationId: listMarketplaceListings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/israbase-com/agentic-access/israbase-com-agentic-access.yml
summary_line: 10 operations
tags:
- Data
- Israel
- Companies
- Registry
- Open Data
---
