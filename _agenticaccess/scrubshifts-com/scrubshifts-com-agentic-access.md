---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 5
api_specs:
- filename: scrubshifts-com-jobs-api-openapi.yml
  format: yaml
  label: ScrubShifts Jobs API
  slug: scrubshifts-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrubshifts-com/openapi/scrubshifts-com-jobs-api-openapi.yml
- filename: scrubshifts-com-pay-api-openapi.yml
  format: yaml
  label: ScrubShifts Pay API
  slug: scrubshifts-com-pay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrubshifts-com/openapi/scrubshifts-com-pay-api-openapi.yml
- filename: scrubshifts-com-subscriptions-api-openapi.yml
  format: yaml
  label: ScrubShifts Subscriptions API
  slug: scrubshifts-com-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrubshifts-com/openapi/scrubshifts-com-subscriptions-api-openapi.yml
- filename: scrubshifts-com-taxonomy-api-openapi.yml
  format: yaml
  label: ScrubShifts Taxonomy API
  slug: scrubshifts-com-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrubshifts-com/openapi/scrubshifts-com-taxonomy-api-openapi.yml
consequence_counts:
  read: 5
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ScrubShifts Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'ScrubShifts exposes 7 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ScrubShifts
provider_slug: scrubshifts-com
slug: scrubshifts-com-agentic-access
source_filename: scrubshifts-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/scrubshifts-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 5\n    acting: 2\n  by_consequence:\n    read: 5\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/jobs\n  method: get\n  operationId: searchJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/jobs/{id}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pay\n  method: get\n  operationId:\
  \ getPayBenchmarks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/taxonomy\n  method: get\n  operationId: listFilters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/subscriptions\n  method: post\n  operationId: createSavedSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/subscriptions/{id}\n  method: get\n  operationId: getSavedSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/subscriptions/{id}\n\
  \  method: delete\n  operationId: deleteSavedSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/scrubshifts-com/agentic-access/scrubshifts-com-agentic-access.yml
summary_line: 7 operations · 2 acting
tags:
- Company
- Healthcare
- Job
- Aggregator
- Nursing
---
