---
acting_count: 0
action_class_counts:
  connected: 27
api_specs:
- filename: sourcetier-agents-api-openapi.yml
  format: yaml
  label: SourceTier Agents API
  slug: sourcetier-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-agents-api-openapi.yml
- filename: sourcetier-alternatives-api-openapi.yml
  format: yaml
  label: SourceTier Alternatives API
  slug: sourcetier-alternatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-alternatives-api-openapi.yml
- filename: sourcetier-ask-api-openapi.yml
  format: yaml
  label: SourceTier Ask API
  slug: sourcetier-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-ask-api-openapi.yml
- filename: sourcetier-attributes-api-openapi.yml
  format: yaml
  label: SourceTier Attributes API
  slug: sourcetier-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-attributes-api-openapi.yml
- filename: sourcetier-categories-api-openapi.yml
  format: yaml
  label: SourceTier Categories API
  slug: sourcetier-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-categories-api-openapi.yml
- filename: sourcetier-changes-api-openapi.yml
  format: yaml
  label: SourceTier Changes API
  slug: sourcetier-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-changes-api-openapi.yml
- filename: sourcetier-compare-api-openapi.yml
  format: yaml
  label: SourceTier Compare API
  slug: sourcetier-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-compare-api-openapi.yml
- filename: sourcetier-export-api-openapi.yml
  format: yaml
  label: SourceTier Export API
  slug: sourcetier-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-export-api-openapi.yml
- filename: sourcetier-finder-api-openapi.yml
  format: yaml
  label: SourceTier Finder API
  slug: sourcetier-finder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-finder-api-openapi.yml
- filename: sourcetier-integrations-api-openapi.yml
  format: yaml
  label: SourceTier Integrations API
  slug: sourcetier-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-integrations-api-openapi.yml
- filename: sourcetier-methodology-api-openapi.yml
  format: yaml
  label: SourceTier Methodology API
  slug: sourcetier-methodology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-methodology-api-openapi.yml
- filename: sourcetier-organizations-api-openapi.yml
  format: yaml
  label: SourceTier Organizations API
  slug: sourcetier-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-organizations-api-openapi.yml
- filename: sourcetier-products-api-openapi.yml
  format: yaml
  label: SourceTier Products API
  slug: sourcetier-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-products-api-openapi.yml
- filename: sourcetier-products-csv-api-openapi.yml
  format: yaml
  label: SourceTier Products.csv API
  slug: sourcetier-products-csv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-products-csv-api-openapi.yml
- filename: sourcetier-search-api-openapi.yml
  format: yaml
  label: SourceTier Search API
  slug: sourcetier-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-search-api-openapi.yml
- filename: sourcetier-sourcetier-api-api-openapi.yml
  format: yaml
  label: SourceTier SourceTier API
  slug: sourcetier-sourcetier-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-sourcetier-api-api-openapi.yml
- filename: sourcetier-statements-api-openapi.yml
  format: yaml
  label: SourceTier Statements API
  slug: sourcetier-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-statements-api-openapi.yml
- filename: sourcetier-vendors-api-openapi.yml
  format: yaml
  label: SourceTier Vendors API
  slug: sourcetier-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourcetier/openapi/sourcetier-vendors-api-openapi.yml
consequence_counts:
  read: 27
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SourceTier Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 27
overview: 'SourceTier exposes 27 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 27 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SourceTier
provider_slug: sourcetier
slug: sourcetier-agentic-access
source_filename: sourcetier-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/sourcetier-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 27\n  by_action_class:\n    connected: 27\n  by_consequence:\n    read: 27\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/\n  method: get\n  operationId: index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/methodology\n  method: get\n  operationId: methodology\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/organizations\n  method: get\n  operationId: listOrganizations\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/categories\n  method: get\n  operationId: listCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/attributes\n  method: get\n  operationId: listAttributes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products\n  method: get\n  operationId: listProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products.csv\n  method: get\n  operationId: listProductsCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/products/{slug}\n  method: get\n  operationId: getProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products/{slug}/prices\n  method: get\n  operationId: getProductPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products/{slug}/changes\n  method: get\n  operationId: getProductChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products/{slug}/record\n  method: get\n  operationId: getProductRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/statements/{id}\n  method: get\n \
  \ operationId: getStatement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/vendors/{slug}\n  method: get\n  operationId: getVendor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents\n  method: get\n  operationId: listAgents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/agents/{slug}\n  method: get\n  operationId: getAgent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/integrations\n  method: get\n  operationId: listIntegrations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/integrations/{slug}\n  method: get\n  operationId: getIntegrations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/alternatives\n  method: get\n  operationId: listAlternatives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/alternatives/{slug}\n  method: get\n  operationId: getAlternatives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/compare\n  method: get\n  operationId: compare\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search\n  method: get\n  operationId: search\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ask\n  method: get\n  operationId: ask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/finder\n  method: get\n  operationId: listFinderProfiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/finder/{profile}\n  method: get\n  operationId: finder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/changes\n  method: get\n  operationId: listChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v1/export/{dataset}.json\n  method: get\n  operationId: export\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/export/{dataset}.csv\n  method: get\n  operationId: exportCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/sourcetier/agentic-access/sourcetier-agentic-access.yml
summary_line: 27 operations
tags:
- Company
- Software
- Comparison
- Data
---
