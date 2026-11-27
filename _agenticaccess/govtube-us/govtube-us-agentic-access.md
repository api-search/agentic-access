---
acting_count: 0
action_class_counts:
  connected: 8
api_specs:
- filename: govtube-us-citations-api-openapi.yml
  format: yaml
  label: GovTube Citations API
  slug: govtube-us-citations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govtube-us/openapi/govtube-us-citations-api-openapi.yml
- filename: govtube-us-coverage-api-openapi.yml
  format: yaml
  label: GovTube Coverage API
  slug: govtube-us-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govtube-us/openapi/govtube-us-coverage-api-openapi.yml
- filename: govtube-us-healthz-api-openapi.yml
  format: yaml
  label: GovTube Healthz API
  slug: govtube-us-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govtube-us/openapi/govtube-us-healthz-api-openapi.yml
- filename: govtube-us-search-api-openapi.yml
  format: yaml
  label: GovTube Search API
  slug: govtube-us-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govtube-us/openapi/govtube-us-search-api-openapi.yml
- filename: govtube-us-speakers-api-openapi.yml
  format: yaml
  label: GovTube Speakers API
  slug: govtube-us-speakers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govtube-us/openapi/govtube-us-speakers-api-openapi.yml
- filename: govtube-us-videos-api-openapi.yml
  format: yaml
  label: GovTube Videos API
  slug: govtube-us-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govtube-us/openapi/govtube-us-videos-api-openapi.yml
consequence_counts:
  read: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: GovTube Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'GovTube exposes 8 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GovTube
provider_slug: govtube-us
slug: govtube-us-agentic-access
source_filename: govtube-us-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/govtube-us-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 8\n  by_consequence:\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/search\n  method: get\n  operationId: search_v1_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/videos/{video_id}\n  method: get\n  operationId: video_v1_videos__video_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/videos/{video_id}/instances\n \
  \ method: get\n  operationId: video_instances_v1_videos__video_id__instances_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/videos/{video_id}/transcript\n  method: get\n  operationId: transcript_v1_videos__video_id__transcript_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/citations/{citation_id}\n  method: get\n  operationId: citation_v1_citations__citation_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/coverage\n  method: get\n  operationId: coverage_v1_coverage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/speakers/{person_id}\n\
  \  method: get\n  operationId: speaker_v1_speakers__person_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /healthz\n  method: get\n  operationId: healthz_healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/govtube-us/agentic-access/govtube-us-agentic-access.yml
summary_line: 8 operations
tags:
- Search
- Government
- Video
- Free
---
