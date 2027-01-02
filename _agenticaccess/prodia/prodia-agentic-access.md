---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 9
api_specs:
- filename: prodia-embedding-information-api-openapi.yml
  format: yaml
  label: Prodia Embedding Information API
  slug: prodia-embedding-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodia/openapi/prodia-embedding-information-api-openapi.yml
- filename: prodia-image-upscaling-api-openapi.yml
  format: yaml
  label: Prodia Image Upscaling API
  slug: prodia-image-upscaling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodia/openapi/prodia-image-upscaling-api-openapi.yml
- filename: prodia-job-information-api-openapi.yml
  format: yaml
  label: Prodia Job Information API
  slug: prodia-job-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodia/openapi/prodia-job-information-api-openapi.yml
- filename: prodia-lora-information-api-openapi.yml
  format: yaml
  label: Prodia Lora Information API
  slug: prodia-lora-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodia/openapi/prodia-lora-information-api-openapi.yml
- filename: prodia-model-checkpoint-information-api-openapi.yml
  format: yaml
  label: Prodia Model/Checkpoint Information API
  slug: prodia-model-checkpoint-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodia/openapi/prodia-model-checkpoint-information-api-openapi.yml
- filename: prodia-sampler-information-api-openapi.yml
  format: yaml
  label: Prodia Sampler Information API
  slug: prodia-sampler-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodia/openapi/prodia-sampler-information-api-openapi.yml
- filename: prodia-sd-1-x-image-generation-api-openapi.yml
  format: yaml
  label: Prodia SD 1.X Image Generation API
  slug: prodia-sd-1-x-image-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodia/openapi/prodia-sd-1-x-image-generation-api-openapi.yml
- filename: prodia-sdxl-image-generation-api-openapi.yml
  format: yaml
  label: Prodia SDXL Image Generation API
  slug: prodia-sdxl-image-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodia/openapi/prodia-sdxl-image-generation-api-openapi.yml
- filename: prodia-utilities-api-openapi.yml
  format: yaml
  label: Prodia Utilities API
  slug: prodia-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prodia/openapi/prodia-utilities-api-openapi.yml
consequence_counts:
  read: 9
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Prodia Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 18
overview: 'Prodia exposes 18 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Prodia
provider_slug: prodia
slug: prodia-agentic-access
source_filename: prodia-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: generated\nsource: openapi/prodia-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    connected: 9\n    acting: 9\n  by_consequence:\n    read: 9\n    write: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /job/{jobId}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /photomaker\n  method: post\n  operationId: photomaker\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sd/controlnet\n  method: post\n  operationId: controlnet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sd/embeddings\n  method: get\n  operationId: listEmbeddings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sd/generate\n  method: post\n  operationId: generate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sd/inpainting\n\
  \  method: post\n  operationId: inpainting\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sd/loras\n  method: get\n  operationId: listLoras\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sd/models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sd/samplers\n  method: get\n  operationId: listSamplers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sd/transform\n  method: post\n  operationId:\
  \ transform\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sdxl/embeddings\n  method: get\n  operationId: listSdxlEmbeddings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sdxl/generate\n  method: post\n  operationId: sdxl-generate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sdxl/inpainting\n  method: post\n  operationId: sdxl-inpainting\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sdxl/loras\n  method: get\n  operationId: listSdxlLoras\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sdxl/models\n  method: get\n  operationId: listSdxlModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sdxl/samplers\n  method: get\n  operationId: listSdxlSamplers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sdxl/transform\n  method: post\n  operationId: sdxl-transform\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /upscale\n  method: post\n  operationId: upscale\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/prodia/agentic-access/prodia-agentic-access.yml
summary_line: 18 operations · 9 acting
tags:
- Artificial Intelligence
- Video Generation
- Image Generation
- Platform
---
