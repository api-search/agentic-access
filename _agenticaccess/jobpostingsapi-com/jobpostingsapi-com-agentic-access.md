---
acting_count: 0
action_class_counts:
  connected: 14
api_specs:
- filename: jobpostingsapi-com-companies-api-openapi.yml
  format: yaml
  label: JobPostings API Companies API
  slug: jobpostingsapi-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobpostingsapi-com/openapi/jobpostingsapi-com-companies-api-openapi.yml
- filename: jobpostingsapi-com-feeds-api-openapi.yml
  format: yaml
  label: JobPostings API Feeds API
  slug: jobpostingsapi-com-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobpostingsapi-com/openapi/jobpostingsapi-com-feeds-api-openapi.yml
- filename: jobpostingsapi-com-health-api-openapi.yml
  format: yaml
  label: JobPostings API Health API
  slug: jobpostingsapi-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobpostingsapi-com/openapi/jobpostingsapi-com-health-api-openapi.yml
- filename: jobpostingsapi-com-jobs-api-openapi.yml
  format: yaml
  label: JobPostings API Jobs API
  slug: jobpostingsapi-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobpostingsapi-com/openapi/jobpostingsapi-com-jobs-api-openapi.yml
- filename: jobpostingsapi-com-sources-api-openapi.yml
  format: yaml
  label: JobPostings API Sources API
  slug: jobpostingsapi-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobpostingsapi-com/openapi/jobpostingsapi-com-sources-api-openapi.yml
- filename: jobpostingsapi-com-taxonomy-api-openapi.yml
  format: yaml
  label: JobPostings API Taxonomy API
  slug: jobpostingsapi-com-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobpostingsapi-com/openapi/jobpostingsapi-com-taxonomy-api-openapi.yml
- filename: jobpostingsapi-com-tools-api-openapi.yml
  format: yaml
  label: JobPostings API Tools API
  slug: jobpostingsapi-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobpostingsapi-com/openapi/jobpostingsapi-com-tools-api-openapi.yml
consequence_counts:
  read: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: JobPostings API Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'JobPostings API exposes 14 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: JobPostings API
provider_slug: jobpostingsapi-com
slug: jobpostingsapi-com-agentic-access
source_filename: jobpostingsapi-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: generated\nsource: openapi/jobpostingsapi-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 14\n  by_consequence:\n    read: 14\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/jobs/search\n  method: get\n  operationId: searchJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{id}\n  method: get\n  operationId: getJobById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/count\n  method: get\n  operationId: countJobs\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/feeds/new\n  method: get\n  operationId: getNewJobsFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/feeds/updated\n  method: get\n  operationId: getUpdatedJobsFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/feeds/closed\n  method: get\n  operationId: getClosedJobsFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{slug}/jobs\n  method: get\n  operationId: getCompanyJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /v1/companies/{slug}/job-count\n  method: get\n  operationId: getCompanyJobCount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/job-count\n  method: get\n  operationId: getCompanyJobCountByDomain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources\n  method: get\n  operationId: listSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/taxonomy/skills\n  method: get\n  operationId: listSkillsTaxonomy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/taxonomy/locations\n  method: get\n  operationId:\
  \ listLocationsTaxonomy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools/ats-detector\n  method: get\n  operationId: detectCompanyAts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/jobpostingsapi-com/agentic-access/jobpostingsapi-com-agentic-access.yml
summary_line: 14 operations
tags:
- Company
- Job Postings
- Applicant Tracking
- Recruiting
- Data API
---
