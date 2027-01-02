---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 3
api_specs:
- filename: upsampler-com-files-api-openapi.yml
  format: yaml
  label: Upsampler Files API
  slug: upsampler-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsampler-com/openapi/upsampler-com-files-api-openapi.yml
- filename: upsampler-com-image-upscale-api-openapi.yml
  format: yaml
  label: Upsampler Image upscale API
  slug: upsampler-com-image-upscale-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsampler-com/openapi/upsampler-com-image-upscale-api-openapi.yml
- filename: upsampler-com-jobs-api-openapi.yml
  format: yaml
  label: Upsampler Jobs API
  slug: upsampler-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsampler-com/openapi/upsampler-com-jobs-api-openapi.yml
- filename: upsampler-com-utilities-api-openapi.yml
  format: yaml
  label: Upsampler Utilities API
  slug: upsampler-com-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsampler-com/openapi/upsampler-com-utilities-api-openapi.yml
- filename: upsampler-com-video-upscale-api-openapi.yml
  format: yaml
  label: Upsampler Video upscale API
  slug: upsampler-com-video-upscale-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsampler-com/openapi/upsampler-com-video-upscale-api-openapi.yml
consequence_counts:
  read: 3
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Upsampler Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 24
overview: 'Upsampler exposes 24 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 21 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Upsampler
provider_slug: upsampler-com
slug: upsampler-com-agentic-access
source_filename: upsampler-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/upsampler-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 24\n  by_action_class:\n    acting: 21\n    connected: 3\n  by_consequence:\n    write: 21\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v2/image/upscale/recommend\n  method: post\n  operationId: recommendImageUpscale\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/video/upscale/recommend\n  method: post\n  operationId: recommendVideoUpscale\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/video/upscale/auto\n  method: post\n  operationId: upscaleVideo_auto\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/image/upscale/auto\n  method: post\n  operationId: upscaleImage_auto\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/v2/image/upscale/flux\n  method: post\n  operationId: upscaleImage_flux\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/image/upscale/gan\n  method: post\n  operationId: upscaleImage_gan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/image/upscale/seedvr2\n  method: post\n  operationId: upscaleImage_seedvr2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/image/upscale/stable-diffusion\n  method: post\n  operationId: upscaleImage_stable_diffusion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/image/upscale/seed-vr-2\n  method: post\n  operationId: upscaleImage_seed_vr_2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/image/upscale/seed-vr-2-large\n  method: post\n  operationId: upscaleImage_seed_vr_2_large\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/image/upscale/p-image-upscale\n  method: post\n  operationId: upscaleImage_p_image_upscale\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/image/upscale/krea-2\n  method: post\n  operationId: upscaleImage_krea_2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/video/upscale/ltx-2-5\n\
  \  method: post\n  operationId: upscaleVideo_ltx_2_5\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/video/upscale/relay-vsr\n  method: post\n  operationId: upscaleVideo_relay_vsr\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/video/upscale/seed-vr-2\n  method: post\n  operationId: upscaleVideo_seed_vr_2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/video/upscale/rtx-vsr\n  method: post\n  operationId: upscaleVideo_rtx_vsr\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/video/upscale/gan\n  method: post\n  operationId: upscaleVideo_gan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/image/edit/background-removal\n  method: post\n  operationId: utility_background_removal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/image/edit/depth-map\n  method: post\n  operationId: utility_depth_map\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/image/edit/colorize\n  method: post\n  operationId: utility_colorize\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/status/{id}\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/uploads\n  method: post\n  operationId: createUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/upsampler-com/agentic-access/upsampler-com-agentic-access.yml
summary_line: 24 operations · 21 acting
tags:
- AI Image Generation
- AI Video Generation
- Image Upscaling
- Video Upscaling
- Creators
- Pay-as-you-go
---
