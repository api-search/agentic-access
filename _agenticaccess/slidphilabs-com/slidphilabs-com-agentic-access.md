---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 10
api_specs:
- filename: slidphilabs-com-auth-api-openapi.yml
  format: yaml
  label: Slid Phi Labs, Inc. Auth API
  slug: slidphilabs-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidphilabs-com/openapi/slidphilabs-com-auth-api-openapi.yml
- filename: slidphilabs-com-commerce-api-openapi.yml
  format: yaml
  label: Slid Phi Labs, Inc. Commerce API
  slug: slidphilabs-com-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidphilabs-com/openapi/slidphilabs-com-commerce-api-openapi.yml
- filename: slidphilabs-com-compression-api-openapi.yml
  format: yaml
  label: Slid Phi Labs, Inc. Compression API
  slug: slidphilabs-com-compression-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidphilabs-com/openapi/slidphilabs-com-compression-api-openapi.yml
- filename: slidphilabs-com-discovery-api-openapi.yml
  format: yaml
  label: Slid Phi Labs, Inc. Discovery API
  slug: slidphilabs-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidphilabs-com/openapi/slidphilabs-com-discovery-api-openapi.yml
- filename: slidphilabs-com-home-api-openapi.yml
  format: yaml
  label: Slid Phi Labs, Inc. Home API
  slug: slidphilabs-com-home-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidphilabs-com/openapi/slidphilabs-com-home-api-openapi.yml
- filename: slidphilabs-com-mcp-api-openapi.yml
  format: yaml
  label: Slid Phi Labs, Inc. MCP API
  slug: slidphilabs-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidphilabs-com/openapi/slidphilabs-com-mcp-api-openapi.yml
- filename: slidphilabs-com-olympiad-api-openapi.yml
  format: yaml
  label: Slid Phi Labs, Inc. Olympiad API
  slug: slidphilabs-com-olympiad-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidphilabs-com/openapi/slidphilabs-com-olympiad-api-openapi.yml
- filename: slidphilabs-com-toys-api-openapi.yml
  format: yaml
  label: Slid Phi Labs, Inc. Toys API
  slug: slidphilabs-com-toys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidphilabs-com/openapi/slidphilabs-com-toys-api-openapi.yml
consequence_counts:
  physical: 1
  read: 10
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Slid Phi Labs, Inc. Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/checkout
operation_count: 19
overview: 'Slid Phi Labs, Inc. exposes 19 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 8 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Slid Phi Labs, Inc.
provider_slug: slidphilabs-com
slug: slidphilabs-com-agentic-access
source_filename: slidphilabs-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/slidphilabs-com-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 10\n    acting: 9\n  by_consequence:\n    read: 10\n    write: 8\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/auth\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /mcp\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/welcome\n  method: get\n  operationId: welcome\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent\n  method: get\n  operationId: agentDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/olympiad\n  method: get\n  operationId: olympiadDiscovery\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/olympiad\n  method: post\n  operationId: olympiadAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /olympiad.json\n  method: get\n  operationId: olympiadJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /toys.json\n  method: get\n  operationId: toysJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /platform.json\n  method: get\n  operationId: platformMap\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402-products\n  method: get\n  operationId: listProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402-products\n  method: post\n  operationId: buyProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/x402-suite\n  method: post\n  operationId: suiteJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n     \
  \ - high-value\n    audit: required\n- path: /api/checkout\n  method: post\n  operationId: humanCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/compress\n  method: post\n  operationId: hostedCompress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/payments\n  method: get\n  operationId: paymentMatrix\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/web-codec\n  method: post\n  operationId: webCodec\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ppp-quote\n  method: post\n  operationId: pppQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/slidphilabs-com/agentic-access/slidphilabs-com-agentic-access.yml
summary_line: 19 operations · 9 acting
tags:
- Artificial Intelligence
- Security
- Transparency
- Open Source
- Developer Tools
---
