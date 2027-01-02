---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 6
api_specs:
- filename: texelai-billing-api-api-openapi.yml
  format: yaml
  label: Texel.ai Billing API
  slug: texelai-billing-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texelai/openapi/texelai-billing-api-api-openapi.yml
- filename: texelai-billing-api-openapi.yml
  format: yaml
  label: Texel.ai Billing API
  slug: texelai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texelai/openapi/texelai-billing-api-openapi.yml
- filename: texelai-billing-examples-api-openapi.yml
  format: yaml
  label: Texel.ai Billing Examples API
  slug: texelai-billing-examples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texelai/openapi/texelai-billing-examples-api-openapi.yml
- filename: texelai-image-generation-api-openapi.yml
  format: yaml
  label: Texel.ai Image Generation API
  slug: texelai-image-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texelai/openapi/texelai-image-generation-api-openapi.yml
- filename: texelai-status-checks-api-api-openapi.yml
  format: yaml
  label: Texel.ai Status Checks API
  slug: texelai-status-checks-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texelai/openapi/texelai-status-checks-api-api-openapi.yml
- filename: texelai-status-checks-api-openapi.yml
  format: yaml
  label: Texel.ai Status Checks API
  slug: texelai-status-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texelai/openapi/texelai-status-checks-api-openapi.yml
- filename: texelai-status-checks-examples-api-openapi.yml
  format: yaml
  label: Texel.ai Status Checks Examples API
  slug: texelai-status-checks-examples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texelai/openapi/texelai-status-checks-examples-api-openapi.yml
- filename: texelai-video-generation-api-openapi.yml
  format: yaml
  label: Texel.ai Video Generation API
  slug: texelai-video-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texelai/openapi/texelai-video-generation-api-openapi.yml
- filename: texelai-video-processing-api-api-openapi.yml
  format: yaml
  label: Texel.ai Video Processing API
  slug: texelai-video-processing-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texelai/openapi/texelai-video-processing-api-api-openapi.yml
- filename: texelai-video-processing-api-openapi.yml
  format: yaml
  label: Texel.ai Video Processing API
  slug: texelai-video-processing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texelai/openapi/texelai-video-processing-api-openapi.yml
- filename: texelai-video-processing-examples-api-openapi.yml
  format: yaml
  label: Texel.ai Video Processing Examples API
  slug: texelai-video-processing-examples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/texelai/openapi/texelai-video-processing-examples-api-openapi.yml
consequence_counts:
  read: 6
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Texel.ai Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'Texel.ai exposes 14 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Texel.ai
provider_slug: texelai
slug: texelai-agentic-access
source_filename: texelai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/texelai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 6\n    acting: 8\n  by_consequence:\n    read: 6\n    write: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/lipsync/status/{job_id}\n  method: get\n  operationId: get_lipsync_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lipsync/get_url/{job_id}\n  method: get\n  operationId: get_lipsync_url\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lipsync/run_lipsync\n\
  \  method: post\n  operationId: run_lipsync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sd_server/txt2img\n  method: post\n  operationId: text_to_image\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sd_server/img2img\n  method: post\n  operationId: image_to_image\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/sd_server/extra-single-image\n  method: post\n  operationId: extra_single_image\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sd_server/txt2vid\n  method: post\n  operationId: text_to_video\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sd_server/img2vid\n  method: post\n  operationId: image_to_video\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sd_server/status/{job_id}/{model_type}\n  method: get\n  operationId: get_generation_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/video_encoder/status/{job_id}\n  method: get\n  operationId: get_video_processing_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/video_encoder/status_client_id/{client_id}\n  method: get\n  operationId: get_video_processing_status_by_client_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/video_encoder/cancel/{task_id}\n  method: post\n  operationId: cancel_video_processing_task\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/video_encoder/encode\n  method: post\n  operationId: process_video\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/usage\n  method: get\n  operationId: get_usage_v1_billing_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/texelai/agentic-access/texelai-agentic-access.yml
summary_line: 14 operations · 8 acting
tags:
- Media Generation
- AI APIs
- Image Processing
- Video Processing
- Audio Processing
- Y Combinator
---
