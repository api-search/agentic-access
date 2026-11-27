---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 4
api_specs:
- filename: convalytics-dev-ingest-api-openapi.yml
  format: yaml
  label: Convalytics Ingest API
  slug: convalytics-dev-ingest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convalytics-dev/openapi/convalytics-dev-ingest-api-openapi.yml
- filename: convalytics-dev-meta-api-openapi.yml
  format: yaml
  label: Convalytics Meta API
  slug: convalytics-dev-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convalytics-dev/openapi/convalytics-dev-meta-api-openapi.yml
- filename: convalytics-dev-provision-api-openapi.yml
  format: yaml
  label: Convalytics Provision API
  slug: convalytics-dev-provision-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convalytics-dev/openapi/convalytics-dev-provision-api-openapi.yml
- filename: convalytics-dev-verify-api-openapi.yml
  format: yaml
  label: Convalytics Verify API
  slug: convalytics-dev-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convalytics-dev/openapi/convalytics-dev-verify-api-openapi.yml
consequence_counts:
  physical: 1
  read: 4
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Convalytics Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/provision
operation_count: 7
overview: 'Convalytics exposes 7 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read, 2 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Convalytics
provider_slug: convalytics-dev
slug: convalytics-dev-agentic-access
source_filename: convalytics-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/convalytics-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    acting: 3\n    connected: 4\n  by_consequence:\n    write: 2\n    physical: 1\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /ingest\n  method: post\n  operationId: ingestEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ingest/batch\n  method: post\n  operationId: ingestBatch\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/provision\n  method: post\n  operationId: provisionProject\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /verify\n  method: get\n  operationId: verifyWriteKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: getLlmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /script.js\n  method: get\n  operationId: getTrackingScript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/convalytics-dev/agentic-access/convalytics-dev-agentic-access.yml
summary_line: 7 operations · 3 acting
tags:
- Company
- Analytics
- Product Analytics
- Web Analytics
- Convex
- Event Tracking
- MCP
- Developer Tools
---
