---
acting_count: 56
action_class_counts:
  acting: 56
  connected: 33
api_specs:
- filename: livepeer-asset-api-openapi.yml
  format: yaml
  label: Livepeer Asset API
  slug: livepeer-asset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livepeer/openapi/livepeer-asset-api-openapi.yml
- filename: livepeer-generate-api-openapi.yml
  format: yaml
  label: Livepeer Generate API
  slug: livepeer-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livepeer/openapi/livepeer-generate-api-openapi.yml
- filename: livepeer-metrics-api-openapi.yml
  format: yaml
  label: Livepeer Metrics API
  slug: livepeer-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livepeer/openapi/livepeer-metrics-api-openapi.yml
- filename: livepeer-multistream-api-openapi.yml
  format: yaml
  label: Livepeer Multistream API
  slug: livepeer-multistream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livepeer/openapi/livepeer-multistream-api-openapi.yml
- filename: livepeer-playback-api-openapi.yml
  format: yaml
  label: Livepeer Playback API
  slug: livepeer-playback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livepeer/openapi/livepeer-playback-api-openapi.yml
- filename: livepeer-room-api-openapi.yml
  format: yaml
  label: Livepeer Room API
  slug: livepeer-room-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livepeer/openapi/livepeer-room-api-openapi.yml
- filename: livepeer-session-api-openapi.yml
  format: yaml
  label: Livepeer Session API
  slug: livepeer-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livepeer/openapi/livepeer-session-api-openapi.yml
- filename: livepeer-stream-api-openapi.yml
  format: yaml
  label: Livepeer Stream API
  slug: livepeer-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livepeer/openapi/livepeer-stream-api-openapi.yml
- filename: livepeer-task-api-openapi.yml
  format: yaml
  label: Livepeer Task API
  slug: livepeer-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livepeer/openapi/livepeer-task-api-openapi.yml
- filename: livepeer-transcode-api-openapi.yml
  format: yaml
  label: Livepeer Transcode API
  slug: livepeer-transcode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livepeer/openapi/livepeer-transcode-api-openapi.yml
- filename: livepeer-webhook-api-openapi.yml
  format: yaml
  label: Livepeer Webhook API
  slug: livepeer-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livepeer/openapi/livepeer-webhook-api-openapi.yml
- filename: livepeer-ethereum-api-openapi.yml
  format: yaml
  label: Livepeer Ethereum API
  slug: livepeer-ethereum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livepeer/openapi/livepeer-ethereum-api-openapi.yml
- filename: livepeer-gateway-api-openapi.yml
  format: yaml
  label: Livepeer Gateway API
  slug: livepeer-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livepeer/openapi/livepeer-gateway-api-openapi.yml
- filename: livepeer-hardware-api-openapi.yml
  format: yaml
  label: Livepeer Hardware API
  slug: livepeer-hardware-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livepeer/openapi/livepeer-hardware-api-openapi.yml
- filename: livepeer-health-api-openapi.yml
  format: yaml
  label: Livepeer Health API
  slug: livepeer-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livepeer/openapi/livepeer-health-api-openapi.yml
- filename: livepeer-orchestrator-api-openapi.yml
  format: yaml
  label: Livepeer Orchestrator API
  slug: livepeer-orchestrator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livepeer/openapi/livepeer-orchestrator-api-openapi.yml
- filename: livepeer-staking-api-openapi.yml
  format: yaml
  label: Livepeer Staking API
  slug: livepeer-staking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livepeer/openapi/livepeer-staking-api-openapi.yml
- filename: livepeer-status-api-openapi.yml
  format: yaml
  label: Livepeer Status API
  slug: livepeer-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livepeer/openapi/livepeer-status-api-openapi.yml
- filename: livepeer-access-control-api-openapi.yml
  format: yaml
  label: Livepeer Access Control API
  slug: livepeer-access-control-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/livepeer/openapi/livepeer-access-control-api-openapi.yml
