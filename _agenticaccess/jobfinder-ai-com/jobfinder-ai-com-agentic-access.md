---
acting_count: 0
action_class_counts:
  connected: 4
api_specs:
- filename: jobfinder-ai-com-companies-api-openapi.yml
  format: yaml
  label: Jobfinder AI Companies API
  slug: jobfinder-ai-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobfinder-ai-com/openapi/jobfinder-ai-com-companies-api-openapi.yml
- filename: jobfinder-ai-com-discovery-api-openapi.yml
  format: yaml
  label: Jobfinder AI Discovery API
  slug: jobfinder-ai-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobfinder-ai-com/openapi/jobfinder-ai-com-discovery-api-openapi.yml
- filename: jobfinder-ai-com-jobs-api-openapi.yml
  format: yaml
  label: Jobfinder AI Jobs API
  slug: jobfinder-ai-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobfinder-ai-com/openapi/jobfinder-ai-com-jobs-api-openapi.yml
consequence_counts:
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Jobfinder AI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'Jobfinder AI exposes 4 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Jobfinder AI
provider_slug: jobfinder-ai-com
slug: jobfinder-ai-com-agentic-access
source_filename: jobfinder-ai-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/jobfinder-ai-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 4\n  by_consequence:\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1\n  method: get\n  operationId: getJobFinderApiDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/jobs\n  method: get\n  operationId: searchCurrentJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/jobs/{slug}\n  method: get\n  operationId:\
  \ getCurrentJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies\n  method: get\n  operationId: listCompaniesWithCurrentJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/jobfinder-ai-com/agentic-access/jobfinder-ai-com-agentic-access.yml
summary_line: 4 operations
tags:
- Artificial Intelligence
- Job Search
- Automation
- Recruiting
- Software-as-a-Service
- Company
---
