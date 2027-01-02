---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 4
api_specs:
- filename: publishwith-ai-artifacts-api-openapi.yml
  format: yaml
  label: Publish with AI Artifacts API
  slug: publishwith-ai-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publishwith-ai/openapi/publishwith-ai-artifacts-api-openapi.yml
- filename: publishwith-ai-call-api-openapi.yml
  format: yaml
  label: Publish with AI Call API
  slug: publishwith-ai-call-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publishwith-ai/openapi/publishwith-ai-call-api-openapi.yml
- filename: publishwith-ai-people-api-openapi.yml
  format: yaml
  label: Publish with AI People API
  slug: publishwith-ai-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publishwith-ai/openapi/publishwith-ai-people-api-openapi.yml
- filename: publishwith-ai-publish-api-openapi.yml
  format: yaml
  label: Publish with AI Publish API
  slug: publishwith-ai-publish-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publishwith-ai/openapi/publishwith-ai-publish-api-openapi.yml
- filename: publishwith-ai-search-api-openapi.yml
  format: yaml
  label: Publish with AI Search API
  slug: publishwith-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publishwith-ai/openapi/publishwith-ai-search-api-openapi.yml
- filename: publishwith-ai-upload-api-openapi.yml
  format: yaml
  label: Publish with AI Upload API
  slug: publishwith-ai-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publishwith-ai/openapi/publishwith-ai-upload-api-openapi.yml
consequence_counts:
  read: 4
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Publish with AI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Publish with AI exposes 9 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Publish with AI
provider_slug: publishwith-ai
slug: publishwith-ai-agentic-access
source_filename: publishwith-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/publishwith-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    acting: 5\n    connected: 4\n  by_consequence:\n    write: 5\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/call\n  method: post\n  operationId: invokeAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/publish\n  method: post\n  operationId: publishArtifact\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/artifacts\n  method: get\n  operationId: listArtifacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/artifacts/{slug}/source\n  method: get\n  operationId: getArtifactSource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search\n  method: get\n  operationId: searchArtifacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/people\n  method: get\n  operationId: findPeople\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/artifacts/{slug}/request-upload\n  method: post\n  operationId: requestUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/upload/{token}\n  method: post\n  operationId: uploadFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/artifacts/{slug}/share\n  method: post\n  operationId: shareWith\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/publishwith-ai/agentic-access/publishwith-ai-agentic-access.yml
summary_line: 9 operations · 5 acting
tags:
- Company
- Artificial Intelligence
- Publishing
- Enterprise
- Software-as-a-Service
- Collaboration
---