consequence_counts:
  physical: 1
  read: 33
  safety-critical: 5
  write: 50
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 5
kind: agentic-access
layout: agentic-access
method: generated
name: Livepeer Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /access-control/signing-key
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /access-control/signing-key/{keyId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /access-control/signing-key/{keyId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /room/{id}/egress
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /stream/{id}/terminate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /transferTokens
operation_count: 89
overview: 'Livepeer exposes 89 API operations that an AI agent could call, of which 56 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 33 read, 50 write, 1 physical, and 5 safety-critical.


  5 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Livepeer
provider_slug: livepeer
slug: livepeer-agentic-access
source_filename: livepeer-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/livepeer-access-control-api-openapi.yml, openapi/livepeer-asset-api-openapi.yml,\n  openapi/livepeer-ethereum-api-openapi.yml, openapi/livepeer-gateway-api-openapi.yml, openapi/livepeer-generate-api-openapi.yml,\n  openapi/livepeer-hardware-api-openapi.yml, openapi/livepeer-health-api-openapi.yml, openapi/livepeer-metrics-api-openapi.yml,\n  openapi/livepeer-multistream-api-openapi.yml, openapi/livepeer-orchestrator-api-openapi.yml,\n  openapi/livepeer-playback-api-openapi.yml, openapi/livepeer-room-api-openapi.yml, openapi/livepeer-session-api-openapi.yml,\n  openapi/livepeer-staking-api-openapi.yml, openapi/livepeer-status-api-openapi.yml, openapi/livepeer-stream-api-openapi.yml,\n  openapi/livepeer-task-api-openapi.yml, openapi/livepeer-transcode-api-openapi.yml, openapi/livepeer-webhook-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI.\
  \ A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 89\n  by_action_class:\n    acting: 56\n    connected: 33\n  by_consequence:\n    safety-critical: 5\n    read: 33\n    write: 50\n    physical: 1\n  human_in_the_loop_required: 5\noperations:\n- path: /access-control/signing-key\n  method: post\n  operationId: createSigningKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /access-control/signing-key\n  method: get\n  operationId: getSigningKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /access-control/signing-key/{keyId}\n  method: delete\n  operationId: deleteSigningKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /access-control/signing-key/{keyId}\n  method: get\n  operationId: getSigningKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /access-control/signing-key/{keyId}\n  method: patch\n  operationId: updateSigningKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n\
  \      human-in-the-loop: required\n    audit: required\n- path: /asset\n  method: get\n  operationId: getAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /asset/request-upload\n  method: post\n  operationId: requestUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /asset/upload/url\n  method: post\n  operationId: uploadAsset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /asset/{assetId}\n  method: get\n\
  \  operationId: getAsset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /asset/{assetId}\n  method: patch\n  operationId: updateAsset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /asset/{assetId}\n  method: delete\n  operationId: deleteAsset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transferTokens\n  method: post\n  operationId: transferTokens\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /signMessage\n  method: post\n  operationId: signMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /setBroadcastConfig\n  method: post\n  operationId: setBroadcastConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /setMaxPriceForCapability\n\
  \  method: post\n  operationId: setMaxPriceForCapability\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /text-to-image\n  method: post\n  operationId: genTextToImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /image-to-image\n  method: post\n  operationId: genImageToImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /image-to-video\n  method: post\n  operationId: genImageToVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /upscale\n  method: post\n  operationId: genUpscale\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /audio-to-text\n  method: post\n  operationId: genAudioToText\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n    \
  \  triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /segment-anything-2\n  method: post\n  operationId: genSegmentAnything2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /llm\n  method: post\n  operationId: genLLM\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /image-to-text\n  method: post\n  operationId: genImageToText\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /live-video-to-video\n  method: post\n  operationId: genLiveVideoToVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /text-to-speech\n  method: post\n  operationId: genTextToSpeech\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/generate/text-to-image\n  method: post\n  operationId: postApiGenerateTextToImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/generate/image-to-image\n  method: post\n  operationId: postApiGenerateImageToImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/generate/image-to-video\n  method: post\n  operationId: postApiGenerateImageToVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/generate/upscale\n  method: post\n  operationId:\
  \ postApiGenerateUpscale\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/generate/audio-to-text\n  method: post\n  operationId: postApiGenerateAudioToText\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/generate/segment-anything-2\n  method: post\n  operationId: postApiGenerateSegmentAnything2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/generate/llm\n  method: post\n  operationId: postApiGenerateLlm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /hardware/info\n  method: get\n  operationId: hardware_info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hardware/stats\n  method: get\n  operationId: hardware_stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n \
  \   token:\n      max-ttl: 3600\n    audit: none\n- path: /data/views/now\n  method: get\n  operationId: getRealtimeViewershipNow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/views/query\n  method: get\n  operationId: getViewershipMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/views/query/creator\n  method: get\n  operationId: getCreatorViewershipMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/views/query/total/{playbackId}\n  method: get\n  operationId: getPublicViewershipMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /data/usage/query\n  method: get\n  operationId: getUsageMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /multistream/target\n  method: get\n  operationId: getMultistreamTargets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /multistream/target\n  method: post\n  operationId: createMultistreamTarget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /multistream/target/{id}\n  method: get\n  operationId: getMultistreamTarget\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /multistream/target/{id}\n  method: patch\n  operationId: updateMultistreamTarget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /multistream/target/{id}\n  method: delete\n  operationId: deleteMultistreamTarget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /activateOrchestrator\n  method: post\n  operationId: activateOrchestrator\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reward\n  method: post\n  operationId: claimReward\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /playback/{id}\n  method: get\n  operationId: getPlaybackInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /room\n  method: post\n  operationId: createRoom\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /room/{id}\n  method: get\n  operationId: getRoom\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /room/{id}\n  method: delete\n  operationId: deleteRoom\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /room/{id}/egress\n  method: post\n  operationId: startRoomEgress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /room/{id}/egress\n  method: delete\n  operationId: stopRoomEgress\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /room/{id}/user\n  method: post\n  operationId: createRoomUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /room/{id}/user/{userId}\n  method: get\n  operationId: getRoomUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /room/{id}/user/{userId}\n  method: put\n  operationId: updateRoomUser\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /room/{id}/user/{userId}\n  method: delete\n  operationId: deleteRoomUser\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /session/{id}/clips\n  method: get\n  operationId: getSessionClips\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /session\n  method: get\n  operationId: getSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /session/{id}\n  method: get\n  operationId: getSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stream/{parentId}/sessions\n  method: get\n  operationId: getRecordedSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bond\n  method: post\n  operationId: bondTokens\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /unbond\n  method: post\n  operationId: unbondTokens\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rebond\n  method: post\n  operationId: rebondTokens\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /protocolParameters\n  method: get\n  operationId: getProtocolParameters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /registeredOrchestrators\n  method: get\n  operationId: getRegisteredOrchestrators\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stream\n  method: post\n  operationId: createStream\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stream\n  method: get\n  operationId: getStreams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stream/{id}\n  method: get\n  operationId: getStream\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stream/{id}\n  method: patch\n  operationId: updateStream\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stream/{id}\n  method: delete\n  operationId: deleteStream\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stream/{id}/terminate\n  method: delete\n  operationId: terminateStream\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /stream/{id}/start-pull\n  method:\
  \ post\n  operationId: startPullStream\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /clip\n  method: post\n  operationId: createClip\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stream/{id}/clips\n  method: get\n  operationId: getClips\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stream/{id}/create-multistream-target\n  method: post\n  operationId: addMultistreamTarget\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stream/{id}/multistream/{targetId}\n  method: delete\n  operationId: removeMultistreamTarget\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /task\n  method: get\n  operationId: getTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /task/{taskId}\n  method: get\n  operationId: getTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /transcode\n  method: post\n  operationId: transcodeVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook\n  method: get\n  operationId: getWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook/{id}\n  method: get\n  operationId: getWebhook\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook/{id}\n  method: put\n  operationId: updateWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook/{id}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook/{id}/log\n  method: get\n  operationId: getWebhookLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /webhook/{id}/log/{logId}\n  method: get\n  operationId: getWebhookLog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook/{id}/log/{logId}/resend\n  method: post\n  operationId: resendWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/livepeer/agentic-access/livepeer-agentic-access.yml
summary_line: 89 operations · 56 acting · 5 human-in-the-loop
tags:
- Video
- Streaming
- Transcoding
- Decentralized
- Web3
- Live Streaming
- AI Video
---
