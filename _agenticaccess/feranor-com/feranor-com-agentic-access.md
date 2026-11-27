---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 8
api_specs:
- filename: feranor-com-administration-api-openapi.yml
  format: yaml
  label: Feranor Administration API
  slug: feranor-com-administration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feranor-com/openapi/feranor-com-administration-api-openapi.yml
- filename: feranor-com-health-api-openapi.yml
  format: yaml
  label: Feranor Health API
  slug: feranor-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feranor-com/openapi/feranor-com-health-api-openapi.yml
- filename: feranor-com-keys-api-openapi.yml
  format: yaml
  label: Feranor Keys API
  slug: feranor-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feranor-com/openapi/feranor-com-keys-api-openapi.yml
- filename: feranor-com-operations-api-openapi.yml
  format: yaml
  label: Feranor Operations API
  slug: feranor-com-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feranor-com/openapi/feranor-com-operations-api-openapi.yml
consequence_counts:
  read: 8
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Feranor Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'Feranor exposes 13 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Feranor
provider_slug: feranor-com
slug: feranor-com-agentic-access
source_filename: feranor-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-07'\nmethod: generated\nsource: openapi/feranor-com-sidecar-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    acting: 5\n    connected: 8\n  by_consequence:\n    write: 5\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/encrypt\n  method: post\n  operationId: encrypt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/decrypt\n  method: post\n  operationId: decrypt\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sign\n  method: post\n  operationId: sign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verify\n  method: post\n  operationId: verify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/inspect\n  method: post\n  operationId: inspect\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/recipient\n  method: get\n  operationId: getRecipient\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signer\n  method: get\n  operationId: getSigner\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/co-signer\n  method: get\n  operationId: getCoSigner\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/version\n  method: get\n  operationId: getVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations\n  method: get\n  operationId: getOperations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/logs\n  method: get\n  operationId: getLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health/live\n  method: get\n  operationId: getLiveness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health/ready\n  method: get\n  operationId: getReadiness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/feranor-com/agentic-access/feranor-com-agentic-access.yml
summary_line: 13 operations · 5 acting
tags:
- Security
- Encryption
- Post-Quantum
- Consulting
- Artificial Intelligence
---
