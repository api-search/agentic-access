---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 10
api_specs:
- filename: nautilinks-co-ai-visibility-api-openapi.yml
  format: yaml
  label: Nautilinks AI visibility API
  slug: nautilinks-co-ai-visibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilinks-co/openapi/nautilinks-co-ai-visibility-api-openapi.yml
- filename: nautilinks-co-catalog-api-openapi.yml
  format: yaml
  label: Nautilinks Catalog API
  slug: nautilinks-co-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilinks-co/openapi/nautilinks-co-catalog-api-openapi.yml
- filename: nautilinks-co-commerce-api-openapi.yml
  format: yaml
  label: Nautilinks Commerce API
  slug: nautilinks-co-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilinks-co/openapi/nautilinks-co-commerce-api-openapi.yml
- filename: nautilinks-co-webhooks-api-openapi.yml
  format: yaml
  label: Nautilinks Webhooks API
  slug: nautilinks-co-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nautilinks-co/openapi/nautilinks-co-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 10
  safety-critical: 1
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Nautilinks Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /webhooks/{webhookId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders
operation_count: 13
overview: 'Nautilinks exposes 13 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 1 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Nautilinks
provider_slug: nautilinks-co
slug: nautilinks-co-agentic-access
source_filename: nautilinks-co-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/nautilinks-co-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 10\n    acting: 3\n  by_consequence:\n    read: 10\n    physical: 1\n    write: 1\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /catalog\n  method: get\n  operationId: searchCatalogSites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/{siteId}\n  method: get\n  operationId: getCatalogSite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /catalog/{siteId}/articles\n  method: get\n  operationId: listCatalogSiteArticles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /balance\n  method: get\n  operationId: getPrepaidBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders\n  method: get\n  operationId: listOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders\n  method: post\n  operationId: createOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n  \
  \    - abnormal\n      - high-value\n    audit: required\n- path: /orders/{orderId}\n  method: get\n  operationId: getOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quotes/{quoteId}\n  method: get\n  operationId: getQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n     \
  \ - high-value\n    audit: required\n- path: /webhooks/{webhookId}\n  method: delete\n  operationId: revokeWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /ai-visibility/projects\n  method: get\n  operationId: listAiVisibilityProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai-visibility/projects/{projectId}/plan\n  method: get\n  operationId: getAiVisibilityPlan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/nautilinks-co/agentic-access/nautilinks-co-agentic-access.yml
summary_line: 13 operations · 3 acting · 1 human-in-the-loop
tags:
- Netlinking
- Backlinks
- SEO
- Digital-PR
- Link Building
---
