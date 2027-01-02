---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 4
api_specs:
- filename: usevyra-com-account-api-openapi.yml
  format: yaml
  label: Vyra Account API
  slug: usevyra-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usevyra-com/openapi/usevyra-com-account-api-openapi.yml
- filename: usevyra-com-uploads-api-openapi.yml
  format: yaml
  label: Vyra Uploads API
  slug: usevyra-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usevyra-com/openapi/usevyra-com-uploads-api-openapi.yml
- filename: usevyra-com-videos-api-openapi.yml
  format: yaml
  label: Vyra Videos API
  slug: usevyra-com-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usevyra-com/openapi/usevyra-com-videos-api-openapi.yml
consequence_counts:
  read: 4
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Vyra Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Vyra exposes 8 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Vyra
provider_slug: usevyra-com
slug: usevyra-com-agentic-access
source_filename: usevyra-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/usevyra-com-account-api-openapi.yml, openapi/usevyra-com-uploads-api-openapi.yml,\n  openapi/usevyra-com-videos-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 4\n    acting: 4\n  by_consequence:\n    read: 4\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/balance\n  method: get\n  operationId: getBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/uploads\n  method: post\n  operationId: createUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/videos\n  method: post\n  operationId: createVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/videos\n  method: get\n  operationId: listVideos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/videos/{id}\n  method: get\n  operationId: getVideo\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/videos/{id}/revisions\n  method: post\n  operationId: reviseVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/videos/{id}/exports\n  method: post\n  operationId: exportVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/usevyra-com/agentic-access/usevyra-com-agentic-access.yml
summary_line: 8 operations · 4 acting
tags:
- Artificial Intelligence
- Video Editing
- Software-as-a-Service
- Creator Tools
- Startups
---
