---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: university-of-toronto-courses-api-openapi.yml
  format: yaml
  label: University of Toronto Courses API
  slug: university-of-toronto-courses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-toronto/openapi/university-of-toronto-courses-api-openapi.yml
- filename: university-of-toronto-reference-data-api-openapi.yml
  format: yaml
  label: University of Toronto Reference Data API
  slug: university-of-toronto-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-toronto/openapi/university-of-toronto-reference-data-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: University of Toronto Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'University of Toronto exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: University of Toronto
provider_slug: university-of-toronto
slug: university-of-toronto-agentic-access
source_filename: university-of-toronto-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: generated\nsource: openapi/university-of-toronto-courses-api-openapi.yml, openapi/university-of-toronto-reference-data-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /getPageableCourses\n  method: post\n  operationId: getPageableCourses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /getCourses\n  method: post\n  operationId: getCourses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /getCoursesByCodeAndSectionCode/{code}\n  method: get\n  operationId: getCoursesByCodeAndSectionCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reference-data\n  method: get\n  operationId: getReferenceData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /current-session\n  method: get\n  operationId: getCurrentSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /getMatchingDivisions\n  method: get\n  operationId: getMatchingDivisions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/university-of-toronto/agentic-access/university-of-toronto-agentic-access.yml
summary_line: 6 operations
tags:
- University
- Higher Education
- Education
- Canada
- U15
- Research
- Course Catalog
- Identity Federation
- Research Data
- Institutional Repository
- Library
- Public Research University
---
