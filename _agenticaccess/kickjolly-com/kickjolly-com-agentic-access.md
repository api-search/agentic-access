---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: kickjolly-com-clubs-api-openapi.yml
  format: yaml
  label: Kickjolly Clubs API
  slug: kickjolly-com-clubs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kickjolly-com/openapi/kickjolly-com-clubs-api-openapi.yml
- filename: kickjolly-com-stories-api-openapi.yml
  format: yaml
  label: Kickjolly Stories API
  slug: kickjolly-com-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kickjolly-com/openapi/kickjolly-com-stories-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Kickjolly Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Kickjolly exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Kickjolly
provider_slug: kickjolly-com
slug: kickjolly-com-agentic-access
source_filename: kickjolly-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/kickjolly-com-openapi.yml, openapi/kickjolly-com.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /search\n  method: get\n  operationId: searchStories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /story/{id}\n  method: get\n  operationId: getStory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clubs\n  method: get\n  operationId: listClubs\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  operationId: searchStories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /story/{id}\n  method: get\n  operationId: getStory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /clubs\n  method: get\n  operationId: listClubs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/kickjolly-com/agentic-access/kickjolly-com-agentic-access.yml
summary_line: 6 operations
tags:
- Football
- News
- Community
- Sports
- Media
- Company
---
