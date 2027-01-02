---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 5
api_specs:
- filename: productindex-ai-attribution-api-openapi.yml
  format: yaml
  label: ProductIndex Attribution API
  slug: productindex-ai-attribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productindex-ai/openapi/productindex-ai-attribution-api-openapi.yml
- filename: productindex-ai-c-api-openapi.yml
  format: yaml
  label: ProductIndex C API
  slug: productindex-ai-c-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productindex-ai/openapi/productindex-ai-c-api-openapi.yml
- filename: productindex-ai-offers-api-openapi.yml
  format: yaml
  label: ProductIndex Offers API
  slug: productindex-ai-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productindex-ai/openapi/productindex-ai-offers-api-openapi.yml
- filename: productindex-ai-org-api-openapi.yml
  format: yaml
  label: ProductIndex Org API
  slug: productindex-ai-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productindex-ai/openapi/productindex-ai-org-api-openapi.yml
- filename: productindex-ai-p-api-openapi.yml
  format: yaml
  label: ProductIndex P API
  slug: productindex-ai-p-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productindex-ai/openapi/productindex-ai-p-api-openapi.yml
- filename: productindex-ai-search-api-openapi.yml
  format: yaml
  label: ProductIndex Search API
  slug: productindex-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productindex-ai/openapi/productindex-ai-search-api-openapi.yml
consequence_counts:
  physical: 2
  read: 5
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ProductIndex Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/attribution/adjustment/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/attribution/conversion/
operation_count: 14
overview: 'ProductIndex exposes 14 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 7 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ProductIndex
provider_slug: productindex-ai
slug: productindex-ai-agentic-access
source_filename: productindex-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/productindex-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    acting: 9\n    connected: 5\n  by_consequence:\n    physical: 2\n    read: 5\n    write: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /api/attribution/conversion/\n  method: post\n  operationId: reportConversion\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/attribution/adjustment/\n\
  \  method: post\n  operationId: reportAdjustment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/search/\n  method: post\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /p/{category}/{slug}.json\n  method: get\n  operationId: getProductJsonLd\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /c/{category}.md\n  method: get\n  operationId: getCategoryMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/offers/create/\n  method: post\n  operationId: createOffer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/offers/edit/\n  method: patch\n  operationId: editOffer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/offers/list/\n  method: get\n  operationId: listOffers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/offers/update/\n  method: patch\n  operationId:\
  \ updateOfferStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/org/register/\n  method: post\n  operationId: registerOrg\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/org/register-agent-card/\n  method: post\n  operationId: registerAgentCard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/org/agent-integration/\n  method: get\n  operationId: getAgentIntegration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/org/agent-integration/\n  method: patch\n  operationId: updateAgentIntegration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/org/ucp-check/\n  method: post\n  operationId: ucpCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/productindex-ai/agentic-access/productindex-ai-agentic-access.yml
summary_line: 14 operations · 9 acting
tags:
- Marketplace
- Artificial Intelligence
- E-Commerce
- Product Discovery
- Agents
---
