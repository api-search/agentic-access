---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 5
api_specs:
- filename: collager-ai-account-api-openapi.yml
  format: yaml
  label: Collager.ai Account API
  slug: collager-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/collager-ai/openapi/collager-ai-account-api-openapi.yml
- filename: collager-ai-collages-api-openapi.yml
  format: yaml
  label: Collager.ai Collages API
  slug: collager-ai-collages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/collager-ai/openapi/collager-ai-collages-api-openapi.yml
- filename: collager-ai-mosaics-api-openapi.yml
  format: yaml
  label: Collager.ai Mosaics API
  slug: collager-ai-mosaics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/collager-ai/openapi/collager-ai-mosaics-api-openapi.yml
consequence_counts:
  read: 5
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Collager.ai Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'Collager.ai exposes 13 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Collager.ai
provider_slug: collager-ai
slug: collager-ai-agentic-access
source_filename: collager-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/collager-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 5\n    acting: 8\n  by_consequence:\n    read: 5\n    write: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /shapes\n  method: get\n  operationId: listShapes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collages\n  method: post\n  operationId: createCollage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /collages/{id}\n  method: get\n  operationId: getCollage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collages/{id}\n  method: delete\n  operationId: deleteCollage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /collages/{id}/unlock\n  method: post\n  operationId: unlockCollage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /mosaics\n  method: post\n  operationId: createMosaic\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mosaics/{id}\n  method: get\n  operationId: getMosaic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mosaics/{id}\n  method: delete\n  operationId: deleteMosaic\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mosaics/{id}/start\n  method: post\n  operationId: startMosaic\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mosaics/{id}/unlock\n  method: post\n  operationId: unlockMosaic\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mosaics/{id}/layered\n  method: post\n  operationId: buildLayeredFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mosaics/{id}/layout\n  method: get\n  operationId:\
  \ getMosaicLayout\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/collager-ai/agentic-access/collager-ai-agentic-access.yml
summary_line: 13 operations · 8 acting
tags:
- Company
- Photo Mosaic
- Photo Collage
- Image Generation
- Artificial Intelligence
- MCP
- Photography
---
