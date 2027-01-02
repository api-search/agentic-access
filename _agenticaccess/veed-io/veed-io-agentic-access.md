---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 10
api_specs:
- filename: veed-io-clean-audio-api-openapi.yml
  format: yaml
  label: VEED Clean Audio API
  slug: veed-io-clean-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veed-io/openapi/veed-io-clean-audio-api-openapi.yml
- filename: veed-io-dubbing-api-openapi.yml
  format: yaml
  label: VEED Dubbing API
  slug: veed-io-dubbing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veed-io/openapi/veed-io-dubbing-api-openapi.yml
- filename: veed-io-fabric-1-0-api-openapi.yml
  format: yaml
  label: VEED Fabric 1.0 API
  slug: veed-io-fabric-1-0-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veed-io/openapi/veed-io-fabric-1-0-api-openapi.yml
- filename: veed-io-lipsync-2-0-api-openapi.yml
  format: yaml
  label: VEED Lipsync 2.0 API
  slug: veed-io-lipsync-2-0-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veed-io/openapi/veed-io-lipsync-2-0-api-openapi.yml
- filename: veed-io-reframe-api-openapi.yml
  format: yaml
  label: VEED Reframe API
  slug: veed-io-reframe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veed-io/openapi/veed-io-reframe-api-openapi.yml
- filename: veed-io-video-background-removal-api-openapi.yml
  format: yaml
  label: VEED Video Background Removal API
  slug: veed-io-video-background-removal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veed-io/openapi/veed-io-video-background-removal-api-openapi.yml
consequence_counts:
  read: 10
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: VEED Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 20
overview: 'VEED exposes 20 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 10 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: VEED
provider_slug: veed-io
slug: veed-io-agentic-access
source_filename: veed-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/veed-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    acting: 10\n    connected: 10\n  by_consequence:\n    write: 10\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/clean-audio\n  method: post\n  operationId: submit-clean-audio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/clean-audio-video\n  method: post\n  operationId: submit-clean-audio-video\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/clean-audio-video/{job_id}\n  method: get\n  operationId: get-clean-audio-video\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/clean-audio/{job_id}\n  method: get\n  operationId: get-clean-audio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dubbing\n  method: post\n  operationId: submit-dubbing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /v1/dubbing-pro\n  method: post\n  operationId: submit-dubbing-pro\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/dubbing-pro/{job_id}\n  method: get\n  operationId: get-dubbing-pro\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dubbing/{job_id}\n  method: get\n  operationId: get-dubbing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fabric-1.0\n  method: post\n  operationId: submit-fabric\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fabric-1.0/{job_id}\n  method: get\n  operationId: get-fabric\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lipsync-2.0\n  method: post\n  operationId: submit-lipsync-2-0\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/lipsync-2.0/{job_id}\n  method: get\n  operationId: get-lipsync-2-0\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/reframe\n  method: post\n  operationId: submit-reframe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/reframe/{job_id}\n  method: get\n  operationId: get-reframe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/video-background-removal\n  method: post\n  operationId: submit-video-background-removal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/video-background-removal-fast\n  method: post\n  operationId:\
  \ submit-video-background-removal-fast\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/video-background-removal-fast/{job_id}\n  method: get\n  operationId: get-video-background-removal-fast\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/video-background-removal-green-screen\n  method: post\n  operationId: submit-video-background-removal-green-screen\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/video-background-removal-green-screen/{job_id}\n\
  \  method: get\n  operationId: get-video-background-removal-green-screen\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/video-background-removal/{job_id}\n  method: get\n  operationId: get-video-background-removal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/veed-io/agentic-access/veed-io-agentic-access.yml
summary_line: 20 operations · 10 acting
tags:
- Video
- Artificial Intelligence
- Creation
- Platform
- Software-as-a-Service
---
