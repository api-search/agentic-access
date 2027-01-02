---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 6
api_specs:
- filename: vviinn-com-alpha-api-openapi.yml
  format: yaml
  label: vviinn Alpha API
  slug: vviinn-com-alpha-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vviinn-com/openapi/vviinn-com-alpha-api-openapi.yml
- filename: vviinn-com-mcp-api-openapi.yml
  format: yaml
  label: vviinn MCP API
  slug: vviinn-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vviinn-com/openapi/vviinn-com-mcp-api-openapi.yml
- filename: vviinn-com-product-management-api-openapi.yml
  format: yaml
  label: vviinn Product Management API
  slug: vviinn-com-product-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vviinn-com/openapi/vviinn-com-product-management-api-openapi.yml
- filename: vviinn-com-services-api-openapi.yml
  format: yaml
  label: vviinn Services API
  slug: vviinn-com-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vviinn-com/openapi/vviinn-com-services-api-openapi.yml
consequence_counts:
  read: 6
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: vviinn Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'vviinn exposes 16 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 10 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: vviinn
provider_slug: vviinn-com
slug: vviinn-com-agentic-access
source_filename: vviinn-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/vviinn-com-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    acting: 10\n    connected: 6\n  by_consequence:\n    write: 10\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /product/{product-id}\n  method: put\n  operationId: SetProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /product/{product-id}\n  method: delete\n  operationId: DeleteProduct\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /similar-products\n  method: post\n  operationId: GetSimilarProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cross-selling\n  method: post\n  operationId: GetCrossSellingProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /text-search\n  method: post\n  operationId: TextSearchProducts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /auto-suggest\n  method: post\n  operationId: AutoSuggest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /visual-search\n  method: post\n  operationId: VisualSearchProducts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /search/session\n  method: post\n  operationId: CreateSearchSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /search/session/{search-id}\n  method: get\n  operationId: SearchInExistingSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/session/{search-id}/detect-objects\n  method: get\n  operationId: DetectObjectsOfImageInExistingSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search/session/{search-id}/upload-image\n  method: put\n  operationId: UploadHighResolutionImageToExistingSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /product-listing-page\n  method: post\n  operationId: ProductListingPage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /product/{product-id}/predicted-attributes\n  method: post\n  operationId: predictProductAttributes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /product/{product-id}/similar-products\n  method: get\n  operationId: GetSimilarProductsToInputImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /product/{product-id}/cross-selling-products\n  method: get\n  operationId: GetCrossSellingProductsToInputImage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: McpEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/vviinn-com/agentic-access/vviinn-com-agentic-access.yml
summary_line: 16 operations · 10 acting
tags:
- Commerce
- Search
- Discovery
- Artificial Intelligence
- Product Data
- Semantic
- Visual Search
---
