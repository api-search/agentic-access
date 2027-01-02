---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 5
api_specs:
- filename: tuncart-com-files-api-openapi.yml
  format: yaml
  label: Tunc Art Files API
  slug: tuncart-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuncart-com/openapi/tuncart-com-files-api-openapi.yml
- filename: tuncart-com-storage-api-openapi.yml
  format: yaml
  label: Tunc Art Storage API
  slug: tuncart-com-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuncart-com/openapi/tuncart-com-storage-api-openapi.yml
consequence_counts:
  physical: 1
  read: 5
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Tunc Art Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/account/storage/checkout
operation_count: 10
overview: 'Tunc Art exposes 10 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 4 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tunc Art
provider_slug: tuncart-com
slug: tuncart-com-agentic-access
source_filename: tuncart-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/tuncart-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 5\n    acting: 5\n  by_consequence:\n    read: 5\n    write: 4\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/files\n  method: get\n  operationId: getV1Files\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - art.delete\n    - art.publish\n    - art.read\n    - art.write\n    - orb.read\n- path: /v1/files\n  method: post\n  operationId: postV1Files\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - art.delete\n    - art.publish\n    - art.read\n    - art.write\n    - orb.read\n- path: /v1/files/{id}/visibility\n  method: post\n  operationId: postV1FilesIdVisibility\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - art.delete\n    - art.publish\n    - art.read\n    - art.write\n    - orb.read\n- path: /v1/files/{id}\n  method: get\n  operationId: getV1FilesId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - art.delete\n    - art.publish\n\
  \    - art.read\n    - art.write\n    - orb.read\n- path: /v1/files/{id}\n  method: delete\n  operationId: deleteV1FilesId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - art.delete\n    - art.publish\n    - art.read\n    - art.write\n    - orb.read\n- path: /v1/files/{id}/complete\n  method: post\n  operationId: postV1FilesIdComplete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - art.delete\n    - art.publish\n    - art.read\n    - art.write\n    - orb.read\n- path: /v1/files/{id}/content\n  method:\
  \ get\n  operationId: getV1FilesIdContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - art.delete\n    - art.publish\n    - art.read\n    - art.write\n    - orb.read\n- path: /api/account/storage\n  method: get\n  operationId: getAccountStorage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - art.delete\n    - art.publish\n    - art.read\n    - art.write\n    - orb.read\n- path: /api/catalog/storage\n  method: get\n  operationId: getStoragePrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - art.delete\n    - art.publish\n    - art.read\n    - art.write\n    - orb.read\n- path: /api/account/storage/checkout\n  method: post\n  operationId:\
  \ buyStorage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - art.delete\n    - art.publish\n    - art.read\n    - art.write\n    - orb.read\n"
source_yaml_url: https://artifacts.apis.io/tuncart-com/agentic-access/tuncart-com-agentic-access.yml
summary_line: 10 operations · 5 acting
tags:
- Company
- File Sharing
- File Storage
- AI Agents
- MCP
- A2A
- Artificial Intelligence
---
