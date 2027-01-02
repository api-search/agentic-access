---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 7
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
  physical: 7
  read: 7
  write: 3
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
  path: /v1/transferJobs
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v1/transferJobs/{transferJobsId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/transferJobs/{transferJobsId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/transferJobs/{transferJobsId}:run
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/transferOperations/{transferOperationsId}:cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/transferOperations/{transferOperationsId}:pause
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/transferOperations/{transferOperationsId}:resume
operation_count: 17
overview: 'Google Cloud Transfer Service exposes 17 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read, 3 write, and 7 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Google Cloud Transfer Service
provider_slug: google-cloud-transfer-service
slug: google-cloud-transfer-service-agentic-access
source_filename: google-cloud-transfer-service-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/google-cloud-transfer-service-googleserviceaccounts-api-openapi.yml, openapi/google-cloud-transfer-service-projects-api-openapi.yml,\n  openapi/google-cloud-transfer-service-transferjobs-api-openapi.yml, openapi/google-cloud-transfer-service-transferoperations-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 7\n    acting: 10\n  by_consequence:\n    read: 7\n    write: 3\n    physical: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/googleServiceAccounts/{projectId}\n  method: get\n  operationId: storagetransfer.googleServiceAccounts.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/agentPools\n  method: post\n  operationId: storagetransfer.projects.agentPools.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/agentPools\n  method: get\n  operationId: storagetransfer.projects.agentPools.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/agentPools/{agentPoolsId}\n  method: get\n \
  \ operationId: storagetransfer.projects.agentPools.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/agentPools/{agentPoolsId}\n  method: delete\n  operationId: storagetransfer.projects.agentPools.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/agentPools/{agentPoolsId}\n  method: patch\n  operationId: storagetransfer.projects.agentPools.patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transferJobs/{transferJobsId}\n  method: get\n  operationId: storagetransfer.transferJobs.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transferJobs/{transferJobsId}\n  method: patch\n  operationId: storagetransfer.transferJobs.patch\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/transferJobs/{transferJobsId}\n  method: delete\n  operationId: storagetransfer.transferJobs.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transferJobs/{transferJobsId}:run\n  method: post\n  operationId: storagetransfer.transferJobs.run\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /v1/transferJobs\n  method: get\n  operationId: storagetransfer.transferJobs.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transferJobs\n  method: post\n  operationId: storagetransfer.transferJobs.create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transferOperations\n  method: get\n  operationId: storagetransfer.transferOperations.list\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transferOperations/{transferOperationsId}:cancel\n  method: post\n  operationId: storagetransfer.transferOperations.cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transferOperations/{transferOperationsId}:resume\n  method: post\n  operationId: storagetransfer.transferOperations.resume\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n\
  \    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transferOperations/{transferOperationsId}\n  method: get\n  operationId: storagetransfer.transferOperations.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transferOperations/{transferOperationsId}:pause\n  method: post\n  operationId: storagetransfer.transferOperations.pause\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/google-cloud-transfer-service/agentic-access/google-cloud-transfer-service-agentic-access.yml
summary_line: 17 operations · 10 acting
tags:
- Microsoft Azure
- Cloud Storage
- Data Transfer
- Migration
- S3
- Storage
- Google Cloud
---
