---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 19
api_specs:
- filename: bordfeed-billing-api-openapi.yml
  format: yaml
  label: Bordfeed Billing API
  slug: bordfeed-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bordfeed/openapi/bordfeed-billing-api-openapi.yml
- filename: bordfeed-companies-api-openapi.yml
  format: yaml
  label: Bordfeed Companies API
  slug: bordfeed-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bordfeed/openapi/bordfeed-companies-api-openapi.yml
- filename: bordfeed-feeds-api-openapi.yml
  format: yaml
  label: Bordfeed Feeds API
  slug: bordfeed-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bordfeed/openapi/bordfeed-feeds-api-openapi.yml
- filename: bordfeed-jobs-api-openapi.yml
  format: yaml
  label: Bordfeed Jobs API
  slug: bordfeed-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bordfeed/openapi/bordfeed-jobs-api-openapi.yml
- filename: bordfeed-search-api-openapi.yml
  format: yaml
  label: Bordfeed Search API
  slug: bordfeed-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bordfeed/openapi/bordfeed-search-api-openapi.yml
- filename: bordfeed-system-api-openapi.yml
  format: yaml
  label: Bordfeed System API
  slug: bordfeed-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bordfeed/openapi/bordfeed-system-api-openapi.yml
- filename: bordfeed-templates-api-openapi.yml
  format: yaml
  label: Bordfeed Templates API
  slug: bordfeed-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bordfeed/openapi/bordfeed-templates-api-openapi.yml
consequence_counts:
  read: 19
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Bordfeed Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 23
overview: 'Bordfeed exposes 23 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Bordfeed
provider_slug: bordfeed
slug: bordfeed-agentic-access
source_filename: bordfeed-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: generated\nsource: openapi/bordfeed.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 19\n    acting: 4\n  by_consequence:\n    read: 19\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feeds\n  method: post\n  operationId: createFeed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /feeds\n  method: get\n  operationId: listFeeds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feeds/{id}\n  method: get\n  operationId: getFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feeds/{id}\n  method: patch\n  operationId: updateFeed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /feeds/{id}\n  method: delete\n  operationId: deleteFeed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /feeds/{id}/jobs\n  method: get\n  operationId: pollFeedJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feeds/{id}/export\n  method: get\n  operationId: exportFeedJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies\n  method: get\n  operationId: listCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/trending\n  method: get\n  operationId: getTrendingCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /companies/export\n  method: get\n  operationId: exportCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{id}\n  method: get\n  operationId: getCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{id}/jobs\n  method: get\n  operationId: getCompanyJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{id}/similar\n  method: get\n  operationId: getSimilarCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates\n  method: get\n  operationId: listTemplates\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates/{id}/preview\n  method: get\n  operationId: previewTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs\n  method: get\n  operationId: searchJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/{id}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/{id}/similar\n  method: get\n  operationId: getSimilarJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/{id}/reports\n\
  \  method: get\n  operationId: listJobReports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/{id}/reports\n  method: post\n  operationId: reportJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /search/suggest\n  method: get\n  operationId: searchSuggest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/balance\n  method: get\n  operationId: getBillingBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/bordfeed/agentic-access/bordfeed-agentic-access.yml
summary_line: 23 operations · 4 acting
tags:
- Job Data
- Recruiting
- Webhook
- MCP
---
