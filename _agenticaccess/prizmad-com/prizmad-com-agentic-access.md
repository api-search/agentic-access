---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 4
api_specs:
- filename: prizmad-com-avatars-api-openapi.yml
  format: yaml
  label: Prizmad Avatars API
  slug: prizmad-com-avatars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prizmad-com/openapi/prizmad-com-avatars-api-openapi.yml
- filename: prizmad-com-templates-api-openapi.yml
  format: yaml
  label: Prizmad Templates API
  slug: prizmad-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prizmad-com/openapi/prizmad-com-templates-api-openapi.yml
- filename: prizmad-com-upload-api-openapi.yml
  format: yaml
  label: Prizmad Upload API
  slug: prizmad-com-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prizmad-com/openapi/prizmad-com-upload-api-openapi.yml
- filename: prizmad-com-videos-api-openapi.yml
  format: yaml
  label: Prizmad Videos API
  slug: prizmad-com-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prizmad-com/openapi/prizmad-com-videos-api-openapi.yml
consequence_counts:
  read: 4
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Prizmad Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Prizmad exposes 7 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Prizmad
provider_slug: prizmad-com
slug: prizmad-com-agentic-access
source_filename: prizmad-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/prizmad-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 4\n    acting: 3\n  by_consequence:\n    read: 4\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/templates\n  method: get\n  operationId: listTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/avatars\n  method: get\n  operationId: listAvatars\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/upload\n  method: post\n\
  \  operationId: uploadFiles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/videos\n  method: post\n  operationId: createVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/videos/{id}\n  method: get\n  operationId: getVideoStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/videos/{id}/download\n  method: get\n  operationId: downloadVideo\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/videos/batch\n  method: post\n  operationId: createVideoBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/prizmad-com/agentic-access/prizmad-com-agentic-access.yml
summary_line: 7 operations · 3 acting
tags:
- Artificial Intelligence
- Video Ads
- E-Commerce
- Marketing
- Automation
---
