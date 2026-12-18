---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 5
api_specs:
- filename: digitalcarbon-ping-api-openapi.yml
  format: yaml
  label: DigitalCarbon Ping API
  slug: digitalcarbon-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digitalcarbon/openapi/digitalcarbon-ping-api-openapi.yml
- filename: digitalcarbon-v0-beta-api-openapi.yml
  format: yaml
  label: DigitalCarbon V0 Beta API
  slug: digitalcarbon-v0-beta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digitalcarbon/openapi/digitalcarbon-v0-beta-api-openapi.yml
- filename: digitalcarbon-v1-beta-api-openapi.yml
  format: yaml
  label: DigitalCarbon V1 Beta API
  slug: digitalcarbon-v1-beta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digitalcarbon/openapi/digitalcarbon-v1-beta-api-openapi.yml
consequence_counts:
  read: 5
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: DigitalCarbon Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'DigitalCarbon exposes 9 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: DigitalCarbon
provider_slug: digitalcarbon
slug: digitalcarbon-agentic-access
source_filename: digitalcarbon-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: generated\nsource: openapi/digitalcarbon-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 5\n    acting: 4\n  by_consequence:\n    read: 5\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /ping\n  method: get\n  operationId: ping_ping_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0-beta/generate-video\n  method: post\n  operationId: generate_video_v0_beta_generate_video_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0-beta/generate-video/{job_id}/status\n  method: get\n  operationId: generate_video_status_v0_beta_generate_video__job_id__status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0-beta/generate-video/{job_id}/results\n  method: get\n  operationId: generate_video_results_v0_beta_generate_video__job_id__results_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0-beta/generate-video/{job_id}/results/upload-video\n  method: post\n  operationId: upload_video_result_v0_beta_generate_video__job_id__results_upload_video_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1-beta/generate-video\n  method: post\n  operationId: generate_video_v1_beta_generate_video_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1-beta/generate-video/{job_id}/status\n  method: get\n  operationId: generate_video_status_v1_beta_generate_video__job_id__status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1-beta/generate-video/{job_id}/results\n  method: get\n  operationId: generate_video_results_v1_beta_generate_video__job_id__results_get\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1-beta/generate-video/{job_id}/results/upload-video\n  method: post\n  operationId: upload_video_result_v1_beta_generate_video__job_id__results_upload_video_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/digitalcarbon/agentic-access/digitalcarbon-agentic-access.yml
summary_line: 9 operations · 4 acting
tags:
- Company
- Gaussian Splatting
- 3D
- Artificial Intelligence
- Video Generation
- Computer Vision
- Digital Twins
---
