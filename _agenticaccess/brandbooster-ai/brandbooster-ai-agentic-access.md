---
acting_count: 0
action_class_counts:
  connected: 16
api_specs:
- filename: brandbooster-ai-documents-api-openapi.yml
  format: yaml
  label: QuickAds Documents API
  slug: brandbooster-ai-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandbooster-ai/openapi/brandbooster-ai-documents-api-openapi.yml
- filename: brandbooster-ai-offers-api-openapi.yml
  format: yaml
  label: QuickAds Offers API
  slug: brandbooster-ai-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandbooster-ai/openapi/brandbooster-ai-offers-api-openapi.yml
- filename: brandbooster-ai-public-docs-api-openapi.yml
  format: yaml
  label: QuickAds Public Docs API
  slug: brandbooster-ai-public-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandbooster-ai/openapi/brandbooster-ai-public-docs-api-openapi.yml
- filename: brandbooster-ai-public-offers-api-openapi.yml
  format: yaml
  label: QuickAds Public Offers API
  slug: brandbooster-ai-public-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandbooster-ai/openapi/brandbooster-ai-public-offers-api-openapi.yml
- filename: brandbooster-ai-openapi-json-api-openapi.yml
  format: yaml
  label: QuickAds Openapi.json API
  slug: brandbooster-ai-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandbooster-ai/openapi/brandbooster-ai-openapi-json-api-openapi.yml
consequence_counts:
  read: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: QuickAds Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'QuickAds exposes 16 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: QuickAds
provider_slug: brandbooster-ai
slug: brandbooster-ai-agentic-access
source_filename: brandbooster-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/brandbooster-ai-public-docs-openapi.yml, openapi/brandbooster-ai-public-offers-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 16\n  by_consequence:\n    read: 16\n  human_in_the_loop_required: 0\noperations:\n- path: /api/public-docs\n  method: get\n  operationId: getPublicDocsIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public-docs\n  method: head\n  operationId: getPublicDocsIndexHeaders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/documents\n  method: get\n  operationId: listPublicDocuments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/documents\n  method: head\n  operationId: listPublicDocumentsHeaders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/documents/{id}\n  method: get\n  operationId: readPublicDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/documents/{id}\n  method: head\n  operationId: readPublicDocumentHeaders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: getPublicDocsOpenApi\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: head\n  operationId: getPublicDocsOpenApiHeaders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/offers\n  method: get\n  operationId: listPublicOffers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/offers\n  method: head\n  operationId: listPublicOffersHeaders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/offers/{id}\n  method: get\n  operationId: readPublicOffer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/offers/{id}\n  method: head\n  operationId: readPublicOfferHeaders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: getPublicOffersOpenApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: head\n  operationId: getPublicOffersOpenApiHeaders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public-offers\n  method: get\n  operationId: getPublicOffersIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public-offers\n  method: head\n  operationId: getPublicOffersIndexHeaders\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/brandbooster-ai/agentic-access/brandbooster-ai-agentic-access.yml
summary_line: 16 operations
tags:
- Company
- Advertising
- Ad Creative
- Generative AI
- Video Ads
- Marketing
- MCP
- Ad Intelligence
---
