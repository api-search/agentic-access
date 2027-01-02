---
acting_count: 0
action_class_counts:
  connected: 7
api_specs:
- filename: vela-partners-blog-api-openapi.yml
  format: yaml
  label: Vela Partners Blog API
  slug: vela-partners-blog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vela-partners/openapi/vela-partners-blog-api-openapi.yml
- filename: vela-partners-firm-api-openapi.yml
  format: yaml
  label: Vela Partners Firm API
  slug: vela-partners-firm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vela-partners/openapi/vela-partners-firm-api-openapi.yml
- filename: vela-partners-portfolio-api-openapi.yml
  format: yaml
  label: Vela Partners Portfolio API
  slug: vela-partners-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vela-partners/openapi/vela-partners-portfolio-api-openapi.yml
- filename: vela-partners-products-api-openapi.yml
  format: yaml
  label: Vela Partners Products API
  slug: vela-partners-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vela-partners/openapi/vela-partners-products-api-openapi.yml
- filename: vela-partners-research-api-openapi.yml
  format: yaml
  label: Vela Partners Research API
  slug: vela-partners-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vela-partners/openapi/vela-partners-research-api-openapi.yml
consequence_counts:
  read: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Vela Partners Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Vela Partners exposes 7 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Vela Partners
provider_slug: vela-partners
slug: vela-partners-agentic-access
source_filename: vela-partners-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/vela-partners-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 7\n  by_consequence:\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/firm\n  method: get\n  operationId: getFirmProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/research\n  method: get\n  operationId: listResearchPapers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/research/{slug}\n  method: get\n  operationId:\
  \ getResearchPaper\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/portfolio\n  method: get\n  operationId: listPortfolioCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/products\n  method: get\n  operationId: listProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/blog\n  method: get\n  operationId: listBlogPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/blog/{slug}\n  method: get\n  operationId: getBlogPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/vela-partners/agentic-access/vela-partners-agentic-access.yml
summary_line: 7 operations
tags:
- Venture Capital
- Artificial Intelligence
- Quantitative
- Seed Funding
- San Francisco
---
