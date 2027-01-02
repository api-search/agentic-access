---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 7
api_specs:
- filename: resolvemesh-com-billing-api-openapi.yml
  format: yaml
  label: ResolveMesh Billing API
  slug: resolvemesh-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvemesh-com/openapi/resolvemesh-com-billing-api-openapi.yml
- filename: resolvemesh-com-compatibility-intelligence-api-openapi.yml
  format: yaml
  label: ResolveMesh Compatibility intelligence API
  slug: resolvemesh-com-compatibility-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvemesh-com/openapi/resolvemesh-com-compatibility-intelligence-api-openapi.yml
- filename: resolvemesh-com-demand-intelligence-api-openapi.yml
  format: yaml
  label: ResolveMesh Demand intelligence API
  slug: resolvemesh-com-demand-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvemesh-com/openapi/resolvemesh-com-demand-intelligence-api-openapi.yml
- filename: resolvemesh-com-operations-api-openapi.yml
  format: yaml
  label: ResolveMesh Operations API
  slug: resolvemesh-com-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvemesh-com/openapi/resolvemesh-com-operations-api-openapi.yml
- filename: resolvemesh-com-resolution-api-openapi.yml
  format: yaml
  label: ResolveMesh Resolution API
  slug: resolvemesh-com-resolution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvemesh-com/openapi/resolvemesh-com-resolution-api-openapi.yml
consequence_counts:
  physical: 1
  read: 7
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ResolveMesh Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing/checkout
operation_count: 11
overview: 'ResolveMesh exposes 11 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read, 3 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ResolveMesh
provider_slug: resolvemesh-com
slug: resolvemesh-com-agentic-access
source_filename: resolvemesh-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/resolvemesh-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    acting: 4\n    connected: 7\n  by_consequence:\n    write: 3\n    physical: 1\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/resolutions\n  method: post\n  operationId: createResolution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/outcomes\n  method: post\n  operationId: reportOutcome\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/checkout\n  method: post\n  operationId: createCheckoutSession\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/portal\n  method: post\n  operationId: createBillingPortalSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/gap-clusters\n  method: get\n  operationId: listGapClusters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/compatibility\n  method: get\n  operationId: getCompatibility\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/compatibility-changes\n  method: get\n  operationId: listCompatibilityChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/compatibility-changes/{changeId}\n  method: get\n  operationId: getCompatibilityChange\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/gap-clusters/{gapClusterId}\n  method: get\n\
  \  operationId: getGapCluster\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /healthz\n  method: get\n  operationId: getLiveness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /readyz\n  method: get\n  operationId: getReadiness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/resolvemesh-com/agentic-access/resolvemesh-com-agentic-access.yml
summary_line: 11 operations · 4 acting
tags:
- Artificial Intelligence
- Capability Routing
- Integration
- Compatibility
- Open Source
---
