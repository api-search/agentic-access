---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: readyrack-io-gamma-api-openapi.yml
  format: yaml
  label: ReadyRack Gamma API
  slug: readyrack-io-gamma-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readyrack-io/openapi/readyrack-io-gamma-api-openapi.yml
- filename: readyrack-io-gpus-api-openapi.yml
  format: yaml
  label: ReadyRack Gpus API
  slug: readyrack-io-gpus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readyrack-io/openapi/readyrack-io-gpus-api-openapi.yml
- filename: readyrack-io-inference-api-openapi.yml
  format: yaml
  label: ReadyRack Inference API
  slug: readyrack-io-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readyrack-io/openapi/readyrack-io-inference-api-openapi.yml
- filename: readyrack-io-listings-api-openapi.yml
  format: yaml
  label: ReadyRack Listings API
  slug: readyrack-io-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readyrack-io/openapi/readyrack-io-listings-api-openapi.yml
- filename: readyrack-io-llm-apis-api-openapi.yml
  format: yaml
  label: ReadyRack Llm Apis API
  slug: readyrack-io-llm-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readyrack-io/openapi/readyrack-io-llm-apis-api-openapi.yml
- filename: readyrack-io-storage-api-openapi.yml
  format: yaml
  label: ReadyRack Storage API
  slug: readyrack-io-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readyrack-io/openapi/readyrack-io-storage-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ReadyRack Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'ReadyRack exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ReadyRack
provider_slug: readyrack-io
slug: readyrack-io-agentic-access
source_filename: readyrack-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: generated\nsource: openapi/readyrack-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/gpus\n  method: get\n  operationId: findGpu\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/inference\n  method: get\n  operationId: listInferencePrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/llm-apis\n  method: get\n  operationId: listLlmApiPrices\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/storage\n  method: get\n  operationId: listStoragePrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/listings\n  method: get\n  operationId: listMachines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/gamma/subnets\n  method: get\n  operationId: listGammaSubnets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/readyrack-io/agentic-access/readyrack-io-agentic-access.yml
summary_line: 6 operations
tags:
- GPU compute
- AI inference
- Storage
- LLM APIs
---
