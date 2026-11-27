---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 5
api_specs:
- filename: genuinegood-online-api-pass-api-openapi.yml
  format: yaml
  label: Genuine Good News API pass API
  slug: genuinegood-online-api-pass-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genuinegood-online/openapi/genuinegood-online-api-pass-api-openapi.yml
- filename: genuinegood-online-grant-brief-api-openapi.yml
  format: yaml
  label: Genuine Good News grant brief API
  slug: genuinegood-online-grant-brief-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genuinegood-online/openapi/genuinegood-online-grant-brief-api-openapi.yml
- filename: genuinegood-online-grant-detail-api-openapi.yml
  format: yaml
  label: Genuine Good News grant detail API
  slug: genuinegood-online-grant-detail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genuinegood-online/openapi/genuinegood-online-grant-detail-api-openapi.yml
- filename: genuinegood-online-grant-matching-api-openapi.yml
  format: yaml
  label: Genuine Good News grant matching API
  slug: genuinegood-online-grant-matching-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genuinegood-online/openapi/genuinegood-online-grant-matching-api-openapi.yml
- filename: genuinegood-online-grant-preflight-api-openapi.yml
  format: yaml
  label: Genuine Good News grant preflight API
  slug: genuinegood-online-grant-preflight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genuinegood-online/openapi/genuinegood-online-grant-preflight-api-openapi.yml
- filename: genuinegood-online-grants-api-openapi.yml
  format: yaml
  label: Genuine Good News Grants API
  slug: genuinegood-online-grants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genuinegood-online/openapi/genuinegood-online-grants-api-openapi.yml
consequence_counts:
  read: 5
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Genuine Good News Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Genuine Good News exposes 11 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Genuine Good News
provider_slug: genuinegood-online
slug: genuinegood-online-agentic-access
source_filename: genuinegood-online-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-09'\nmethod: generated\nsource: openapi/genuinegood-online-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    acting: 6\n    connected: 5\n  by_consequence:\n    write: 6\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/grants/search\n  method: post\n  operationId: federal-grant-search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/grants/search\n  method: get\n  operationId: federal-grant-search-get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/grants/detail\n  method: post\n  operationId: federal-grant-detail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/grants/detail\n  method: get\n  operationId: federal-grant-detail-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/grants/fit\n  method: post\n  operationId: grant-eligibility-fit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/grants/fit\n  method: get\n  operationId: grant-eligibility-fit-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/grants/brief\n  method: post\n  operationId: grant-opportunity-brief\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/grants/brief\n  method: get\n  operationId: grant-opportunity-brief-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/grants/preflight\n  method: post\n  operationId: federal-grant-shortlist-preflight\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/grants/preflight\n  method: get\n  operationId: federal-grant-shortlist-preflight-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/grants/pass\n  method: post\n  operationId: grant-api-30-day-pass\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/genuinegood-online/agentic-access/genuinegood-online-agentic-access.yml
summary_line: 11 operations · 6 acting
tags:
- Newsletters
- Grants API
- News
- Community
- Non-Profit
---
