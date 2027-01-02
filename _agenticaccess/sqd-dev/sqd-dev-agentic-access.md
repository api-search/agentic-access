---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 6
api_specs:
- filename: sqd-dev-datasets-api-openapi.yml
  format: yaml
  label: SQD Datasets API
  slug: sqd-dev-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sqd-dev/openapi/sqd-dev-datasets-api-openapi.yml
- filename: sqd-dev-streaming-api-openapi.yml
  format: yaml
  label: SQD Streaming API
  slug: sqd-dev-streaming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sqd-dev/openapi/sqd-dev-streaming-api-openapi.yml
consequence_counts:
  read: 6
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SQD Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'SQD exposes 8 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SQD
provider_slug: sqd-dev
slug: sqd-dev-agentic-access
source_filename: sqd-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/sqd-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 6\n    acting: 2\n  by_consequence:\n    read: 6\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /datasets\n  method: get\n  operationId: listDatasets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasets/{dataset}/metadata\n  method: get\n  operationId: getDatasetMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasets/{dataset}/head\n\
  \  method: get\n  operationId: getDatasetHead\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasets/{dataset}/finalized-head\n  method: get\n  operationId: getDatasetFinalizedHead\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasets/{dataset}/timestamps/{timestamp}/block\n  method: get\n  operationId: resolveTimestampToBlock\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasets/{dataset}/state\n  method: get\n  operationId: getDatasetState\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasets/{dataset}/stream\n  method: post\n  operationId: streamBlocks\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /datasets/{dataset}/finalized-stream\n  method: post\n  operationId: streamFinalizedBlocks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/sqd-dev/agentic-access/sqd-dev-agentic-access.yml
summary_line: 8 operations · 2 acting
tags:
- Blockchain
- Data
- Onchain
- Developers
---
