---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 4
api_specs:
- filename: fidgetlabs-io-ask-api-openapi.yml
  format: yaml
  label: Fidget Labs Ask API
  slug: fidgetlabs-io-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fidgetlabs-io/openapi/fidgetlabs-io-ask-api-openapi.yml
- filename: fidgetlabs-io-eu-ai-act-api-openapi.yml
  format: yaml
  label: Fidget Labs EU AI Act API
  slug: fidgetlabs-io-eu-ai-act-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fidgetlabs-io/openapi/fidgetlabs-io-eu-ai-act-api-openapi.yml
- filename: fidgetlabs-io-jobs-api-openapi.yml
  format: yaml
  label: Fidget Labs Jobs API
  slug: fidgetlabs-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fidgetlabs-io/openapi/fidgetlabs-io-jobs-api-openapi.yml
- filename: fidgetlabs-io-offers-api-openapi.yml
  format: yaml
  label: Fidget Labs Offers API
  slug: fidgetlabs-io-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fidgetlabs-io/openapi/fidgetlabs-io-offers-api-openapi.yml
consequence_counts:
  read: 4
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Fidget Labs Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Fidget Labs exposes 7 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Fidget Labs
provider_slug: fidgetlabs-io
slug: fidgetlabs-io-agentic-access
source_filename: fidgetlabs-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/fidgetlabs-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    acting: 3\n    connected: 4\n  by_consequence:\n    write: 3\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /ask\n  method: post\n  operationId: askFidgetLabs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/eu-ai-act/reports\n  method: post\n  operationId: createEuAiActReport\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/jobs/{id}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/jobs/{id}/report.pdf\n  method: get\n  operationId: getJobReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/eu-ai-act/classify\n  method: post\n  operationId: classifyEuAiActRisk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n     \
  \ - high-value\n    audit: required\n- path: /api/v1/eu-ai-act/questions\n  method: get\n  operationId: getEuAiActQuestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/offers\n  method: get\n  operationId: listOffers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/fidgetlabs-io/agentic-access/fidgetlabs-io-agentic-access.yml
summary_line: 7 operations · 3 acting
tags:
- Company
- Consulting
- Systems Integrator
- Artificial Intelligence
- EU AI Act
- MCP
- Compliance
- Digital Transformation
---
