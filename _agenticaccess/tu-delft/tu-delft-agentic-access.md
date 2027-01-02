---
acting_count: 0
action_class_counts:
  connected: 12
api_specs:
- filename: tu-delft-account-api-openapi.yml
  format: yaml
  label: Delft University of Technology Account API
  slug: tu-delft-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tu-delft/openapi/tu-delft-account-api-openapi.yml
- filename: tu-delft-collections-api-openapi.yml
  format: yaml
  label: Delft University of Technology Collections API
  slug: tu-delft-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tu-delft/openapi/tu-delft-collections-api-openapi.yml
- filename: tu-delft-datasets-api-openapi.yml
  format: yaml
  label: Delft University of Technology Datasets API
  slug: tu-delft-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tu-delft/openapi/tu-delft-datasets-api-openapi.yml
- filename: tu-delft-reference-api-openapi.yml
  format: yaml
  label: Delft University of Technology Reference API
  slug: tu-delft-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tu-delft/openapi/tu-delft-reference-api-openapi.yml
consequence_counts:
  read: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Delft University of Technology Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'Delft University of Technology exposes 12 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Delft University of Technology
provider_slug: tu-delft
slug: tu-delft-agentic-access
source_filename: tu-delft-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/tu-delft-account-api-openapi.yml, openapi/tu-delft-collections-api-openapi.yml,\n  openapi/tu-delft-datasets-api-openapi.yml, openapi/tu-delft-reference-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 12\n  by_consequence:\n    read: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /v2/account/articles\n  method: get\n  operationId: listAccountArticles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/collections\n  method: get\n  operationId: listCollections\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/collections/{uuid}\n  method: get\n  operationId: getCollection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/articles\n  method: get\n  operationId: listArticles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/articles/search\n  method: post\n  operationId: searchArticles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/articles/{uuid}\n  method: get\n  operationId: getArticle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/articles/{uuid}/files\n\
  \  method: get\n  operationId: listArticleFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/articles/{uuid}/versions\n  method: get\n  operationId: listArticleVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/datasets\n  method: get\n  operationId: listDatasets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/licenses\n  method: get\n  operationId: listLicenses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/categories\n  method: get\n  operationId: listCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/groups\n  method: get\n  operationId: listGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tu-delft/agentic-access/tu-delft-agentic-access.yml
summary_line: 12 operations
tags:
- University
- Higher Education
- Education
- Technical University
- Research Data
- Open Access
- Identity Federation
- Research Repository
- Research Computing
- 4TU.Federation
- Netherlands
- Europe
- Research
- Engineering
---
