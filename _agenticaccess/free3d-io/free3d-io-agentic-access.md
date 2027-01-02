---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 5
api_specs:
- filename: free3d-io-model-api-openapi.yml
  format: yaml
  label: Free3D.io Model API
  slug: free3d-io-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/free3d-io/openapi/free3d-io-model-api-openapi.yml
- filename: free3d-io-x402-api-openapi.yml
  format: yaml
  label: Free3D.io X402 API
  slug: free3d-io-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/free3d-io/openapi/free3d-io-x402-api-openapi.yml
consequence_counts:
  physical: 1
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Free3D.io Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /x402/verify
operation_count: 6
overview: 'Free3D.io exposes 6 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Free3D.io
provider_slug: free3d-io
slug: free3d-io-agentic-access
source_filename: free3d-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/free3d-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    acting: 1\n    connected: 5\n  by_consequence:\n    physical: 1\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /x402/verify\n  method: post\n  operationId: exchangeTxForAccessToken\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/card/{hash}.json\n  method: get\n  operationId:\
  \ getModelPublicCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/teaser/{hash}\n  method: get\n  operationId: getModelTeaserHtml\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/listing/category/{slug}/{id}\n  method: get\n  operationId: getCategoryListingHtml\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/listing/tag/{tag}\n  method: get\n  operationId: getTagListingHtml\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /model/{slug}/{hash}\n  method: get\n  operationId: getModelPage\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/free3d-io/agentic-access/free3d-io-agentic-access.yml
summary_line: 6 operations · 1 acting
tags:
- Company
- 3D Models
- Digital Assets
- x402
- Agentic Payments
- MCP
- Architecture
- Stablecoins
---
