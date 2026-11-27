---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 13
api_specs:
- filename: gulltoppr-dev-chains-api-openapi.yml
  format: yaml
  label: gulltoppr Chains API
  slug: gulltoppr-dev-chains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gulltoppr-dev/openapi/gulltoppr-dev-chains-api-openapi.yml
- filename: gulltoppr-dev-contracts-api-openapi.yml
  format: yaml
  label: gulltoppr Contracts API
  slug: gulltoppr-dev-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gulltoppr-dev/openapi/gulltoppr-dev-contracts-api-openapi.yml
- filename: gulltoppr-dev-names-api-openapi.yml
  format: yaml
  label: gulltoppr Names API
  slug: gulltoppr-dev-names-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gulltoppr-dev/openapi/gulltoppr-dev-names-api-openapi.yml
- filename: gulltoppr-dev-ops-api-openapi.yml
  format: yaml
  label: gulltoppr Ops API
  slug: gulltoppr-dev-ops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gulltoppr-dev/openapi/gulltoppr-dev-ops-api-openapi.yml
- filename: gulltoppr-dev-registry-api-openapi.yml
  format: yaml
  label: gulltoppr Registry API
  slug: gulltoppr-dev-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gulltoppr-dev/openapi/gulltoppr-dev-registry-api-openapi.yml
- filename: gulltoppr-dev-transactions-api-openapi.yml
  format: yaml
  label: gulltoppr Transactions API
  slug: gulltoppr-dev-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gulltoppr-dev/openapi/gulltoppr-dev-transactions-api-openapi.yml
consequence_counts:
  read: 13
  safety-critical: 1
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: gulltoppr Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/{chain}/{address}/prepare
operation_count: 17
overview: 'gulltoppr exposes 17 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read, 3 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: gulltoppr
provider_slug: gulltoppr-dev
slug: gulltoppr-dev-agentic-access
source_filename: gulltoppr-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/gulltoppr-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 13\n    acting: 4\n  by_consequence:\n    read: 13\n    write: 3\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /\n  method: get\n  operationId: discovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId:\
  \ openapi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: llmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/metrics\n  method: get\n  operationId: metrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chains\n  method: get\n  operationId: chains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lookup/{selector}\n  method: get\n  operationId: lookupSelector\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/registry/stats\n  method: get\n  operationId: registryStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/registry/export\n  method: get\n  operationId: exportRegistry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{chain}/{address}/abi\n  method: get\n  operationId: resolveAbi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{chain}/{address}/read\n  method: post\n  operationId: readContract\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/{chain}/{address}/encode\n  method: post\n  operationId: encodeCall\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{chain}/simulate\n  method: post\n  operationId: simulate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{chain}/{address}/prepare\n  method: post\n  operationId: prepareTx\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required:\
  \ true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/{chain}/tx/{hash}\n  method: get\n  operationId: decodeTx\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{chain}/name/{name}\n  method: get\n  operationId: resolveNameForward\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{chain}/name/by-address/{address}\n  method: get\n  operationId: resolveNameReverse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/gulltoppr-dev/agentic-access/gulltoppr-dev-agentic-access.yml
summary_line: 17 operations · 4 acting · 1 human-in-the-loop
tags:
- Blockchain
- Smart Contracts
- Artificial Intelligence
- EVM
---
