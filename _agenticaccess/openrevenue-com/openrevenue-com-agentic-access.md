---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 19
api_specs:
- filename: openrevenue-com-account-api-openapi.yml
  format: yaml
  label: OpenRevenue Account API
  slug: openrevenue-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrevenue-com/openapi/openrevenue-com-account-api-openapi.yml
- filename: openrevenue-com-analytics-api-openapi.yml
  format: yaml
  label: OpenRevenue Analytics API
  slug: openrevenue-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrevenue-com/openapi/openrevenue-com-analytics-api-openapi.yml
- filename: openrevenue-com-funnels-api-openapi.yml
  format: yaml
  label: OpenRevenue Funnels API
  slug: openrevenue-com-funnels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrevenue-com/openapi/openrevenue-com-funnels-api-openapi.yml
- filename: openrevenue-com-performance-api-openapi.yml
  format: yaml
  label: OpenRevenue Performance API
  slug: openrevenue-com-performance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrevenue-com/openapi/openrevenue-com-performance-api-openapi.yml
- filename: openrevenue-com-visitors-api-openapi.yml
  format: yaml
  label: OpenRevenue Visitors API
  slug: openrevenue-com-visitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrevenue-com/openapi/openrevenue-com-visitors-api-openapi.yml
consequence_counts:
  read: 19
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: OpenRevenue Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 23
overview: 'OpenRevenue exposes 23 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: OpenRevenue
provider_slug: openrevenue-com
slug: openrevenue-com-agentic-access
source_filename: openrevenue-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/openrevenue-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 19\n    acting: 4\n  by_consequence:\n    read: 19\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/projects\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects\n  method: post\n  operationId: createProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{domain}\n  method: get\n  operationId: getProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{domain}\n  method: patch\n  operationId: updateProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{domain}\n  method: delete\n  operationId: deleteProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/projects/{domain}/stats\n  method: get\n  operationId: getProjectStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{domain}/timeseries\n  method: get\n  operationId: getProjectTimeseries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{domain}/pages\n  method: get\n  operationId: getProjectPages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{domain}/referrers\n  method: get\n  operationId: getProjectReferrers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{domain}/countries\n\
  \  method: get\n  operationId: getProjectCountries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{domain}/cities\n  method: get\n  operationId: getProjectCities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{domain}/devices\n  method: get\n  operationId: getProjectDevices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{domain}/browsers\n  method: get\n  operationId: getProjectBrowsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{domain}/os\n  method: get\n  operationId: getProjectOs\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{domain}/events\n  method: get\n  operationId: getProjectEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{domain}/goals\n  method: get\n  operationId: getProjectGoals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{domain}/bots\n  method: get\n  operationId: getProjectBots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{domain}/install/verify\n  method: post\n  operationId: verifyProjectInstall\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{domain}/export\n  method: get\n  operationId: exportProjectCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{domain}/visitors\n  method: get\n  operationId: listVisitors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{domain}/visitors/{visitorId}\n  method: get\n  operationId: getVisitor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{domain}/performance\n  method: get\n  operationId: getPerformance\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{domain}/funnels\n  method: get\n  operationId: listFunnels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/openrevenue-com/agentic-access/openrevenue-com-agentic-access.yml
summary_line: 23 operations · 4 acting
tags:
- Analytics
- Web
- Privacy
- Revenue
- Marketing
- Company
---
