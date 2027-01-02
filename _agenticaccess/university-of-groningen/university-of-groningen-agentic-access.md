---
acting_count: 0
action_class_counts:
  connected: 10
api_specs:
- filename: university-of-groningen-academic-years-api-openapi.yml
  format: yaml
  label: University of Groningen Academic Years API
  slug: university-of-groningen-academic-years-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-groningen/openapi/university-of-groningen-academic-years-api-openapi.yml
- filename: university-of-groningen-courses-api-openapi.yml
  format: yaml
  label: University of Groningen Courses API
  slug: university-of-groningen-courses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-groningen/openapi/university-of-groningen-courses-api-openapi.yml
- filename: university-of-groningen-oai-pmh-api-openapi.yml
  format: yaml
  label: University of Groningen OAI PMH API
  slug: university-of-groningen-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-groningen/openapi/university-of-groningen-oai-pmh-api-openapi.yml
- filename: university-of-groningen-option-lists-api-openapi.yml
  format: yaml
  label: University of Groningen Option Lists API
  slug: university-of-groningen-option-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-groningen/openapi/university-of-groningen-option-lists-api-openapi.yml
- filename: university-of-groningen-organization-api-openapi.yml
  format: yaml
  label: University of Groningen Organization API
  slug: university-of-groningen-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-groningen/openapi/university-of-groningen-organization-api-openapi.yml
- filename: university-of-groningen-programmes-api-openapi.yml
  format: yaml
  label: University of Groningen Programmes API
  slug: university-of-groningen-programmes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-groningen/openapi/university-of-groningen-programmes-api-openapi.yml
consequence_counts:
  read: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: University of Groningen Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'University of Groningen exposes 10 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: University of Groningen
provider_slug: university-of-groningen
slug: university-of-groningen-agentic-access
source_filename: university-of-groningen-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: generated\nsource: openapi/university-of-groningen-academic-years-api-openapi.yml, openapi/university-of-groningen-courses-api-openapi.yml,\n  openapi/university-of-groningen-oai-pmh-api-openapi.yml, openapi/university-of-groningen-option-lists-api-openapi.yml,\n  openapi/university-of-groningen-organization-api-openapi.yml, openapi/university-of-groningen-programmes-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 10\n  by_consequence:\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /year-status\n  method: get\n  operationId: listAcademicYears\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /year/next-academic-year-start-date\n  method: get\n  operationId: getNextAcademicYearStartDate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{academicYear}/course\n  method: get\n  operationId: searchCourses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{academicYear}/course/{courseCode}\n  method: get\n  operationId: getCourse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{academicYear}/course/page/{courseCode}\n  method: get\n  operationId: getCoursePage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /{academicYear}/course-offering\n  method: get\n  operationId: listCourseOfferings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oai\n  method: get\n  operationId: oaiPmhRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{academicYear}/option-list\n  method: get\n  operationId: listOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orgunit/faculties-and-universities\n  method: get\n  operationId: listFacultiesAndUniversities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{academicYear}/program\n  method: get\n  operationId: searchPrograms\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/university-of-groningen/agentic-access/university-of-groningen-agentic-access.yml
summary_line: 10 operations
tags:
- Education
- Higher Education
- University
- Netherlands
- Europe
- Research
- Research Data
- Course Catalog
- Identity Federation
- OAI-PMH
- Library
- Metadata
- Open Data
---
