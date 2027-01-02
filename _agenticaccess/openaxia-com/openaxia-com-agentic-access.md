---
acting_count: 0
action_class_counts:
  connected: 20
api_specs:
- filename: openaxia-com-applications-api-openapi.yml
  format: yaml
  label: OpenAxia Applications API
  slug: openaxia-com-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaxia-com/openapi/openaxia-com-applications-api-openapi.yml
- filename: openaxia-com-certifications-api-openapi.yml
  format: yaml
  label: OpenAxia Certifications API
  slug: openaxia-com-certifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaxia-com/openapi/openaxia-com-certifications-api-openapi.yml
- filename: openaxia-com-changes-api-openapi.yml
  format: yaml
  label: OpenAxia Changes API
  slug: openaxia-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaxia-com/openapi/openaxia-com-changes-api-openapi.yml
- filename: openaxia-com-companies-api-openapi.yml
  format: yaml
  label: OpenAxia Companies API
  slug: openaxia-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaxia-com/openapi/openaxia-com-companies-api-openapi.yml
- filename: openaxia-com-compare-api-openapi.yml
  format: yaml
  label: OpenAxia Compare API
  slug: openaxia-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaxia-com/openapi/openaxia-com-compare-api-openapi.yml
- filename: openaxia-com-events-api-openapi.yml
  format: yaml
  label: OpenAxia Events API
  slug: openaxia-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaxia-com/openapi/openaxia-com-events-api-openapi.yml
- filename: openaxia-com-products-api-openapi.yml
  format: yaml
  label: OpenAxia Products API
  slug: openaxia-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaxia-com/openapi/openaxia-com-products-api-openapi.yml
- filename: openaxia-com-replacements-api-openapi.yml
  format: yaml
  label: OpenAxia Replacements API
  slug: openaxia-com-replacements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaxia-com/openapi/openaxia-com-replacements-api-openapi.yml
- filename: openaxia-com-series-api-openapi.yml
  format: yaml
  label: OpenAxia Series API
  slug: openaxia-com-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaxia-com/openapi/openaxia-com-series-api-openapi.yml
- filename: openaxia-com-signals-api-openapi.yml
  format: yaml
  label: OpenAxia Signals API
  slug: openaxia-com-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaxia-com/openapi/openaxia-com-signals-api-openapi.yml
- filename: openaxia-com-spec-templates-api-openapi.yml
  format: yaml
  label: OpenAxia Spec Templates API
  slug: openaxia-com-spec-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaxia-com/openapi/openaxia-com-spec-templates-api-openapi.yml
- filename: openaxia-com-openaxia-public-api-api-openapi.yml
  format: yaml
  label: OpenAxia OpenAxia Public API
  slug: openaxia-com-openaxia-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openaxia-com/openapi/openaxia-com-openaxia-public-api-api-openapi.yml
consequence_counts:
  read: 20
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: OpenAxia Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 20
overview: 'OpenAxia exposes 20 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: OpenAxia
provider_slug: openaxia-com
slug: openaxia-com-agentic-access
source_filename: openaxia-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/openaxia-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 20\n  by_consequence:\n    read: 20\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1\n  method: get\n  operationId: getApiIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products\n  method: get\n  operationId: listProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products/{slug}\n  method: get\n  operationId: getProduct\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies\n  method: get\n  operationId: listCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{slug}\n  method: get\n  operationId: getCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/certifications\n  method: get\n  operationId: listCertifications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/signals\n  method: get\n  operationId: listSignals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/changes\n  method: get\n  operationId: listChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/compare/brands\n  method: get\n  operationId: compareBrands\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/compare/products\n  method: get\n  operationId: compareProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/spec-templates\n  method: get\n  operationId: listSpecTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/spec-templates/{specCategory}\n  method: get\n  operationId: getSpecTemplate\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/series\n  method: get\n  operationId: listSeries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/series/{brand}/{series}\n  method: get\n  operationId: getSeries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/applications\n  method: get\n  operationId: listApplications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/applications/{slug}\n  method: get\n  operationId: getApplication\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/replacements\n  method: get\n  operationId: findReplacements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products/{slug}/replacements\n  method: get\n  operationId: getProductReplacements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/events\n  method: get\n  operationId: listEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/events/{slug}\n  method: get\n  operationId: getEvent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/openaxia-com/agentic-access/openaxia-com-agentic-access.yml
summary_line: 20 operations
tags:
- Company
- Motors
- Automation
- Data API
- Smart Home
---
