---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 8
api_specs:
- filename: customily-authentication-api-openapi.yml
  format: yaml
  label: Customily Authentication API
  slug: customily-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customily/openapi/customily-authentication-api-openapi.yml
- filename: customily-images-api-openapi.yml
  format: yaml
  label: Customily Images API
  slug: customily-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customily/openapi/customily-images-api-openapi.yml
- filename: customily-team-api-openapi.yml
  format: yaml
  label: Customily Team API
  slug: customily-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customily/openapi/customily-team-api-openapi.yml
- filename: customily-templates-api-openapi.yml
  format: yaml
  label: Customily Templates API
  slug: customily-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customily/openapi/customily-templates-api-openapi.yml
- filename: customily-vector-api-openapi.yml
  format: yaml
  label: Customily Vector API
  slug: customily-vector-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customily/openapi/customily-vector-api-openapi.yml
consequence_counts:
  read: 8
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Customily Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'Customily exposes 14 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Customily
provider_slug: customily
slug: customily-agentic-access
source_filename: customily-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: generated\nsource: openapi/customily-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 8\n    acting: 6\n  by_consequence:\n    read: 8\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /api/Vector/VectorUploadSignedUrl\n  method: get\n  operationId: Vector_ImageUploadSignedUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Vector/Validate/{filename}\n  method: get\n  operationId: Vector_Validate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/Product\n  method: get\n  operationId: Product_GetFullProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Product/SaveProduct\n  method: post\n  operationId: Product_SaveProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/Product/CloneProduct\n  method: get\n  operationId: Product_CloneProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Product/Rename\n  method: post\n  operationId: Product_Rename\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n   \
  \ audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/Product/GetProducts\n  method: get\n  operationId: Product_GetProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Product/GetProductsCount\n  method: get\n  operationId: Product_GetProductsCount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Product/AssignTags\n  method: post\n  operationId: Product_AssignTags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/Product/DeleteProductById\n  method: delete\n  operationId: Product_DeleteProductById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/Product/ProductTemplateRelations\n  method: get\n  operationId: Product_ProductTemplateRelation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Images/ImageUploadSignedUrl\n  method: get\n  operationId: Images_ImageUploadSignedUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Team\n  method: post\n  operationId: Team_AddTeamMember\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/token\n  method: post\n  operationId: GetToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/customily/agentic-access/customily-agentic-access.yml
summary_line: 14 operations · 6 acting
tags:
- Company
- E-Commerce
- Product Personalization
- Print On Demand
- Shopify
- Customization
- Product Customizer
- Canvas Rendering
---
