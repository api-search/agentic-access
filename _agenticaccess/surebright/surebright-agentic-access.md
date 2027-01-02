---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 5
api_specs:
- filename: surebright-order-api-openapi.yml
  format: yaml
  label: SureBright Order API
  slug: surebright-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surebright/openapi/surebright-order-api-openapi.yml
- filename: surebright-orders-api-openapi.yml
  format: yaml
  label: SureBright Orders API
  slug: surebright-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surebright/openapi/surebright-orders-api-openapi.yml
- filename: surebright-quotes-api-openapi.yml
  format: yaml
  label: SureBright Quotes API
  slug: surebright-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surebright/openapi/surebright-quotes-api-openapi.yml
- filename: surebright-storecategory-api-openapi.yml
  format: yaml
  label: SureBright Store Category API
  slug: surebright-storecategory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surebright/openapi/surebright-storecategory-api-openapi.yml
consequence_counts:
  physical: 4
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SureBright Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /partner/api/v1/order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /partner/api/v1/order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /partner/api/v1/order/whole-system
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /partner/api/v1/order/whole-system/cancel
operation_count: 9
overview: 'SureBright exposes 9 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SureBright
provider_slug: surebright
slug: surebright-agentic-access
source_filename: surebright-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/surebright-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 5\n    acting: 4\n  by_consequence:\n    read: 5\n    physical: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /quote/api/storeCategory/listStoreCategories\n  method: get\n  operationId: listCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quote/api/quote/category/listQuotes\n  method: get\n  operationId: listQuotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /quote/api/quote/listWarrantyQuotes\n  method: get\n  operationId: listWarrantyQuotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/api/v1/order\n  method: post\n  operationId: createUpdateWarranty\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/api/v1/order\n  method: put\n  operationId: UpdateWarranty\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n \
  \     triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner/api/v1/order\n  method: get\n  operationId: getOrderContracts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quote/api/whole-system/listQuotes\n  method: post\n  operationId: listWarrantyQuotesForWholeSystemWarranty\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /partner/api/v1/order/whole-system\n  method: post\n  operationId: createContractsForWholeSystemWarranty\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /partner/api/v1/order/whole-system/cancel\n  method: post\n  operationId: cancelContractForWholeSystemWarranty\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/surebright/agentic-access/surebright-agentic-access.yml
summary_line: 9 operations · 4 acting
tags:
- Warranty
- Product Protection
- Extended Warranty
- Shipping Protection
- E-Commerce
- Point-of-Sale
- Insurance
- MCP
---
