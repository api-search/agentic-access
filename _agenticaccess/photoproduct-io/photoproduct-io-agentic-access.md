---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 3
api_specs:
- filename: photoproduct-io-job-api-openapi.yml
  format: yaml
  label: Photoproduct.io Job API
  slug: photoproduct-io-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproduct-io/openapi/photoproduct-io-job-api-openapi.yml
- filename: photoproduct-io-mcp-api-openapi.yml
  format: yaml
  label: Photoproduct.io MCP API
  slug: photoproduct-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproduct-io/openapi/photoproduct-io-mcp-api-openapi.yml
- filename: photoproduct-io-register-api-openapi.yml
  format: yaml
  label: Photoproduct.io Register API
  slug: photoproduct-io-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproduct-io/openapi/photoproduct-io-register-api-openapi.yml
- filename: photoproduct-io-run-api-openapi.yml
  format: yaml
  label: Photoproduct.io Run API
  slug: photoproduct-io-run-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproduct-io/openapi/photoproduct-io-run-api-openapi.yml
- filename: photoproduct-io-x402-api-openapi.yml
  format: yaml
  label: Photoproduct.io X402 API
  slug: photoproduct-io-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproduct-io/openapi/photoproduct-io-x402-api-openapi.yml
- filename: photoproduct-io-top-up-api-openapi.yml
  format: yaml
  label: Photoproduct.io Top Up API
  slug: photoproduct-io-top-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/photoproduct-io/openapi/photoproduct-io-top-up-api-openapi.yml
consequence_counts:
  physical: 2
  read: 3
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Photoproduct.io Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/register
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /mcp
operation_count: 9
overview: 'Photoproduct.io exposes 9 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read, 4 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Photoproduct.io
provider_slug: photoproduct-io
slug: photoproduct-io-agentic-access
source_filename: photoproduct-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/photoproduct-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 3\n    acting: 6\n  by_consequence:\n    read: 3\n    physical: 2\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/job/{ref}\n  method: get\n  operationId: job\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/register\n  method: post\n  operationId: register\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/run\n  method: post\n  operationId: run\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/topup\n  method: post\n  operationId: topup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n\
  \      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402\n  method: get\n  operationId: x402Index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/catalog/{group}\n  method: get\n  operationId: x402Catalogue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/model/{model}\n  method: post\n  operationId: x402Model\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/{capability}\n  method: post\n\
  \  operationId: x402Capability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/photoproduct-io/agentic-access/photoproduct-io-agentic-access.yml
summary_line: 9 operations · 6 acting
tags:
- Company
- Artificial Intelligence
- Image Generation
- Video Generation
- Audio
- Text-to-Speech
- MCP
- x402
- Agentic Payments
- Generative AI
---
