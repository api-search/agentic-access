---
acting_count: 0
action_class_counts:
  connected: 8
api_specs:
- filename: rocketlist-ai-companies-api-openapi.yml
  format: yaml
  label: Rocketlist Companies API
  slug: rocketlist-ai-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketlist-ai/openapi/rocketlist-ai-companies-api-openapi.yml
- filename: rocketlist-ai-headline-stats-api-openapi.yml
  format: yaml
  label: Rocketlist Headline Stats API
  slug: rocketlist-ai-headline-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketlist-ai/openapi/rocketlist-ai-headline-stats-api-openapi.yml
- filename: rocketlist-ai-health-api-openapi.yml
  format: yaml
  label: Rocketlist Health API
  slug: rocketlist-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketlist-ai/openapi/rocketlist-ai-health-api-openapi.yml
- filename: rocketlist-ai-investors-api-openapi.yml
  format: yaml
  label: Rocketlist Investors API
  slug: rocketlist-ai-investors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketlist-ai/openapi/rocketlist-ai-investors-api-openapi.yml
- filename: rocketlist-ai-jobs-api-openapi.yml
  format: yaml
  label: Rocketlist Jobs API
  slug: rocketlist-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketlist-ai/openapi/rocketlist-ai-jobs-api-openapi.yml
- filename: rocketlist-ai-public-api-openapi.yml
  format: yaml
  label: Rocketlist Public API
  slug: rocketlist-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rocketlist-ai/openapi/rocketlist-ai-public-api-openapi.yml
consequence_counts:
  read: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Rocketlist Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Rocketlist exposes 8 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Rocketlist
provider_slug: rocketlist-ai
slug: rocketlist-ai-agentic-access
source_filename: rocketlist-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/rocketlist-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 8\n  by_consequence:\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /api/jobs\n  method: get\n  operationId: searchJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/jobs/filters\n  method: get\n  operationId: getJobFilterOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/jobs/{id}\n  method: get\n  operationId: getJob\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/companies\n  method: get\n  operationId: listCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/companies/{slug}/jobs\n  method: get\n  operationId: getCompanyJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/investors/{slug}/companies\n  method: get\n  operationId: getInvestorPortfolioCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/headline-stats\n  method: get\n  operationId: getHeadlineStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/rocketlist-ai/agentic-access/rocketlist-ai-agentic-access.yml
summary_line: 8 operations
tags:
- Company
- Artificial Intelligence
- Job Matching
- Startups
- Recruiting
---
