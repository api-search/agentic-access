---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 6
api_specs:
- filename: computeportal-io-catalog-api-openapi.yml
  format: yaml
  label: ComputePortal Catalog API
  slug: computeportal-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/computeportal-io/openapi/computeportal-io-catalog-api-openapi.yml
- filename: computeportal-io-health-api-openapi.yml
  format: yaml
  label: ComputePortal Health API
  slug: computeportal-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/computeportal-io/openapi/computeportal-io-health-api-openapi.yml
- filename: computeportal-io-metrics-api-openapi.yml
  format: yaml
  label: ComputePortal Metrics API
  slug: computeportal-io-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/computeportal-io/openapi/computeportal-io-metrics-api-openapi.yml
- filename: computeportal-io-services-api-openapi.yml
  format: yaml
  label: ComputePortal Services API
  slug: computeportal-io-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/computeportal-io/openapi/computeportal-io-services-api-openapi.yml
- filename: computeportal-io-users-api-openapi.yml
  format: yaml
  label: ComputePortal Users API
  slug: computeportal-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/computeportal-io/openapi/computeportal-io-users-api-openapi.yml
- filename: computeportal-io-x402-api-openapi.yml
  format: yaml
  label: ComputePortal X402 API
  slug: computeportal-io-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/computeportal-io/openapi/computeportal-io-x402-api-openapi.yml
consequence_counts:
  physical: 1
  read: 6
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ComputePortal Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/services
operation_count: 9
overview: 'ComputePortal exposes 9 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read, 2 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ComputePortal
provider_slug: computeportal-io
slug: computeportal-io-agentic-access
source_filename: computeportal-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/computeportal-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 6\n    acting: 3\n  by_consequence:\n    read: 6\n    physical: 1\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog\n  method: get\n  operationId: listCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/services\n  method: post\n\
  \  operationId: createService\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/services\n  method: get\n  operationId: listServices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/services/{name}\n  method: get\n  operationId: getService\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/services/{name}\n  method: delete\n  operationId: deleteService\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/pricing\n  method: get\n  operationId: getX402Pricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/metrics/deploy-latency\n  method: get\n  operationId: getDeployLatencyMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/users/redeem\n  method: post\n  operationId: redeemInvitation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/computeportal-io/agentic-access/computeportal-io-agentic-access.yml
summary_line: 9 operations · 3 acting
tags:
- Company
- Compute
- GPU
- Cloud Infrastructure
- Deployment
- MCP
- AI Agents
- x402
---
