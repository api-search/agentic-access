---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 9
api_specs:
- filename: google-cloud-data-fusion-projects-api-openapi.yml
  format: yaml
  label: Google Cloud Data Fusion Cloud Data Fusion Projects API
  slug: google-cloud-data-fusion-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-data-fusion/openapi/google-cloud-data-fusion-projects-api-openapi.yml
consequence_counts:
  read: 9
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Google Cloud Data Fusion Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 19
overview: 'Google Cloud Data Fusion exposes 19 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 10 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Google Cloud Data Fusion
provider_slug: google-cloud-data-fusion
slug: google-cloud-data-fusion-agentic-access
source_filename: google-cloud-data-fusion-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/google-cloud-data-fusion-projects-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 9\n    acting: 10\n  by_consequence:\n    read: 9\n    write: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/projects/{projectsId}/locations\n  method: get\n  operationId: datafusion.projects.locations.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/locations/{locationsId}\n  method: get\n  operationId: datafusion.projects.locations.get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/locations/{locationsId}/operations\n  method: get\n  operationId: datafusion.projects.locations.operations.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/locations/{locationsId}/operations/{operationsId}:cancel\n  method: post\n  operationId: datafusion.projects.locations.operations.cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/locations/{locationsId}/operations/{operationsId}\n  method: get\n  operationId: datafusion.projects.locations.operations.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/locations/{locationsId}/operations/{operationsId}\n  method: delete\n  operationId: datafusion.projects.locations.operations.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/locations/{locationsId}/instances/{instancesId}:setIamPolicy\n\
  \  method: post\n  operationId: datafusion.projects.locations.instances.setIamPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/locations/{locationsId}/instances/{instancesId}\n  method: delete\n  operationId: datafusion.projects.locations.instances.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/locations/{locationsId}/instances/{instancesId}\n\
  \  method: get\n  operationId: datafusion.projects.locations.instances.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/locations/{locationsId}/instances/{instancesId}\n  method: patch\n  operationId: datafusion.projects.locations.instances.patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/locations/{locationsId}/instances/{instancesId}:testIamPermissions\n  method: post\n  operationId: datafusion.projects.locations.instances.testIamPermissions\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/locations/{locationsId}/instances\n  method: post\n  operationId: datafusion.projects.locations.instances.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/locations/{locationsId}/instances\n  method: get\n  operationId: datafusion.projects.locations.instances.list\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/locations/{locationsId}/instances/{instancesId}:restart\n  method: post\n  operationId: datafusion.projects.locations.instances.restart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/locations/{locationsId}/instances/{instancesId}:getIamPolicy\n  method: get\n  operationId: datafusion.projects.locations.instances.getIamPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/locations/{locationsId}/instances/{instancesId}/dnsPeerings\n  method: post\n  operationId: datafusion.projects.locations.instances.dnsPeerings.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/locations/{locationsId}/instances/{instancesId}/dnsPeerings\n  method: get\n  operationId: datafusion.projects.locations.instances.dnsPeerings.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/locations/{locationsId}/instances/{instancesId}/dnsPeerings/{dnsPeeringsId}\n\
  \  method: delete\n  operationId: datafusion.projects.locations.instances.dnsPeerings.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/locations/{locationsId}/versions\n  method: get\n  operationId: datafusion.projects.locations.versions.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/google-cloud-data-fusion/agentic-access/google-cloud-data-fusion-agentic-access.yml
summary_line: 19 operations · 10 acting
tags:
- Data Integration
- Data Pipeline
- ETL
- Google Cloud
- ELT
- CDAP
---
