---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 3
api_specs:
- filename: yougame-co-agent-api-openapi.yml
  format: yaml
  label: YouGame Agent API
  slug: yougame-co-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yougame-co/openapi/yougame-co-agent-api-openapi.yml
- filename: yougame-co-check-build-api-openapi.yml
  format: yaml
  label: YouGame Check Build API
  slug: yougame-co-check-build-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yougame-co/openapi/yougame-co-check-build-api-openapi.yml
- filename: yougame-co-publish-md-api-openapi.yml
  format: yaml
  label: YouGame Publish.md API
  slug: yougame-co-publish-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yougame-co/openapi/yougame-co-publish-md-api-openapi.yml
- filename: yougame-co-sdk-md-api-openapi.yml
  format: yaml
  label: YouGame Sdk.md API
  slug: yougame-co-sdk-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yougame-co/openapi/yougame-co-sdk-md-api-openapi.yml
- filename: yougame-co-upload-api-openapi.yml
  format: yaml
  label: YouGame Upload API
  slug: yougame-co-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yougame-co/openapi/yougame-co-upload-api-openapi.yml
consequence_counts:
  physical: 1
  read: 3
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: YouGame Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /api/upload/file/parts
operation_count: 15
overview: 'YouGame exposes 15 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read, 11 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: YouGame
provider_slug: yougame-co
slug: yougame-co-agentic-access
source_filename: yougame-co-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/yougame-co-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    acting: 12\n    connected: 3\n  by_consequence:\n    write: 11\n    physical: 1\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/upload/start\n  method: post\n  operationId: startUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/upload/file\n  method: put\n  operationId: uploadFile\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/upload/file/parts\n  method: post\n  operationId: openFileParts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/upload/file/parts\n  method: put\n  operationId: uploadFilePart\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/upload/file/parts\n  method: delete\n  operationId: dropFileParts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/upload/file/parts/complete\n  method: post\n  operationId: completeFileParts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/upload/complete\n  method: post\n  operationId: completeUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/upload\n  method: post\n  operationId: uploadBuild\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/media\n  method: put\n  operationId: addMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/draft\n  method: post\n  operationId: prepareSubmission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/publish\n  method: post\n  operationId: publishGame\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/games\n  method: get\n  operationId: myGames\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /publish.md\n  method: get\n  operationId: getPublishGuide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sdk.md\n  method: get\n  operationId: getSdkReference\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/check-build\n  method: post\n  operationId: checkBuild\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/yougame-co/agentic-access/yougame-co-agentic-access.yml
summary_line: 15 operations · 12 acting
tags:
- Company
- Gaming
- Browser Games
- Community
- User Generated Content
---
