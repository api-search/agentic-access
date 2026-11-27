---
acting_count: 0
action_class_counts:
  connected: 5
api_specs:
- filename: knownottinghill-com-agent-api-openapi.yml
  format: yaml
  label: KnowNottingHill Agent API
  slug: knownottinghill-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knownottinghill-com/openapi/knownottinghill-com-agent-api-openapi.yml
- filename: knownottinghill-com-places-api-openapi.yml
  format: yaml
  label: KnowNottingHill Places API
  slug: knownottinghill-com-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knownottinghill-com/openapi/knownottinghill-com-places-api-openapi.yml
consequence_counts:
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: KnowNottingHill Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'KnowNottingHill exposes 5 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: KnowNottingHill
provider_slug: knownottinghill-com
slug: knownottinghill-com-agentic-access
source_filename: knownottinghill-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/knownottinghill-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 5\n  by_consequence:\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/places\n  method: get\n  operationId: listPlaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/places/{slug}\n  method: get\n  operationId: getPlace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/places/nearby\n  method: get\n  operationId: listNearbyPlaces\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/places\n  method: get\n  operationId: searchAgentPlaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/catalogue\n  method: get\n  operationId: getAgentCatalogue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/knownottinghill-com/agentic-access/knownottinghill-com-agentic-access.yml
summary_line: 5 operations
tags:
- Community
- guide
- London
- Notting Hill
- Neighborhood
---
