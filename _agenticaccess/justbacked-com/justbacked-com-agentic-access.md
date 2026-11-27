---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 8
api_specs:
- filename: justbacked-com-applications-api-openapi.yml
  format: yaml
  label: JustBacked Applications API
  slug: justbacked-com-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justbacked-com/openapi/justbacked-com-applications-api-openapi.yml
- filename: justbacked-com-companies-api-openapi.yml
  format: yaml
  label: JustBacked Companies API
  slug: justbacked-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justbacked-com/openapi/justbacked-com-companies-api-openapi.yml
- filename: justbacked-com-jobs-api-openapi.yml
  format: yaml
  label: JustBacked Jobs API
  slug: justbacked-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justbacked-com/openapi/justbacked-com-jobs-api-openapi.yml
- filename: justbacked-com-lists-api-openapi.yml
  format: yaml
  label: JustBacked Lists API
  slug: justbacked-com-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justbacked-com/openapi/justbacked-com-lists-api-openapi.yml
- filename: justbacked-com-me-api-openapi.yml
  format: yaml
  label: JustBacked Me API
  slug: justbacked-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justbacked-com/openapi/justbacked-com-me-api-openapi.yml
- filename: justbacked-com-saved-searches-api-openapi.yml
  format: yaml
  label: JustBacked Saved Searches API
  slug: justbacked-com-saved-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justbacked-com/openapi/justbacked-com-saved-searches-api-openapi.yml
consequence_counts:
  read: 8
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: JustBacked Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'JustBacked exposes 13 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: JustBacked
provider_slug: justbacked-com
slug: justbacked-com-agentic-access
source_filename: justbacked-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/justbacked-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 8\n    acting: 5\n  by_consequence:\n    read: 8\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /me\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs\n  method: get\n  operationId: searchJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/{slug}\n  method: get\n  operationId: getJob\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/{slug}/application-form\n  method: get\n  operationId: getApplicationForm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /companies/{slug}\n  method: get\n  operationId: getCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications\n  method: get\n  operationId: listApplications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications\n  method: post\n  operationId: trackApplication\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications\n  method: patch\n  operationId: updateApplication\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /lists\n  method: get\n  operationId: listLists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lists\n  method: post\n  operationId: addToList\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /saved-searches\n  method: get\n  operationId: listSavedSearches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /saved-searches\n  method: post\n  operationId: saveSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /saved-searches\n  method: delete\n  operationId: deleteSavedSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/justbacked-com/agentic-access/justbacked-com-agentic-access.yml
summary_line: 13 operations · 5 acting
tags:
- Company
- Job
- Startups
- Hiring
- Venture
---
