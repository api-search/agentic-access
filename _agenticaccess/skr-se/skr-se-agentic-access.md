---
acting_count: 0
action_class_counts:
  connected: 18
api_specs:
- filename: skr-se-dataset-api-openapi.yml
  format: yaml
  label: Sveriges Kommuner och Regioner Dataset API
  slug: skr-se-dataset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skr-se/openapi/skr-se-dataset-api-openapi.yml
- filename: skr-se-datasets-api-openapi.yml
  format: yaml
  label: Sveriges Kommuner och Regioner Datasets API
  slug: skr-se-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skr-se/openapi/skr-se-datasets-api-openapi.yml
consequence_counts:
  read: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Sveriges Kommuner och Regioner Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 18
overview: 'Sveriges Kommuner och Regioner exposes 18 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Sveriges Kommuner och Regioner
provider_slug: skr-se
slug: skr-se-agentic-access
source_filename: skr-se-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/skr-se-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    connected: 18\n  by_consequence:\n    read: 18\n  human_in_the_loop_required: 0\noperations:\n- path: /dataset/02e32240-6f88-4505-8d4c-c9db988615b3\n  method: get\n  operationId: datasetQuery_02e32240\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataset/088de648-dd7b-45cd-9a02-f0a6c7b88b5c\n  method: get\n  operationId: datasetQuery_088de648\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /dataset/13e89a69-b7d7-443f-9944-5f936b8a1959\n  method: get\n  operationId: datasetQuery_13e89a69\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataset/31ec9c5e-a68d-43d9-8f7e-cd25a610513e\n  method: get\n  operationId: datasetQuery_31ec9c5e\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataset/46552a39-4b37-4c21-91ca-059fda9952e1\n  method: get\n  operationId: datasetQuery_46552a39\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataset/49f35cb0-e403-4a79-b4cc-32b8505a95e2\n  method: get\n  operationId: datasetQuery_49f35cb0\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /dataset/4c544014-8e8f-4832-ab8e-6e787d383752\n  method: get\n  operationId: datasetQuery_4c544014\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataset/50f1d702-02b4-4742-a98c-65323dd7680a\n  method: get\n  operationId: datasetQuery_50f1d702\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataset/59f771c5-b8ff-4d36-8f47-fda57ad385f9\n  method: get\n  operationId: datasetQuery_59f771c5\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataset/5bec38f5-8f47-400e-853b-9b83b2022afd\n  method: get\n  operationId: datasetQuery_5bec38f5\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /dataset/7f9eddf5-b352-482d-9bab-2016049f7d8d\n  method: get\n  operationId: datasetQuery_7f9eddf5\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataset/89b3ec78-42a3-41d2-af37-11477968dfd1\n  method: get\n  operationId: datasetQuery_89b3ec78\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataset/9551d936-51f6-4ec4-8c0d-efd1c69b07f5\n  method: get\n  operationId: datasetQuery_9551d936\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataset/aa79a1a7-14f9-4020-b48f-5ed25d527471\n  method: get\n  operationId: datasetQuery_aa79a1a7\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataset/c0ccbed3-78fe-491b-9451-4e3dc78d01f0\n  method: get\n  operationId: datasetQuery_c0ccbed3\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataset/c4d94bb8-1464-49f2-ae47-b2061a574bd6\n  method: get\n  operationId: datasetQuery_c4d94bb8\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataset/d4b6cb83-66c1-4a16-afc2-15f6faa58327\n  method: get\n  operationId: datasetQuery_d4b6cb83\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataset/ed60ba69-f267-4b63-9f62-840342ba29f6\n  method: get\n  operationId: datasetQuery_ed60ba69\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/skr-se/agentic-access/skr-se-agentic-access.yml
summary_line: 18 operations
tags:
- Company
- Government
- Local Government
- Open Data
- Sweden
- Public Sector
- Statistics
- Healthcare
---
