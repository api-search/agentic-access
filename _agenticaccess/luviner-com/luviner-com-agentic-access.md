---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 4
api_specs:
- filename: luviner-com-account-api-openapi.yml
  format: yaml
  label: Luviner Account API
  slug: luviner-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luviner-com/openapi/luviner-com-account-api-openapi.yml
- filename: luviner-com-catalog-api-openapi.yml
  format: yaml
  label: Luviner Catalog API
  slug: luviner-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luviner-com/openapi/luviner-com-catalog-api-openapi.yml
- filename: luviner-com-inference-api-openapi.yml
  format: yaml
  label: Luviner Inference API
  slug: luviner-com-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luviner-com/openapi/luviner-com-inference-api-openapi.yml
- filename: luviner-com-models-api-openapi.yml
  format: yaml
  label: Luviner Models API
  slug: luviner-com-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luviner-com/openapi/luviner-com-models-api-openapi.yml
- filename: luviner-com-synthetic-data-api-openapi.yml
  format: yaml
  label: Luviner Synthetic Data API
  slug: luviner-com-synthetic-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luviner-com/openapi/luviner-com-synthetic-data-api-openapi.yml
- filename: luviner-com-training-api-openapi.yml
  format: yaml
  label: Luviner Training API
  slug: luviner-com-training-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luviner-com/openapi/luviner-com-training-api-openapi.yml
consequence_counts:
  read: 4
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Luviner Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'Luviner exposes 12 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Luviner
provider_slug: luviner-com
slug: luviner-com-agentic-access
source_filename: luviner-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/luviner-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 4\n    acting: 8\n  by_consequence:\n    read: 4\n    write: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /engines\n  method: get\n  operationId: listEngines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /failure-modes\n  method: get\n  operationId: listFailureModes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /train/anomaly\n  method: post\n  operationId:\
  \ trainAnomaly\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /train/classifier\n  method: post\n  operationId: trainClassifier\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /predict/anomaly\n  method: post\n  operationId: predictAnomaly\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /predict\n  method: post\n  operationId: predict\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /root-cause\n  method: post\n  operationId: rootCause\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /synthetic/generate\n  method: post\n  operationId: generateSynthetic\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /synthetic/dataset\n  method: post\n  operationId: generateDataset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /models/{modelId}\n  method: get\n  operationId: getModel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /models/{modelId}\n  method: delete\n  operationId: deleteModel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/luviner-com/agentic-access/luviner-com-agentic-access.yml
summary_line: 12 operations · 8 acting
tags:
- Security
- Bot Protection
- Self-Hosted
- Web Security
- Italy
---
