---
acting_count: 4
action_class_counts:
  acting: 4
api_specs:
- filename: shopgeo-dev-tools-api-openapi.yml
  format: yaml
  label: ShopGEO Tools API
  slug: shopgeo-dev-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopgeo-dev/openapi/shopgeo-dev-tools-api-openapi.yml
consequence_counts:
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ShopGEO Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'ShopGEO exposes 4 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ShopGEO
provider_slug: shopgeo-dev
slug: shopgeo-dev-agentic-access
source_filename: shopgeo-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/shopgeo-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    acting: 4\n  by_consequence:\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/tools/shopgeo_quote\n  method: post\n  operationId: shopgeo_quote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/audit_chatgpt_shopping\n  method: post\n  operationId: audit_chatgpt_shopping\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/audit_4engine_visibility\n  method: post\n  operationId: audit_4engine_visibility\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/run_category_brand_radar\n  method: post\n  operationId: run_category_brand_radar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/shopgeo-dev/agentic-access/shopgeo-dev-agentic-access.yml
summary_line: 4 operations · 4 acting
tags:
- Company
- Generative Engine Optimization
- AI Search Visibility
- E-Commerce
- MCP
- Marketing
- SEO
- x402
---
