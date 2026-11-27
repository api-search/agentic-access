---
acting_count: 0
action_class_counts:
  connected: 8
api_specs:
- filename: makerportal-ai-biquad-design-api-openapi.yml
  format: yaml
  label: MakerPortal Biquad Design API
  slug: makerportal-ai-biquad-design-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerportal-ai/openapi/makerportal-ai-biquad-design-api-openapi.yml
- filename: makerportal-ai-gaussian-beam-api-openapi.yml
  format: yaml
  label: MakerPortal Gaussian Beam API
  slug: makerportal-ai-gaussian-beam-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerportal-ai/openapi/makerportal-ai-gaussian-beam-api-openapi.yml
- filename: makerportal-ai-llm-vram-fit-api-openapi.yml
  format: yaml
  label: MakerPortal Llm Vram Fit API
  slug: makerportal-ai-llm-vram-fit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerportal-ai/openapi/makerportal-ai-llm-vram-fit-api-openapi.yml
- filename: makerportal-ai-optics-resonator-api-openapi.yml
  format: yaml
  label: MakerPortal Optics Resonator API
  slug: makerportal-ai-optics-resonator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerportal-ai/openapi/makerportal-ai-optics-resonator-api-openapi.yml
- filename: makerportal-ai-port-length-api-openapi.yml
  format: yaml
  label: MakerPortal Port Length API
  slug: makerportal-ai-port-length-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerportal-ai/openapi/makerportal-ai-port-length-api-openapi.yml
- filename: makerportal-ai-room-modes-api-openapi.yml
  format: yaml
  label: MakerPortal Room Modes API
  slug: makerportal-ai-room-modes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerportal-ai/openapi/makerportal-ai-room-modes-api-openapi.yml
- filename: makerportal-ai-room-shape-band-api-openapi.yml
  format: yaml
  label: MakerPortal Room Shape Band API
  slug: makerportal-ai-room-shape-band-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerportal-ai/openapi/makerportal-ai-room-shape-band-api-openapi.yml
- filename: makerportal-ai-solenoid-field-api-openapi.yml
  format: yaml
  label: MakerPortal Solenoid Field API
  slug: makerportal-ai-solenoid-field-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerportal-ai/openapi/makerportal-ai-solenoid-field-api-openapi.yml
consequence_counts:
  read: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MakerPortal Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'MakerPortal exposes 8 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MakerPortal
provider_slug: makerportal-ai
slug: makerportal-ai-agentic-access
source_filename: makerportal-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/makerportal-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 8\n  by_consequence:\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/biquad-design\n  method: get\n  operationId: biquadDesign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/room-modes\n  method: get\n  operationId: roomModes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/llm-vram-fit\n  method: get\n  operationId:\
  \ llmVramFit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/solenoid-field\n  method: get\n  operationId: solenoidField\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/room-shape-band\n  method: get\n  operationId: roomShapeBand\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/gaussian-beam\n  method: get\n  operationId: gaussianBeam\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/optics-resonator\n  method: get\n  operationId: opticsResonator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/port-length\n  method: get\n  operationId: portLength\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/makerportal-ai/agentic-access/makerportal-ai-agentic-access.yml
summary_line: 8 operations
tags:
- Audio Tools
- On-Device AI
- iOS Apps
---
