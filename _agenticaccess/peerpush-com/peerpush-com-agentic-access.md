---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 13
api_specs:
- filename: peerpush-com-alternatives-api-openapi.yml
  format: yaml
  label: PeerPush Alternatives API
  slug: peerpush-com-alternatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerpush-com/openapi/peerpush-com-alternatives-api-openapi.yml
- filename: peerpush-com-compare-api-openapi.yml
  format: yaml
  label: PeerPush Compare API
  slug: peerpush-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerpush-com/openapi/peerpush-com-compare-api-openapi.yml
- filename: peerpush-com-discovery-api-openapi.yml
  format: yaml
  label: PeerPush Discovery API
  slug: peerpush-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerpush-com/openapi/peerpush-com-discovery-api-openapi.yml
- filename: peerpush-com-products-api-openapi.yml
  format: yaml
  label: PeerPush Products API
  slug: peerpush-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerpush-com/openapi/peerpush-com-products-api-openapi.yml
- filename: peerpush-com-taxonomy-api-openapi.yml
  format: yaml
  label: PeerPush Taxonomy API
  slug: peerpush-com-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peerpush-com/openapi/peerpush-com-taxonomy-api-openapi.yml
consequence_counts:
  read: 13
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PeerPush Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'PeerPush exposes 14 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PeerPush
provider_slug: peerpush-com
slug: peerpush-com-agentic-access
source_filename: peerpush-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/peerpush-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    acting: 1\n    connected: 13\n  by_consequence:\n    write: 1\n    read: 13\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/products\n  method: post\n  operationId: createProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/products\n  method: get\n  operationId: findProducts\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products/{slug}\n  method: get\n  operationId: getProductDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products/{id}/status\n  method: get\n  operationId: getProductStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products/{slug}/alternatives\n  method: get\n  operationId: findAlternatives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/compare\n  method: get\n  operationId: compareProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n- path: /api/v1/trending\n  method: get\n  operationId: getTrending\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/discover\n  method: get\n  operationId: discoverProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/deals\n  method: get\n  operationId: getDeals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/launches\n  method: get\n  operationId: getNewLaunches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/awards\n  method: get\n  operationId: getAwards\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/categories\n  method: get\n  operationId: getCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/use-cases\n  method: get\n  operationId: getUseCases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/audiences\n  method: get\n  operationId: getAudiences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/peerpush-com/agentic-access/peerpush-com-agentic-access.yml
summary_line: 14 operations · 1 acting
tags:
- Discovery
- Artificial Intelligence
- Directory
- Platform
- Community
---
