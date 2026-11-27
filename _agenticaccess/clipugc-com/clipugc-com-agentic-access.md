---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 16
api_specs:
- filename: clipugc-com-characters-api-openapi.yml
  format: yaml
  label: ClipUGC Characters API
  slug: clipugc-com-characters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipugc-com/openapi/clipugc-com-characters-api-openapi.yml
- filename: clipugc-com-clips-api-openapi.yml
  format: yaml
  label: ClipUGC Clips API
  slug: clipugc-com-clips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipugc-com/openapi/clipugc-com-clips-api-openapi.yml
- filename: clipugc-com-credits-api-openapi.yml
  format: yaml
  label: ClipUGC Credits API
  slug: clipugc-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipugc-com/openapi/clipugc-com-credits-api-openapi.yml
- filename: clipugc-com-finished-videos-api-openapi.yml
  format: yaml
  label: ClipUGC Finished videos API
  slug: clipugc-com-finished-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipugc-com/openapi/clipugc-com-finished-videos-api-openapi.yml
- filename: clipugc-com-hooks-api-openapi.yml
  format: yaml
  label: ClipUGC Hooks API
  slug: clipugc-com-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipugc-com/openapi/clipugc-com-hooks-api-openapi.yml
- filename: clipugc-com-looks-api-openapi.yml
  format: yaml
  label: ClipUGC Looks API
  slug: clipugc-com-looks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipugc-com/openapi/clipugc-com-looks-api-openapi.yml
- filename: clipugc-com-uploads-api-openapi.yml
  format: yaml
  label: ClipUGC Uploads API
  slug: clipugc-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipugc-com/openapi/clipugc-com-uploads-api-openapi.yml
consequence_counts:
  read: 16
  safety-critical: 1
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: ClipUGC Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /character-videos/motion-control
operation_count: 33
overview: 'ClipUGC exposes 33 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read, 16 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ClipUGC
provider_slug: clipugc-com
slug: clipugc-com-agentic-access
source_filename: clipugc-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/clipugc-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 33\n  by_action_class:\n    connected: 16\n    acting: 17\n  by_consequence:\n    read: 16\n    write: 16\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /ai-characters\n  method: get\n  operationId: v2.ai-characters.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai-characters\n  method: post\n  operationId: v2.ai-characters.store\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ai-characters/{id}\n  method: get\n  operationId: v2.ai-characters.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ai-characters/{id}\n  method: patch\n  operationId: v2.ai-characters.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ai-characters/{id}\n  method: delete\n  operationId: v2.ai-characters.destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ai-characters/{character}/reference-images\n  method: post\n  operationId: v2.ai-characters.reference-images.generate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ai-characters/{character}/reference-images\n  method: get\n  operationId: v2.ai-characters.reference-images.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /character-images/{id}\n  method: get\n  operationId: v2.character-images.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /character-images/{id}\n  method: delete\n  operationId: v2.character-images.destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /character-images/{id}/check-status\n  method: get\n  operationId: v2.character-images.check-status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /character-images/{id}/variation\n  method: post\n  operationId: v2.character-images.variation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /character-images/{id}/retry\n  method: post\n  operationId: v2.character-images.retry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /character-videos/image-to-video\n  method: post\n  operationId: v2.character-videos.image-to-video\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /character-videos/{id}/merge\n  method: post\n  operationId: v2.character-videos.merge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /merged-videos\n  method: get\n  operationId: v2.merged-videos.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /merged-videos/{id}/retry\n  method: post\n  operationId: v2.merged-videos.retry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /merged-videos/{id}/download\n  method: get\n  operationId: v2.merged-videos.download\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /merged-videos/{id}\n  method:\
  \ get\n  operationId: v2.merged-videos.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /merged-videos/{id}\n  method: delete\n  operationId: v2.merged-videos.destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /uploads/presign\n  method: post\n  operationId: v2.uploads.presign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /character-videos/hook-suggestions\n  method: post\n  operationId: v2.character-videos.hook-suggestions\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /credits\n  method: get\n  operationId: v2.credits.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /character-videos\n  method: get\n  operationId: v2.character-videos.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /character-videos/motion-control\n  method: post\n  operationId: v2.character-videos.motion-control\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange:\
  \ true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /character-videos/scene-replace\n  method: post\n  operationId: v2.character-videos.scene-replace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /character-videos/{id}/retry\n  method: post\n  operationId: v2.character-videos.retry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /character-videos/{id}/download\n  method: get\n  operationId: v2.character-videos.download\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /character-videos/{id}\n  method: get\n  operationId: v2.character-videos.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /character-videos/{id}\n  method: delete\n  operationId: v2.character-videos.destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /character-videos/{id}/check-status\n  method: get\n  operationId: v2.character-videos.check-status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /user\n  method: get\n  operationId: v2.user.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /credits/transactions\n  method: get\n  operationId: v2.credits.transactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /credits/packs\n  method: get\n  operationId: v2.credits.packs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/clipugc-com/agentic-access/clipugc-com-agentic-access.yml
summary_line: 33 operations · 17 acting · 1 human-in-the-loop
tags:
- Company
- AI Video Generation
- UGC
- AI Influencers
- Mobile App Marketing
- Video
- MCP
- CLI
---
