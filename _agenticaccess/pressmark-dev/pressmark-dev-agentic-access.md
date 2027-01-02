---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 4
api_specs:
- filename: pressmark-dev-auth-api-openapi.yml
  format: yaml
  label: Pressmark Auth API
  slug: pressmark-dev-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressmark-dev/openapi/pressmark-dev-auth-api-openapi.yml
- filename: pressmark-dev-copilot-api-openapi.yml
  format: yaml
  label: Pressmark Copilot API
  slug: pressmark-dev-copilot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressmark-dev/openapi/pressmark-dev-copilot-api-openapi.yml
- filename: pressmark-dev-feedback-api-openapi.yml
  format: yaml
  label: Pressmark Feedback API
  slug: pressmark-dev-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressmark-dev/openapi/pressmark-dev-feedback-api-openapi.yml
- filename: pressmark-dev-generate-api-openapi.yml
  format: yaml
  label: Pressmark Generate API
  slug: pressmark-dev-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressmark-dev/openapi/pressmark-dev-generate-api-openapi.yml
- filename: pressmark-dev-lifecycle-api-openapi.yml
  format: yaml
  label: Pressmark Lifecycle API
  slug: pressmark-dev-lifecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressmark-dev/openapi/pressmark-dev-lifecycle-api-openapi.yml
- filename: pressmark-dev-preview-api-openapi.yml
  format: yaml
  label: Pressmark Preview API
  slug: pressmark-dev-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressmark-dev/openapi/pressmark-dev-preview-api-openapi.yml
- filename: pressmark-dev-pricing-api-openapi.yml
  format: yaml
  label: Pressmark Pricing API
  slug: pressmark-dev-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressmark-dev/openapi/pressmark-dev-pricing-api-openapi.yml
consequence_counts:
  physical: 2
  read: 4
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Pressmark Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/feedback
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/lifecycle/pay
operation_count: 9
overview: 'Pressmark exposes 9 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read, 3 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Pressmark
provider_slug: pressmark-dev
slug: pressmark-dev-agentic-access
source_filename: pressmark-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/pressmark-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 4\n    acting: 5\n  by_consequence:\n    read: 4\n    write: 3\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/auth/chatgpt/session\n  method: get\n  operationId: getChatGptSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - email\n    - model.request\n    - openid\n    - profile\n- path: /api/v1/copilot\n  method: post\n  operationId: runCopilot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - email\n    - model.request\n    - openid\n    - profile\n- path: /api/v1/feedback\n  method: post\n  operationId: submitFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - email\n    - model.request\n    - openid\n    - profile\n- path: /api/v1/feedback/status\n  method: post\n  operationId: getFeedbackStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - email\n\
  \    - model.request\n    - openid\n    - profile\n- path: /api/v1/generate\n  method: post\n  operationId: generateDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - email\n    - model.request\n    - openid\n    - profile\n- path: /api/v1/lifecycle/convert\n  method: post\n  operationId: convertDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - email\n    - model.request\n    - openid\n    - profile\n- path: /api/v1/lifecycle/pay\n  method: post\n  operationId: recordPayment\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - email\n    - model.request\n    - openid\n    - profile\n- path: /api/v1/preview\n  method: post\n  operationId: previewDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - email\n    - model.request\n    - openid\n    - profile\n- path: /api/v1/pricing\n  method: get\n  operationId: getPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - email\n    - model.request\n    - openid\n    - profile\n"
source_yaml_url: https://artifacts.apis.io/pressmark-dev/agentic-access/pressmark-dev-agentic-access.yml
summary_line: 9 operations · 5 acting
tags:
- Company
- PDF Generation
- Documents
- Invoicing
- Contracts
- Real Estate
- MCP
- AI Agents
---
