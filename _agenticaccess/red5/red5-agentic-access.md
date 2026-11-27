---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 10
api_specs:
- filename: red5-webrtc-streaming-asyncapi.yml
  format: yaml
  label: Red5 Pro WebRTC SDK
  slug: webrtc-sdk
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/red5/asyncapi/red5-webrtc-streaming-asyncapi.yml
- filename: red5-admin-api-openapi.yml
  format: yaml
  label: Red5 Admin API
  slug: red5-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red5/openapi/red5-admin-api-openapi.yml
- filename: red5-file-restreamer-api-openapi.yml
  format: yaml
  label: Red5 File Restreamer API
  slug: red5-file-restreamer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red5/openapi/red5-file-restreamer-api-openapi.yml
- filename: red5-images-api-openapi.yml
  format: yaml
  label: Red5 Images API
  slug: red5-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red5/openapi/red5-images-api-openapi.yml
- filename: red5-inputs-api-openapi.yml
  format: yaml
  label: Red5 Inputs API
  slug: red5-inputs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red5/openapi/red5-inputs-api-openapi.yml
- filename: red5-mixers-api-openapi.yml
  format: yaml
  label: Red5 Mixers API
  slug: red5-mixers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red5/openapi/red5-mixers-api-openapi.yml
- filename: red5-provision-api-openapi.yml
  format: yaml
  label: Red5 Provision API
  slug: red5-provision-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red5/openapi/red5-provision-api-openapi.yml
- filename: red5-proxy-api-openapi.yml
  format: yaml
  label: Red5 Proxy API
  slug: red5-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red5/openapi/red5-proxy-api-openapi.yml
- filename: red5-rtmp-restreamer-api-openapi.yml
  format: yaml
  label: Red5 RTMP Restreamer API
  slug: red5-rtmp-restreamer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red5/openapi/red5-rtmp-restreamer-api-openapi.yml
- filename: red5-servlet-configuration-api-openapi.yml
  format: yaml
  label: Red5 Servlet Configuration API
  slug: red5-servlet-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red5/openapi/red5-servlet-configuration-api-openapi.yml
- filename: red5-streams-api-openapi.yml
  format: yaml
  label: Red5 Streams API
  slug: red5-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/red5/openapi/red5-streams-api-openapi.yml
consequence_counts:
  physical: 7
  read: 10
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Red5 Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /filerestreamer/provision.create
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /filerestreamer/provision.delete
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /restreamer/provision.create
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /restreamer/provision.delete
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /restreamer/provision.pull.create
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /streams/provision/{nodeGroupName}/{streamGuid}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /streams/provision/{nodeGroupName}/{streamGuid}
operation_count: 26
overview: 'Red5 exposes 26 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 9 write, and 7 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Red5
provider_slug: red5
slug: red5-agentic-access
source_filename: red5-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/red5-admin-api-openapi.yml, openapi/red5-file-restreamer-api-openapi.yml, openapi/red5-images-api-openapi.yml,\n  openapi/red5-inputs-api-openapi.yml, openapi/red5-mixers-api-openapi.yml, openapi/red5-provision-api-openapi.yml,\n  openapi/red5-proxy-api-openapi.yml, openapi/red5-rtmp-restreamer-api-openapi.yml, openapi/red5-servlet-configuration-api-openapi.yml,\n  openapi/red5-streams-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    connected: 10\n    acting: 16\n  by_consequence:\n    read: 10\n    physical: 7\n    write: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /admin/nodegroups\n  method: get\n  operationId: listNodeGroups\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/nodegroups/{nodeGroupName}/nodes\n  method: get\n  operationId: listNodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/system\n  method: get\n  operationId: getSystemInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /filerestreamer/provision.create\n  method: post\n  operationId: createFileRestreamProvision\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /filerestreamer/provision.delete\n  method: post\n  operationId: deleteFileRestreamProvision\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brewmixer/2.0/images\n  method: post\n  operationId: addImageOverlay\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brewmixer/2.0/images/{imageId}\n  method: delete\n  operationId: removeImageOverlay\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brewmixer/2.0/mixers/{mixerId}/inputs\n  method: get\n  operationId: listMixerInputs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brewmixer/2.0/mixers/{mixerId}/inputs\n  method: post\n  operationId: addMixerInput\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brewmixer/2.0/mixers/{mixerId}/inputs/{inputId}\n  method: put\n  operationId: updateMixerInput\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n   \
  \ audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brewmixer/2.0/mixers/{mixerId}/inputs/{inputId}\n  method: delete\n  operationId: removeMixerInput\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brewmixer/2.0/mixers\n  method: get\n  operationId: listMixers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brewmixer/2.0/mixers\n  method: post\n  operationId: createMixer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /brewmixer/2.0/mixers/{mixerId}\n  method: get\n  operationId: getMixer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brewmixer/2.0/mixers/{mixerId}\n  method: delete\n  operationId: deleteMixer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /streams/provision/{nodeGroupName}/{streamGuid}\n  method: get\n  operationId: getStreamProvision\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /streams/provision/{nodeGroupName}/{streamGuid}\n\
  \  method: post\n  operationId: createStreamProvision\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /streams/provision/{nodeGroupName}/{streamGuid}\n  method: delete\n  operationId: deleteStreamProvision\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /proxy/whip/{nodeGroupName}/{streamGuid}\n  method: post\n  operationId: whipPublish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n  \
  \  subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /proxy/whep/{nodeGroupName}/{streamGuid}\n  method: post\n  operationId: whepSubscribe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /restreamer/provision.create\n  method: post\n  operationId: createRtmpProvision\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /restreamer/provision.delete\n  method: post\n  operationId: deleteRtmpProvision\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /restreamer/provision.pull.create\n  method: post\n  operationId: createRtmpPullProvision\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /restreamer/config\n  method: get\n  operationId: getRestreamConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /streams/stream/{nodeGroupName}/publish/{streamGuid}\n  method: get\n  operationId: getPublishStreamEndpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /streams/stream/{nodeGroupName}/subscribe/{streamGuid}\n  method: get\n  operationId: getSubscribeStreamEndpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/red5/agentic-access/red5-agentic-access.yml
summary_line: 26 operations · 16 acting
tags:
- Live Streaming
- Media
- Real-Time
- RTMP
- Streaming
- Video
- WebRTC
---
