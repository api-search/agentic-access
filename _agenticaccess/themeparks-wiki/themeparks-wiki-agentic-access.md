---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: themeparks-wiki-destinations-api-openapi.yml
  format: yaml
  label: ThemeParks.wiki Destinations API
  slug: themeparks-wiki-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/themeparks-wiki/openapi/themeparks-wiki-destinations-api-openapi.yml
- filename: themeparks-wiki-entities-api-openapi.yml
  format: yaml
  label: ThemeParks.wiki Entities API
  slug: themeparks-wiki-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/themeparks-wiki/openapi/themeparks-wiki-entities-api-openapi.yml
- filename: themeparks-wiki-entity-api-openapi.yml
  format: yaml
  label: ThemeParks.wiki Entity API
  slug: themeparks-wiki-entity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/themeparks-wiki/openapi/themeparks-wiki-entity-api-openapi.yml
- filename: themeparks-wiki-me-api-openapi.yml
  format: yaml
  label: ThemeParks.wiki Me API
  slug: themeparks-wiki-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/themeparks-wiki/openapi/themeparks-wiki-me-api-openapi.yml
- filename: themeparks-wiki-search-api-openapi.yml
  format: yaml
  label: ThemeParks.wiki Search API
  slug: themeparks-wiki-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/themeparks-wiki/openapi/themeparks-wiki-search-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ThemeParks.wiki Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'ThemeParks.wiki exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ThemeParks.wiki
provider_slug: themeparks-wiki
slug: themeparks-wiki-agentic-access
source_filename: themeparks-wiki-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/themeparks-wiki-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /destinations\n  method: get\n  operationId: getDestinations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entity/{entityID}\n  method: get\n  operationId: getEntity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entity/{entityID}/children\n  method: get\n  operationId:\
  \ getEntityChildren\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entity/{entityID}/live\n  method: get\n  operationId: getEntityLiveData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entity/{entityID}/schedule\n  method: get\n  operationId: getEntitySchedule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entity/{entityID}/schedule/{year}/{month}\n  method: get\n  operationId: getEntityScheduleByMonth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/themeparks-wiki/agentic-access/themeparks-wiki-agentic-access.yml
summary_line: 6 operations
tags:
- Entertainment
- Real-Time
- Theme Parks
- Wait Times
- Travel
---
