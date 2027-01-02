---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: usetrackly-app-companies-api-openapi.yml
  format: yaml
  label: Trackly Companies API
  slug: usetrackly-app-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usetrackly-app/openapi/usetrackly-app-companies-api-openapi.yml
- filename: usetrackly-app-jobs-api-openapi.yml
  format: yaml
  label: Trackly Jobs API
  slug: usetrackly-app-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usetrackly-app/openapi/usetrackly-app-jobs-api-openapi.yml
- filename: usetrackly-app-user-api-openapi.yml
  format: yaml
  label: Trackly User API
  slug: usetrackly-app-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usetrackly-app/openapi/usetrackly-app-user-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Trackly Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Trackly exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Trackly
provider_slug: usetrackly-app
slug: usetrackly-app-agentic-access
source_filename: usetrackly-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/usetrackly-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/jobs\n  method: get\n  operationId: listJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/jobs/{id}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies\n  method: get\n  operationId: listCompanies\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/search\n  method: get\n  operationId: searchCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/usetrackly-app/agentic-access/usetrackly-app-agentic-access.yml
summary_line: 6 operations
tags:
- Job Search
- Student Recruiting
- AI Agents
- Career Page Monitoring
---
