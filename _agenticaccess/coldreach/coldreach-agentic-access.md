---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 9
api_specs:
- filename: coldreach-accounts-api-openapi.yml
  format: yaml
  label: Coldreach Accounts API
  slug: coldreach-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coldreach/openapi/coldreach-accounts-api-openapi.yml
- filename: coldreach-analytics-api-openapi.yml
  format: yaml
  label: Coldreach Analytics API
  slug: coldreach-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coldreach/openapi/coldreach-analytics-api-openapi.yml
- filename: coldreach-assignments-api-openapi.yml
  format: yaml
  label: Coldreach Assignments API
  slug: coldreach-assignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coldreach/openapi/coldreach-assignments-api-openapi.yml
- filename: coldreach-authentication-api-openapi.yml
  format: yaml
  label: Coldreach Authentication API
  slug: coldreach-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coldreach/openapi/coldreach-authentication-api-openapi.yml
- filename: coldreach-campaigns-api-openapi.yml
  format: yaml
  label: Coldreach Campaigns API
  slug: coldreach-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coldreach/openapi/coldreach-campaigns-api-openapi.yml
- filename: coldreach-jobs-api-openapi.yml
  format: yaml
  label: Coldreach Jobs API
  slug: coldreach-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coldreach/openapi/coldreach-jobs-api-openapi.yml
- filename: coldreach-raw-operations-api-openapi.yml
  format: yaml
  label: Coldreach Raw Operations API
  slug: coldreach-raw-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coldreach/openapi/coldreach-raw-operations-api-openapi.yml
consequence_counts:
  read: 9
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Coldreach Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'Coldreach exposes 13 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Coldreach
provider_slug: coldreach
slug: coldreach-agentic-access
source_filename: coldreach-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: generated\nsource: openapi/coldreach-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 9\n    acting: 4\n  by_consequence:\n    read: 9\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /public/v1/auth\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/v1/campaigns/{id}/accounts\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/v1/accounts\n  method: get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/v1/accounts/exclude\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/v1/jobs/{domain}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/v1/assignments/{id}/reply\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/v1/campaigns\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/v1/campaigns/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/v1/campaigns/{id}/contacts\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/v1/campaigns/{id}/messages\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/v1/campaigns/{id}/raw/contacts\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/v1/campaigns/{id}/raw/contacts/check-eligibility\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/v1/analytics/overview\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/coldreach/agentic-access/coldreach-agentic-access.yml
summary_line: 13 operations · 4 acting
tags:
- Company
- Artificial Intelligence
- Sales
- Lead Generation
- Outbound
---
