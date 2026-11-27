---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 7
api_specs:
- filename: fairvalid-com-balance-api-openapi.yml
  format: yaml
  label: FairValid Balance API
  slug: fairvalid-com-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairvalid-com/openapi/fairvalid-com-balance-api-openapi.yml
- filename: fairvalid-com-fairmatch-api-openapi.yml
  format: yaml
  label: FairValid Fair Match API
  slug: fairvalid-com-fairmatch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairvalid-com/openapi/fairvalid-com-fairmatch-api-openapi.yml
- filename: fairvalid-com-jobs-api-openapi.yml
  format: yaml
  label: FairValid Jobs API
  slug: fairvalid-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairvalid-com/openapi/fairvalid-com-jobs-api-openapi.yml
- filename: fairvalid-com-simulator-api-openapi.yml
  format: yaml
  label: FairValid Simulator API
  slug: fairvalid-com-simulator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairvalid-com/openapi/fairvalid-com-simulator-api-openapi.yml
consequence_counts:
  physical: 1
  read: 7
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: FairValid Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/fairmatch/quote
operation_count: 12
overview: 'FairValid exposes 12 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read, 4 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FairValid
provider_slug: fairvalid-com
slug: fairvalid-com-agentic-access
source_filename: fairvalid-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/fairvalid-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 7\n    acting: 5\n  by_consequence:\n    read: 7\n    physical: 1\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/fairmatch/filters\n  method: get\n  operationId: getLeadFilters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/fairmatch/search\n  method: post\n  operationId: searchLeads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v1/fairmatch/quote\n  method: post\n  operationId: quoteLeads\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/fairmatch/batches\n  method: post\n  operationId: unlockLeads\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/fairmatch/batches/{id}\n  method: get\n  operationId: getLeadBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1/fairmatch/leads\n  method: get\n  operationId: getLeads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/jobs\n  method: post\n  operationId: submitJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/verifications\n  method: post\n  operationId: submitSingle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/jobs/{id}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/jobs/{id}/results\n  method: get\n  operationId: getJobResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/jobs/{id}/cancel\n  method: post\n  operationId: cancelJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/balance\n  method: get\n  operationId: getBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/fairvalid-com/agentic-access/fairvalid-com-agentic-access.yml
summary_line: 12 operations · 5 acting
tags:
- Email Verification
- Contact Search
- Sales
- Marketing
---
