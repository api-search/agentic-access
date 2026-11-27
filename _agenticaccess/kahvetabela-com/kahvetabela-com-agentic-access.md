---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: kahvetabela-com-agent-api-openapi.yml
  format: yaml
  label: Kahve Tabela Agent API
  slug: kahvetabela-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kahvetabela-com/openapi/kahvetabela-com-agent-api-openapi.yml
- filename: kahvetabela-com-locations-api-openapi.yml
  format: yaml
  label: Kahve Tabela Locations API
  slug: kahvetabela-com-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kahvetabela-com/openapi/kahvetabela-com-locations-api-openapi.yml
- filename: kahvetabela-com-nearby-api-openapi.yml
  format: yaml
  label: Kahve Tabela Nearby API
  slug: kahvetabela-com-nearby-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kahvetabela-com/openapi/kahvetabela-com-nearby-api-openapi.yml
- filename: kahvetabela-com-partners-api-openapi.yml
  format: yaml
  label: Kahve Tabela Partners API
  slug: kahvetabela-com-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kahvetabela-com/openapi/kahvetabela-com-partners-api-openapi.yml
- filename: kahvetabela-com-place-audio-api-openapi.yml
  format: yaml
  label: Kahve Tabela Place Audio API
  slug: kahvetabela-com-place-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kahvetabela-com/openapi/kahvetabela-com-place-audio-api-openapi.yml
- filename: kahvetabela-com-place-media-api-openapi.yml
  format: yaml
  label: Kahve Tabela Place Media API
  slug: kahvetabela-com-place-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kahvetabela-com/openapi/kahvetabela-com-place-media-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Kahve Tabela Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Kahve Tabela exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Kahve Tabela
provider_slug: kahvetabela-com
slug: kahvetabela-com-agentic-access
source_filename: kahvetabela-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/kahvetabela-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /api/locations\n  method: get\n  operationId: listLocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/nearby\n  method: get\n  operationId: listNearbyLocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/partners/nearby\n  method: get\n  operationId: listPartnerNearbyLocations\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/place-media/{id}\n  method: get\n  operationId: getPlaceMedia\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/place-audio/{id}\n  method: get\n  operationId: getPlaceAudio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/markdown\n  method: get\n  operationId: getAgentMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/kahvetabela-com/agentic-access/kahvetabela-com-agentic-access.yml
summary_line: 6 operations
tags:
- Cultural Heritage
- Mapping
- Open Data
- Turkey
- Travel
---
