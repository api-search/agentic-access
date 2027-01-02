---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 9
api_specs:
- filename: fixmyplant-io-account-api-openapi.yml
  format: yaml
  label: FixMyPlant Account API
  slug: fixmyplant-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixmyplant-io/openapi/fixmyplant-io-account-api-openapi.yml
- filename: fixmyplant-io-actions-api-openapi.yml
  format: yaml
  label: FixMyPlant Actions API
  slug: fixmyplant-io-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixmyplant-io/openapi/fixmyplant-io-actions-api-openapi.yml
- filename: fixmyplant-io-agent-api-api-openapi.yml
  format: yaml
  label: FixMyPlant Agent API
  slug: fixmyplant-io-agent-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixmyplant-io/openapi/fixmyplant-io-agent-api-api-openapi.yml
- filename: fixmyplant-io-mcp-api-openapi.yml
  format: yaml
  label: FixMyPlant MCP API
  slug: fixmyplant-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixmyplant-io/openapi/fixmyplant-io-mcp-api-openapi.yml
- filename: fixmyplant-io-pricing-api-openapi.yml
  format: yaml
  label: FixMyPlant Pricing API
  slug: fixmyplant-io-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fixmyplant-io/openapi/fixmyplant-io-pricing-api-openapi.yml
consequence_counts:
  read: 9
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: FixMyPlant Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'FixMyPlant exposes 12 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FixMyPlant
provider_slug: fixmyplant-io
slug: fixmyplant-io-agentic-access
source_filename: fixmyplant-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/fixmyplant-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 9\n    acting: 3\n  by_consequence:\n    read: 9\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /agent-api/v1/company\n  method: get\n  operationId: getCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent-api/v1/pricing\n  method: get\n  operationId: getPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pricing\n  method:\
  \ get\n  operationId: apiPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent-api/v1/search\n  method: get\n  operationId: searchSite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent-api/v1/keys\n  method: post\n  operationId: createKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent-api/v1/keys/me\n  method: get\n  operationId: getKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId:\
  \ mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/toxicity\n  method: get\n  operationId: fixmyplant_toxicity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/care-guide\n  method: post\n  operationId: fixmyplant_care_guide\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/about\n  method: get\n  operationId: fixmyplant_about\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pricing\n  method: get\n  operationId: fixmyplant_pricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/fixmyplant-io/agentic-access/fixmyplant-io-agentic-access.yml
summary_line: 12 operations · 3 acting
tags:
- Company
- Plants
- Gardening
- Plant Identification
- Pet Safety
- Artificial Intelligence
- MCP
- Consumer App
---
