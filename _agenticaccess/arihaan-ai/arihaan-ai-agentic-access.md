---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 24
api_specs:
- filename: arihaan-ai-balance-api-openapi.yml
  format: yaml
  label: Arihaan Balance API
  slug: arihaan-ai-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arihaan-ai/openapi/arihaan-ai-balance-api-openapi.yml
- filename: arihaan-ai-companies-api-openapi.yml
  format: yaml
  label: Arihaan Companies API
  slug: arihaan-ai-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arihaan-ai/openapi/arihaan-ai-companies-api-openapi.yml
- filename: arihaan-ai-export-api-openapi.yml
  format: yaml
  label: Arihaan Export API
  slug: arihaan-ai-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arihaan-ai/openapi/arihaan-ai-export-api-openapi.yml
- filename: arihaan-ai-feed-api-openapi.yml
  format: yaml
  label: Arihaan Feed API
  slug: arihaan-ai-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arihaan-ai/openapi/arihaan-ai-feed-api-openapi.yml
- filename: arihaan-ai-jobs-api-openapi.yml
  format: yaml
  label: Arihaan Jobs API
  slug: arihaan-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arihaan-ai/openapi/arihaan-ai-jobs-api-openapi.yml
- filename: arihaan-ai-meta-api-openapi.yml
  format: yaml
  label: Arihaan Meta API
  slug: arihaan-ai-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arihaan-ai/openapi/arihaan-ai-meta-api-openapi.yml
- filename: arihaan-ai-people-api-openapi.yml
  format: yaml
  label: Arihaan People API
  slug: arihaan-ai-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arihaan-ai/openapi/arihaan-ai-people-api-openapi.yml
- filename: arihaan-ai-profile-api-openapi.yml
  format: yaml
  label: Arihaan Profile API
  slug: arihaan-ai-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arihaan-ai/openapi/arihaan-ai-profile-api-openapi.yml
- filename: arihaan-ai-rates-api-openapi.yml
  format: yaml
  label: Arihaan Rates API
  slug: arihaan-ai-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arihaan-ai/openapi/arihaan-ai-rates-api-openapi.yml
- filename: arihaan-ai-usage-api-openapi.yml
  format: yaml
  label: Arihaan Usage API
  slug: arihaan-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arihaan-ai/openapi/arihaan-ai-usage-api-openapi.yml
consequence_counts:
  read: 24
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Arihaan Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 27
overview: 'Arihaan exposes 27 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Arihaan
provider_slug: arihaan-ai
slug: arihaan-ai-agentic-access
source_filename: arihaan-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/arihaan-ai-jobs-openapi.yml, openapi/arihaan-ai-people-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 27\n  by_action_class:\n    connected: 24\n    acting: 3\n  by_consequence:\n    read: 24\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/jobs\n  method: get\n  operationId: searchJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/search\n  method: post\n  operationId: searchJobsPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/jobs/count\n  method: get\n  operationId: countJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/salary\n  method: get\n  operationId: salaryBenchmark\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/salary\n  method: post\n  operationId: salaryBenchmarkPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/skills\n  method: get\n  operationId: jobSkills\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/jobs/skills\n  method: post\n  operationId: jobSkillsPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{job_id}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/batch\n  method: post\n  operationId: getJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/feed/jobs\n  method: get\n  operationId: jobFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/feed/closed\n  method:\
  \ get\n  operationId: closedJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/export\n  method: get\n  operationId: exportJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies\n  method: get\n  operationId: findCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{key}\n  method: get\n  operationId: getCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/preview\n  method: get\n  operationId: searchJobsPreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/search/preview\n  method: post\n  operationId: searchJobsPreviewPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/full\n  method: get\n  operationId: searchJobsFull\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/search/full\n  method: post\n  operationId: searchJobsFullPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/balance\n  method: get\n  operationId: getBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rates\n  method: get\n  operationId: getRates\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/meta\n  method: get\n  operationId: describeCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/people\n  method: get\n  operationId: listPeople\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/people/search\n  method: post\n  operationId: searchPeople\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/people/count\n  method:\
  \ post\n  operationId: countPeople\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/people/batch\n  method: post\n  operationId: getPeople\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/profile\n  method: put\n  operationId: setProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/arihaan-ai/agentic-access/arihaan-ai-agentic-access.yml
summary_line: 27 operations · 3 acting
tags:
- Company
- Job
- Job Postings
- Labor Market Data
- Company Data
- People Data
- B2B Data
- MCP
- Recruiting
---
