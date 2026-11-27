---
acting_count: 0
action_class_counts:
  connected: 7
api_specs:
- filename: neverapply-co-expiredjobs-api-openapi.yml
  format: yaml
  label: NeverApply Expired Jobs API
  slug: neverapply-co-expiredjobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neverapply-co/openapi/neverapply-co-expiredjobs-api-openapi.yml
- filename: neverapply-co-feed-api-openapi.yml
  format: yaml
  label: NeverApply Feed API
  slug: neverapply-co-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neverapply-co/openapi/neverapply-co-feed-api-openapi.yml
- filename: neverapply-co-jobs-api-openapi.yml
  format: yaml
  label: NeverApply Jobs API
  slug: neverapply-co-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neverapply-co/openapi/neverapply-co-jobs-api-openapi.yml
- filename: neverapply-co-meta-api-openapi.yml
  format: yaml
  label: NeverApply Meta API
  slug: neverapply-co-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neverapply-co/openapi/neverapply-co-meta-api-openapi.yml
- filename: neverapply-co-search-api-openapi.yml
  format: yaml
  label: NeverApply Search API
  slug: neverapply-co-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neverapply-co/openapi/neverapply-co-search-api-openapi.yml
consequence_counts:
  read: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: NeverApply Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'NeverApply exposes 7 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: NeverApply
provider_slug: neverapply-co
slug: neverapply-co-agentic-access
source_filename: neverapply-co-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/neverapply-co-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 7\n  by_consequence:\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/jobs/search\n  method: get\n  operationId: searchJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/feed\n  method: get\n  operationId: feedJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/expired\n  method: get\n  operationId: expiredJobs\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{job}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/meta/countries\n  method: get\n  operationId: listCountries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/meta/categories\n  method: get\n  operationId: listCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/meta/ats-sources\n  method: get\n  operationId: listAtsSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/neverapply-co/agentic-access/neverapply-co-agentic-access.yml
summary_line: 7 operations
tags:
- Artificial Intelligence
- Job Search
- Automation
- Recruiting
- Software-as-a-Service
---
