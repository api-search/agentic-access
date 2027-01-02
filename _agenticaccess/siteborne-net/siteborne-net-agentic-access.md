---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 6
api_specs:
- filename: siteborne-net-benchmarks-api-openapi.yml
  format: yaml
  label: SITEBORNE Network Benchmarks API
  slug: siteborne-net-benchmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siteborne-net/openapi/siteborne-net-benchmarks-api-openapi.yml
- filename: siteborne-net-catalog-api-openapi.yml
  format: yaml
  label: SITEBORNE Network Catalog API
  slug: siteborne-net-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siteborne-net/openapi/siteborne-net-catalog-api-openapi.yml
- filename: siteborne-net-health-api-openapi.yml
  format: yaml
  label: SITEBORNE Network Health API
  slug: siteborne-net-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siteborne-net/openapi/siteborne-net-health-api-openapi.yml
- filename: siteborne-net-paid-services-api-openapi.yml
  format: yaml
  label: SITEBORNE Network Paid Services API
  slug: siteborne-net-paid-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siteborne-net/openapi/siteborne-net-paid-services-api-openapi.yml
- filename: siteborne-net-ready-api-openapi.yml
  format: yaml
  label: SITEBORNE Network Ready API
  slug: siteborne-net-ready-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siteborne-net/openapi/siteborne-net-ready-api-openapi.yml
- filename: siteborne-net-release-3-candidate-services-api-openapi.yml
  format: yaml
  label: SITEBORNE Network Release 3 Candidate Services API
  slug: siteborne-net-release-3-candidate-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siteborne-net/openapi/siteborne-net-release-3-candidate-services-api-openapi.yml
- filename: siteborne-net-schemas-api-openapi.yml
  format: yaml
  label: SITEBORNE Network Schemas API
  slug: siteborne-net-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siteborne-net/openapi/siteborne-net-schemas-api-openapi.yml
- filename: siteborne-net-services-api-openapi.yml
  format: yaml
  label: SITEBORNE Network Services API
  slug: siteborne-net-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siteborne-net/openapi/siteborne-net-services-api-openapi.yml
consequence_counts:
  read: 6
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SITEBORNE Network Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'SITEBORNE Network exposes 14 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SITEBORNE Network
provider_slug: siteborne-net
slug: siteborne-net-agentic-access
source_filename: siteborne-net-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/siteborne-net-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    acting: 8\n    connected: 6\n  by_consequence:\n    write: 8\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /v2/company/evidence-graph\n  method: post\n  operationId: companyEvidenceGraphV2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/web/context\n  method: post\n  operationId: webContextVerifiedV2\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/document/evidence-json\n  method: post\n  operationId: documentEvidenceJsonV2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/verify/agent-output\n  method: post\n  operationId: verifyAgentOutputV2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/company/evidence-graph\n\
  \  method: post\n  operationId: companyEvidenceGraphV3\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/web/context\n  method: post\n  operationId: webContextVerifiedV3\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/document/evidence-json\n  method: post\n  operationId: documentEvidenceJsonV3\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n  \
  \    - abnormal\n      - high-value\n    audit: required\n- path: /v3/verify/agent-output\n  method: post\n  operationId: verifyAgentOutputV3\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ready\n  method: get\n  operationId: ready\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog\n  method: get\n  operationId: catalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /schemas\n  method: get\n  operationId: schemas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /benchmarks\n  method: get\n  operationId: benchmarks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /services/{service_id}\n  method: get\n  operationId: serviceMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/siteborne-net/agentic-access/siteborne-net-agentic-access.yml
summary_line: 14 operations · 8 acting
tags:
- Contracts
- Schema
- Documentation
- Autonomous Systems
- Developer Platform
- Networks
- Machine-Discovery
---
