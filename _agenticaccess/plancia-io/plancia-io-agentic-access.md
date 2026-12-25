---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 5
api_specs:
- filename: plancia-io-account-api-openapi.yml
  format: yaml
  label: Plancia Account API
  slug: plancia-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plancia-io/openapi/plancia-io-account-api-openapi.yml
- filename: plancia-io-clips-api-openapi.yml
  format: yaml
  label: Plancia Clips API
  slug: plancia-io-clips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plancia-io/openapi/plancia-io-clips-api-openapi.yml
- filename: plancia-io-jobs-api-openapi.yml
  format: yaml
  label: Plancia Jobs API
  slug: plancia-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plancia-io/openapi/plancia-io-jobs-api-openapi.yml
- filename: plancia-io-public-api-openapi.yml
  format: yaml
  label: Plancia Public API
  slug: plancia-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plancia-io/openapi/plancia-io-public-api-openapi.yml
- filename: plancia-io-translation-api-openapi.yml
  format: yaml
  label: Plancia Translation API
  slug: plancia-io-translation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plancia-io/openapi/plancia-io-translation-api-openapi.yml
consequence_counts:
  read: 5
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Plancia Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Plancia exposes 7 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Plancia
provider_slug: plancia-io
slug: plancia-io-agentic-access
source_filename: plancia-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/plancia-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 5\n    acting: 2\n  by_consequence:\n    read: 5\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/prezzi\n  method: get\n  operationId: getPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/saldo\n  method: get\n  operationId: getBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chiavi\n  method: get\n  operationId: listApiKeys\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/traduzioni\n  method: post\n  operationId: createTranslation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/clip\n  method: post\n  operationId: createClip\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{id}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{id}/file.mp4\n  method: get\n  operationId: downloadJobVideo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/plancia-io/agentic-access/plancia-io-agentic-access.yml
summary_line: 7 operations · 2 acting
tags:
- Company
- AI Video
- Video Generation
- Video Translation
- Lip Sync
- Dubbing
- Text to Video
- MCP
- Pay As You Go
---
