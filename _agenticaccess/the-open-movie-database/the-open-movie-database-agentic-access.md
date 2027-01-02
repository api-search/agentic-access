---
acting_count: 0
action_class_counts:
  connected: 2
api_specs:
- filename: the-open-movie-database-search-api-openapi.yml
  format: yaml
  label: The Open Movie Database Search API
  slug: the-open-movie-database-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-open-movie-database/openapi/the-open-movie-database-search-api-openapi.yml
- filename: the-open-movie-database-search-parameter-api-openapi.yml
  format: yaml
  label: The Open Movie Database Search Parameter API
  slug: the-open-movie-database-search-parameter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-open-movie-database/openapi/the-open-movie-database-search-parameter-api-openapi.yml
- filename: the-open-movie-database-title-parameter-api-openapi.yml
  format: yaml
  label: The Open Movie Database Title Parameter API
  slug: the-open-movie-database-title-parameter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-open-movie-database/openapi/the-open-movie-database-title-parameter-api-openapi.yml
- filename: the-open-movie-database-id-parameter-api-openapi.yml
  format: yaml
  label: The Open Movie Database ID Parameter API
  slug: the-open-movie-database-id-parameter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-open-movie-database/openapi/the-open-movie-database-id-parameter-api-openapi.yml
- filename: the-open-movie-database-movies-api-openapi.yml
  format: yaml
  label: The Open Movie Database Movies API
  slug: the-open-movie-database-movies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-open-movie-database/openapi/the-open-movie-database-movies-api-openapi.yml
consequence_counts:
  read: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: The Open Movie Database Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 2
overview: 'The Open Movie Database exposes 2 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: The Open Movie Database
provider_slug: the-open-movie-database
slug: the-open-movie-database-agentic-access
source_filename: the-open-movie-database-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/the-open-movie-database-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 2\n  by_action_class:\n    connected: 2\n  by_consequence:\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: getMovie\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  operationId: searchMovies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/the-open-movie-database/agentic-access/the-open-movie-database-agentic-access.yml
summary_line: 2 operations
tags:
- Entertainment
- Movies
- Television
- IMDb
- Metadata
- Video
- Public APIs
- Ratings
- Posters
- Open Data
---
