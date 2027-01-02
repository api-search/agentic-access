---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: la-truite-com-beschikbaarheid-api-openapi.yml
  format: yaml
  label: La Truite d'Argent Beschikbaarheid API
  slug: la-truite-com-beschikbaarheid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/la-truite-com/openapi/la-truite-com-beschikbaarheid-api-openapi.yml
- filename: la-truite-com-boeken-api-openapi.yml
  format: yaml
  label: La Truite d'Argent Boeken API
  slug: la-truite-com-boeken-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/la-truite-com/openapi/la-truite-com-boeken-api-openapi.yml
- filename: la-truite-com-informatie-api-openapi.yml
  format: yaml
  label: La Truite d'Argent Informatie API
  slug: la-truite-com-informatie-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/la-truite-com/openapi/la-truite-com-informatie-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: La Truite d'Argent Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'La Truite d''Argent exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: La Truite d'Argent
provider_slug: la-truite-com
slug: la-truite-com-agentic-access
source_filename: la-truite-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-14'\nmethod: generated\nsource: openapi/la-truite-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /info\n  method: get\n  operationId: getResortInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accommodaties\n  method: get\n  operationId: getAccommodations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /beschikbaarheid\n  method: get\n  operationId: getAvailability\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /restaurant\n  method: get\n  operationId: getRestaurantAvailability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /camper-beschikbaarheid\n  method: get\n  operationId: getCamperAvailability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quote\n  method: post\n  operationId: calculateQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/la-truite-com/agentic-access/la-truite-com-agentic-access.yml
summary_line: 6 operations
tags:
- Hospitality
- Travel
- Boutique
- Romantic Getaway
- Ardennes
---
