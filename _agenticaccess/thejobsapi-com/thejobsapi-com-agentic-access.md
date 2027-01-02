---
acting_count: 0
action_class_counts:
  connected: 13
api_specs:
- filename: thejobsapi-com-feeds-api-openapi.yml
  format: yaml
  label: The Jobs API Feeds API
  slug: thejobsapi-com-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thejobsapi-com/openapi/thejobsapi-com-feeds-api-openapi.yml
- filename: thejobsapi-com-organizations-api-openapi.yml
  format: yaml
  label: The Jobs API Organizations API
  slug: thejobsapi-com-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thejobsapi-com/openapi/thejobsapi-com-organizations-api-openapi.yml
- filename: thejobsapi-com-search-api-openapi.yml
  format: yaml
  label: The Jobs API Search API
  slug: thejobsapi-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thejobsapi-com/openapi/thejobsapi-com-search-api-openapi.yml
consequence_counts:
  read: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: The Jobs API Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'The Jobs API exposes 13 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: The Jobs API
provider_slug: thejobsapi-com
slug: thejobsapi-com-agentic-access
source_filename: thejobsapi-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/thejobsapi-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 13\n  by_consequence:\n    read: 13\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/active-ats\n  method: get\n  operationId: activeAts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/active-ats-count\n  method: get\n  operationId: activeAtsCount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/modified-ats\n  method: get\n  operationId: modifiedAts\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/expired-ats\n  method: get\n  operationId: expiredAts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ats-organizations\n  method: get\n  operationId: organizations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs\n  method: get\n  operationId: searchJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{id}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/changes\n  method: get\n  operationId: changes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ai-changes\n  method: get\n  operationId: aiChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations\n  method: get\n  operationId: listOrganizations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/by-linkedin/{company_id}\n  method: get\n  operationId: getOrganizationByLinkedInId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations/{id}\n  method: get\n  operationId: getOrganization\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stats\n  method: get\n  operationId: stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/thejobsapi-com/agentic-access/thejobsapi-com-agentic-access.yml
summary_line: 13 operations
tags:
- Company
- Job
- Employment
- Data
---
