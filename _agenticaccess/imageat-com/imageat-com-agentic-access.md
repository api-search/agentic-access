---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 9
api_specs:
- filename: imageat-com-images-api-openapi.yml
  format: yaml
  label: imageat Images API
  slug: imageat-com-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imageat-com/openapi/imageat-com-images-api-openapi.yml
- filename: imageat-com-models-api-openapi.yml
  format: yaml
  label: imageat Models API
  slug: imageat-com-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imageat-com/openapi/imageat-com-models-api-openapi.yml
- filename: imageat-com-responses-api-openapi.yml
  format: yaml
  label: imageat Responses API
  slug: imageat-com-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imageat-com/openapi/imageat-com-responses-api-openapi.yml
- filename: imageat-com-social-api-openapi.yml
  format: yaml
  label: imageat Social API
  slug: imageat-com-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imageat-com/openapi/imageat-com-social-api-openapi.yml
- filename: imageat-com-videos-api-openapi.yml
  format: yaml
  label: imageat Videos API
  slug: imageat-com-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imageat-com/openapi/imageat-com-videos-api-openapi.yml
- filename: imageat-com-chat-completions-api-openapi.yml
  format: yaml
  label: imageat Chat Completions API
  slug: imageat-com-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imageat-com/openapi/imageat-com-chat-completions-api-openapi.yml
consequence_counts:
  read: 9
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: imageat Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 19
overview: 'imageat exposes 19 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 10 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: imageat
provider_slug: imageat-com
slug: imageat-com-agentic-access
source_filename: imageat-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/imageat-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 9\n    acting: 10\n  by_consequence:\n    read: 9\n    write: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /models/images\n  method: get\n  operationId: listImageModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /models/videos\n  method: get\n  operationId:\
  \ listVideoModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chat/completions\n  method: post\n  operationId: createChatCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /responses\n  method: post\n  operationId: createResponse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /responses/{response_id}\n  method: get\n  operationId: retrieveResponse\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /responses/{response_id}\n  method: delete\n  operationId: deleteResponse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /responses/{response_id}/cancel\n  method: post\n  operationId: cancelResponse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /images\n  method: post\n  operationId: createImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n   \
  \ token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos\n  method: post\n  operationId: createVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/status\n  method: get\n  operationId: getVideoStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/cancel\n  method: post\n  operationId: cancelVideo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /social/accounts\n  method: get\n  operationId: listSocialAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /social/posts\n  method: get\n  operationId: listSocialPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /social/posts\n  method: post\n  operationId: createSocialPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /social/posts/{id}\n  method: get\n  operationId: getSocialPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /social/posts/{id}\n  method: delete\n  operationId: cancelSocialPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /social/autopilots\n  method: get\n  operationId: listSocialAutopilots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /social/autopilots/{id}/queue\n  method: post\n  operationId: queueOnSocialAutopilot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n"
source_yaml_url: https://artifacts.apis.io/imageat-com/agentic-access/imageat-com-agentic-access.yml
summary_line: 19 operations · 10 acting
tags:
- Artificial Intelligence
- Image Generation
- Video Generation
- Agentic Workflows
- No-Code
---
