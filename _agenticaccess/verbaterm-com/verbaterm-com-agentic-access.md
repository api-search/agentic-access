---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 8
api_specs:
- filename: verbaterm-com-account-api-openapi.yml
  format: yaml
  label: Verbaterm Account API
  slug: verbaterm-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verbaterm-com/openapi/verbaterm-com-account-api-openapi.yml
- filename: verbaterm-com-ai-actions-api-openapi.yml
  format: yaml
  label: Verbaterm AI actions API
  slug: verbaterm-com-ai-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verbaterm-com/openapi/verbaterm-com-ai-actions-api-openapi.yml
- filename: verbaterm-com-discovery-api-openapi.yml
  format: yaml
  label: Verbaterm Discovery API
  slug: verbaterm-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verbaterm-com/openapi/verbaterm-com-discovery-api-openapi.yml
- filename: verbaterm-com-public-library-api-openapi.yml
  format: yaml
  label: Verbaterm Public library API
  slug: verbaterm-com-public-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verbaterm-com/openapi/verbaterm-com-public-library-api-openapi.yml
consequence_counts:
  read: 8
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Verbaterm Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Verbaterm exposes 11 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Verbaterm
provider_slug: verbaterm-com
slug: verbaterm-com-agentic-access
source_filename: verbaterm-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/verbaterm-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 8\n    acting: 3\n  by_consequence:\n    read: 8\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1\n  method: get\n  operationId: getApiDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/library\n  method: get\n  operationId: listLibraryReviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/library/search\n  method:\
  \ get\n  operationId: searchLibraryReviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/library/reviews/{companySlug}/{productSlug}/{policyKind}\n  method: get\n  operationId: getLibraryReview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/account\n  method: get\n  operationId: getApiAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reviews\n  method: post\n  operationId: startPrivateReview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/v1/reviews/{sessionId}\n  method: get\n  operationId: getPrivateReview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reviews/{sessionId}/progress\n  method: get\n  operationId: getPrivateReviewProgress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ask\n  method: post\n  operationId: askReviewQuestion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: get\n  operationId: getMcpDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: postMcpJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/verbaterm-com/agentic-access/verbaterm-com-agentic-access.yml
summary_line: 11 operations · 3 acting
tags:
- Company
- Policy Review
- Legal Tech
- Software-as-a-Service
- Artificial Intelligence
---
