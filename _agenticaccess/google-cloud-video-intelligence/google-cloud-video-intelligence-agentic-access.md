---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 3
api_specs:
- filename: google-cloud-video-intelligence-operations-api-openapi.yml
  format: yaml
  label: Google Cloud Video Intelligence Operations API
  slug: google-cloud-video-intelligence-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-video-intelligence/openapi/google-cloud-video-intelligence-operations-api-openapi.yml
- filename: google-cloud-video-intelligence-projects-api-openapi.yml
  format: yaml
  label: Google Cloud Video Intelligence Cloud Video Intelligence Projects API
  slug: google-cloud-video-intelligence-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-video-intelligence/openapi/google-cloud-video-intelligence-projects-api-openapi.yml
- filename: google-cloud-video-intelligence-videos-api-openapi.yml
  format: yaml
  label: Google Cloud Video Intelligence Cloud Video Intelligence Videos API
  slug: google-cloud-video-intelligence-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-video-intelligence/openapi/google-cloud-video-intelligence-videos-api-openapi.yml
consequence_counts:
  read: 3
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Google Cloud Video Intelligence Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Google Cloud Video Intelligence exposes 8 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Google Cloud Video Intelligence
provider_slug: google-cloud-video-intelligence
slug: google-cloud-video-intelligence-agentic-access
source_filename: google-cloud-video-intelligence-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/google-cloud-video-intelligence-operations-api-openapi.yml, openapi/google-cloud-video-intelligence-projects-api-openapi.yml,\n  openapi/google-cloud-video-intelligence-videos-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    acting: 5\n    connected: 3\n  by_consequence:\n    write: 5\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/operations/projects/{projectsId}/locations/{locationsId}/operations/{operationsId}:cancel\n  method: post\n  operationId: videointelligence.operations.projects.locations.operations.cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n\
  \    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/operations/projects/{projectsId}/locations/{locationsId}/operations/{operationsId}\n  method: get\n  operationId: videointelligence.operations.projects.locations.operations.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/operations/projects/{projectsId}/locations/{locationsId}/operations/{operationsId}\n  method: delete\n  operationId: videointelligence.operations.projects.locations.operations.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n   \
  \ audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/locations/{locationsId}/operations/{operationsId}\n  method: delete\n  operationId: videointelligence.projects.locations.operations.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/locations/{locationsId}/operations/{operationsId}\n  method: get\n  operationId: videointelligence.projects.locations.operations.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectsId}/locations/{locationsId}/operations/{operationsId}:cancel\n  method: post\n  operationId: videointelligence.projects.locations.operations.cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectsId}/locations/{locationsId}/operations\n  method: get\n  operationId: videointelligence.projects.locations.operations.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/videos:annotate\n  method: post\n  operationId: videointelligence.videos.annotate\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - https://www.googleapis.com/auth/cloud-platform\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/google-cloud-video-intelligence/agentic-access/google-cloud-video-intelligence-agentic-access.yml
summary_line: 8 operations · 5 acting
tags:
- Content Moderation
- Google Cloud
- Machine Learning
- Object Detection
- Video Analysis
- Video Intelligence
---
