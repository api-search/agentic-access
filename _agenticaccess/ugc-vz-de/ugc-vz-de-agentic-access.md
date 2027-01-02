---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 3
api_specs:
- filename: ugc-vz-de-creators-api-openapi.yml
  format: yaml
  label: UGC VZ Creators API
  slug: ugc-vz-de-creators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ugc-vz-de/openapi/ugc-vz-de-creators-api-openapi.yml
- filename: ugc-vz-de-meta-api-openapi.yml
  format: yaml
  label: UGC VZ Meta API
  slug: ugc-vz-de-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ugc-vz-de/openapi/ugc-vz-de-meta-api-openapi.yml
- filename: ugc-vz-de-outreach-api-openapi.yml
  format: yaml
  label: UGC VZ Outreach API
  slug: ugc-vz-de-outreach-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ugc-vz-de/openapi/ugc-vz-de-outreach-api-openapi.yml
consequence_counts:
  read: 3
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: UGC VZ Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'UGC VZ exposes 5 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: UGC VZ
provider_slug: ugc-vz-de
slug: ugc-vz-de-agentic-access
source_filename: ugc-vz-de-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/ugc-vz-de-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    acting: 2\n    connected: 3\n  by_consequence:\n    write: 2\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/creators/search\n  method: post\n  operationId: searchCreators\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/creators/{publicId}\n  method: get\n  operationId: getCreator\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/outreach\n  method: post\n  operationId: requestOutreach\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/outreach/{requestId}\n  method: get\n  operationId: getOutreachStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/vocab\n  method: get\n  operationId: getVocab\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ugc-vz-de/agentic-access/ugc-vz-de-agentic-access.yml
summary_line: 5 operations · 2 acting
tags:
- Company
- UGC
- Video Marketing
- Creator Economy
- DACH
---
