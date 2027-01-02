---
acting_count: 0
action_class_counts:
  connected: 13
api_specs:
- filename: scoala-ro-client-api-openapi.yml
  format: yaml
  label: SuperȘcoala Client API
  slug: scoala-ro-client-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoala-ro/openapi/scoala-ro-client-api-openapi.yml
- filename: scoala-ro-public-api-openapi.yml
  format: yaml
  label: SuperȘcoala Public API
  slug: scoala-ro-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoala-ro/openapi/scoala-ro-public-api-openapi.yml
consequence_counts:
  read: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SuperȘcoala Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'SuperȘcoala exposes 13 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SuperȘcoala
provider_slug: scoala-ro
slug: scoala-ro-agentic-access
source_filename: scoala-ro-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/scoala-ro-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 13\n  by_consequence:\n    read: 13\n  human_in_the_loop_required: 0\noperations:\n- path: /public/subjects\n  method: get\n  operationId: listSubjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/grouped-subjects\n  method: get\n  operationId: listGroupedSubjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/courses\n  method: get\n  operationId:\
  \ listCourses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/packages\n  method: get\n  operationId: listPackages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/packages/{parameter}\n  method: get\n  operationId: viewPackage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/autocomplete-lessons\n  method: get\n  operationId: autocompleteLessons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/sitemap-paths\n  method: get\n  operationId: listSitemapPaths\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/button-settings\n  method: get\n  operationId: getButtonSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/breadcrumbs\n  method: post\n  operationId: getBreadcrumbs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /client/subjects/{id}\n  method: get\n  operationId: viewSubject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /client/lessons\n  method: get\n  operationId: listLessons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /client/lessons/{id}\n  method: get\n  operationId:\
  \ viewLesson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /client/search-lessons\n  method: get\n  operationId: searchLessons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/scoala-ro/agentic-access/scoala-ro-agentic-access.yml
summary_line: 13 operations
tags:
- Education
- Platform
- Romania
- Video Lessons
- Interactive
---
