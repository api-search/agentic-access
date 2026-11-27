---
acting_count: 0
action_class_counts:
  connected: 4
api_specs:
- filename: cyberjobs-cc-jobs-api-openapi.yml
  format: yaml
  label: CyberJobs.cc Jobs API
  slug: cyberjobs-cc-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberjobs-cc/openapi/cyberjobs-cc-jobs-api-openapi.yml
- filename: cyberjobs-cc-pay-csv-api-openapi.yml
  format: yaml
  label: CyberJobs.cc Pay.csv API
  slug: cyberjobs-cc-pay-csv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberjobs-cc/openapi/cyberjobs-cc-pay-csv-api-openapi.yml
- filename: cyberjobs-cc-pay-json-api-openapi.yml
  format: yaml
  label: CyberJobs.cc Pay.json API
  slug: cyberjobs-cc-pay-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberjobs-cc/openapi/cyberjobs-cc-pay-json-api-openapi.yml
- filename: cyberjobs-cc-roles-json-api-openapi.yml
  format: yaml
  label: CyberJobs.cc Roles.json API
  slug: cyberjobs-cc-roles-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberjobs-cc/openapi/cyberjobs-cc-roles-json-api-openapi.yml
consequence_counts:
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CyberJobs.cc Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'CyberJobs.cc exposes 4 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CyberJobs.cc
provider_slug: cyberjobs-cc
slug: cyberjobs-cc-agentic-access
source_filename: cyberjobs-cc-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-14'\nmethod: generated\nsource: openapi/cyberjobs-cc-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 4\n  by_consequence:\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /roles.json\n  method: get\n  operationId: getOpenRoles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pay.json\n  method: get\n  operationId: getPayByWorkType\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pay.csv\n  method: get\n  operationId: getPayByWorkTypeCsv\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/jobs\n  method: get\n  operationId: searchJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/cyberjobs-cc/agentic-access/cyberjobs-cc-agentic-access.yml
summary_line: 4 operations
tags:
- Cybersecurity Jobs
- Job Board
- Salary Data
- Remote Work
- Security Hiring
- Employer Listings
---
