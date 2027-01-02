---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: psychologieetserenite-com-articles-api-openapi.yml
  format: yaml
  label: Psychologie et Sérénité Articles API
  slug: psychologieetserenite-com-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/psychologieetserenite-com/openapi/psychologieetserenite-com-articles-api-openapi.yml
- filename: psychologieetserenite-com-books-api-openapi.yml
  format: yaml
  label: Psychologie et Sérénité Books API
  slug: psychologieetserenite-com-books-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/psychologieetserenite-com/openapi/psychologieetserenite-com-books-api-openapi.yml
- filename: psychologieetserenite-com-concepts-api-openapi.yml
  format: yaml
  label: Psychologie et Sérénité Concepts API
  slug: psychologieetserenite-com-concepts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/psychologieetserenite-com/openapi/psychologieetserenite-com-concepts-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Psychologie et Sérénité Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Psychologie et Sérénité exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Psychologie et Sérénité
provider_slug: psychologieetserenite-com
slug: psychologieetserenite-com-agentic-access
source_filename: psychologieetserenite-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/psychologieetserenite-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /concepts\n  method: get\n  operationId: listConcepts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /concepts/{slug}\n  method: get\n  operationId: getConcept\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /articles\n  method: get\n  operationId: listArticles\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /articles/{slug}\n  method: get\n  operationId: getArticle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books\n  method: get\n  operationId: listBooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /books/{slug}\n  method: get\n  operationId: getBook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/psychologieetserenite-com/agentic-access/psychologieetserenite-com-agentic-access.yml
summary_line: 6 operations
tags:
- Psychology
- CBT
- Mental Health
- AI Tools
- Open Data
---
