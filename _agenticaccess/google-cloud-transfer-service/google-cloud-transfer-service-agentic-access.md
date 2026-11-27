---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 4
api_specs:
- filename: google-cloud-transfer-service-projects-api-openapi.yml
  format: yaml
  label: Google Cloud Transfer Service Cloud Transfer Service Projects API
  slug: google-cloud-transfer-service-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-transfer-service/openapi/google-cloud-transfer-service-projects-api-openapi.yml
- filename: google-cloud-transfer-service-googleserviceaccounts-api-openapi.yml
  format: yaml
  label: Google Cloud Transfer Service Google Service Accounts API
  slug: google-cloud-transfer-service-googleserviceaccounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-transfer-service/openapi/google-cloud-transfer-service-googleserviceaccounts-api-openapi.yml
- filename: google-cloud-transfer-service-transferjobs-api-openapi.yml
  format: yaml
  label: Google Cloud Transfer Service Transfer Jobs API
  slug: google-cloud-transfer-service-transferjobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-transfer-service/openapi/google-cloud-transfer-service-transferjobs-api-openapi.yml
- filename: google-cloud-transfer-service-transferoperations-api-openapi.yml
  format: yaml
  label: Google Cloud Transfer Service Transfer Operations API
  slug: google-cloud-transfer-service-transferoperations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-transfer-service/openapi/google-cloud-transfer-service-transferoperations-api-openapi.yml
consequence_counts:
  physical: 4
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Google Cloud Transfer Service Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /projects/{projectId}/agentPools
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /transferJobs
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /transferJobs/{jobName}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /transferJobs/{jobName}:run
operation_count: 8
overview: 'Google Cloud Transfer Service exposes 8 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Google Cloud Transfer Service
provider_slug: google-cloud-transfer-service
slug: google-cloud-transfer-service-agentic-access
source_filename: google-cloud-transfer-service-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/storage-transfer-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 4\n    acting: 4\n  by_consequence:\n    read: 4\n    physical: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /transferJobs\n  method: get\n  operationId: listTransferJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transferJobs\n  method: post\n  operationId: createTransferJob\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n\
  \      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transferJobs/{jobName}\n  method: get\n  operationId: getTransferJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transferJobs/{jobName}\n  method: patch\n  operationId: updateTransferJob\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transferJobs/{jobName}:run\n  method: post\n  operationId: runTransferJob\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transferOperations\n  method: get\n  operationId: listTransferOperations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/agentPools\n  method: get\n  operationId: listAgentPools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects/{projectId}/agentPools\n  method: post\n  operationId: createAgentPool\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/google-cloud-transfer-service/agentic-access/google-cloud-transfer-service-agentic-access.yml
summary_line: 8 operations · 4 acting
tags:
- Microsoft Azure
- Cloud Storage
- Data Transfer
- Migration
- S3
- Storage
- Google Cloud
---
