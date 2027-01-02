---
acting_count: 0
action_class_counts:
  connected: 4
api_specs:
- filename: remoteyes-io-companies-api-openapi.yml
  format: yaml
  label: remoteYes Companies API
  slug: remoteyes-io-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remoteyes-io/openapi/remoteyes-io-companies-api-openapi.yml
- filename: remoteyes-io-filters-api-openapi.yml
  format: yaml
  label: remoteYes Filters API
  slug: remoteyes-io-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remoteyes-io/openapi/remoteyes-io-filters-api-openapi.yml
- filename: remoteyes-io-jobs-api-openapi.yml
  format: yaml
  label: remoteYes Jobs API
  slug: remoteyes-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remoteyes-io/openapi/remoteyes-io-jobs-api-openapi.yml
consequence_counts:
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: remoteYes Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'remoteYes exposes 4 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: remoteYes
provider_slug: remoteyes-io
slug: remoteyes-io-agentic-access
source_filename: remoteyes-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: generated\nsource: openapi/remoteyes-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 4\n  by_consequence:\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/companies\n  method: get\n  operationId: search_companies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/jobs\n  method: get\n  operationId: search_jobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/jobs/{id}\n  method: get\n  operationId: get_job\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/filters\n  method: get\n  operationId: get_filters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/remoteyes-io/agentic-access/remoteyes-io-agentic-access.yml
summary_line: 4 operations
tags:
- Company
- Remote Jobs
- AI
- Job Matching
- Career Platform
---
