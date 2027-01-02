---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 18
api_specs:
- filename: performyard-auth-api-openapi.yml
  format: yaml
  label: Performyard Auth API
  slug: performyard-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/performyard/openapi/performyard-auth-api-openapi.yml
- filename: performyard-companies-api-openapi.yml
  format: yaml
  label: Performyard Companies API
  slug: performyard-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/performyard/openapi/performyard-companies-api-openapi.yml
- filename: performyard-compensation-api-openapi.yml
  format: yaml
  label: Performyard Compensation API
  slug: performyard-compensation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/performyard/openapi/performyard-compensation-api-openapi.yml
- filename: performyard-employees-api-openapi.yml
  format: yaml
  label: Performyard Employees API
  slug: performyard-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/performyard/openapi/performyard-employees-api-openapi.yml
- filename: performyard-goals-api-openapi.yml
  format: yaml
  label: Performyard Goals API
  slug: performyard-goals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/performyard/openapi/performyard-goals-api-openapi.yml
- filename: performyard-health-api-openapi.yml
  format: yaml
  label: Performyard Health API
  slug: performyard-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/performyard/openapi/performyard-health-api-openapi.yml
- filename: performyard-reporting-api-openapi.yml
  format: yaml
  label: Performyard Reporting API
  slug: performyard-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/performyard/openapi/performyard-reporting-api-openapi.yml
- filename: performyard-review-cycles-api-openapi.yml
  format: yaml
  label: Performyard Review Cycles API
  slug: performyard-review-cycles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/performyard/openapi/performyard-review-cycles-api-openapi.yml
- filename: performyard-review-templates-api-openapi.yml
  format: yaml
  label: Performyard Review Templates API
  slug: performyard-review-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/performyard/openapi/performyard-review-templates-api-openapi.yml
- filename: performyard-reviews-api-openapi.yml
  format: yaml
  label: Performyard Reviews API
  slug: performyard-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/performyard/openapi/performyard-reviews-api-openapi.yml
- filename: performyard-roles-api-openapi.yml
  format: yaml
  label: Performyard Roles API
  slug: performyard-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/performyard/openapi/performyard-roles-api-openapi.yml
- filename: performyard-swagger-api-openapi.yml
  format: yaml
  label: Performyard Swagger API
  slug: performyard-swagger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/performyard/openapi/performyard-swagger-api-openapi.yml
consequence_counts:
  read: 18
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Performyard Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 27
overview: 'Performyard exposes 27 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Performyard
provider_slug: performyard
slug: performyard-agentic-access
source_filename: performyard-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: generated\nsource: openapi/performyard-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 27\n  by_action_class:\n    connected: 18\n    acting: 9\n  by_consequence:\n    read: 18\n    write: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /swagger.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/data-fields/employee\n  method: get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/verify\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/compensation-cycles\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/compensation-cycles/{cycleId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/compensation-cycles/{cycleId}/compensation-decisions\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/employees\n  method: get\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/employees\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/employees\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/employees/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/employees/{id}\n  method: patch\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/goal-categories\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/goal-outlooks\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/goals\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/goals\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n   \
  \   human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/goals/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/goals/{id}\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/goals/{id}/update-progress\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/reports\n  method: get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reports/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/review-cycles\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/review-cycles/{reviewCycleId}/subjects\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/review-templates\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/reviews\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/roles\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/employees\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/performyard/agentic-access/performyard-agentic-access.yml
summary_line: 27 operations · 9 acting
tags:
- Human Resources
- Performance Management
- Artificial Intelligence
- Software-as-a-Service
- Employee Engagement
- Company
---
