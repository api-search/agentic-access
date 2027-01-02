---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 4
api_specs:
- filename: truelist-io-batch-email-validation-api-openapi.yml
  format: yaml
  label: Truelist Batch email validation API
  slug: truelist-io-batch-email-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truelist-io/openapi/truelist-io-batch-email-validation-api-openapi.yml
- filename: truelist-io-me-api-openapi.yml
  format: yaml
  label: Truelist Me API
  slug: truelist-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truelist-io/openapi/truelist-io-me-api-openapi.yml
- filename: truelist-io-retrieving-results-api-openapi.yml
  format: yaml
  label: Truelist Retrieving results API
  slug: truelist-io-retrieving-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truelist-io/openapi/truelist-io-retrieving-results-api-openapi.yml
- filename: truelist-io-single-email-validation-api-openapi.yml
  format: yaml
  label: Truelist Single email validation API
  slug: truelist-io-single-email-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truelist-io/openapi/truelist-io-single-email-validation-api-openapi.yml
consequence_counts:
  read: 4
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Truelist Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Truelist exposes 7 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Truelist
provider_slug: truelist-io
slug: truelist-io-agentic-access
source_filename: truelist-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/truelist-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    acting: 3\n    connected: 4\n  by_consequence:\n    write: 3\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/verify_inline\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/batches\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/batches\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/batches/{uuid}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/batches/{uuid}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/email_addresses\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/truelist-io/agentic-access/truelist-io-agentic-access.yml
summary_line: 7 operations · 3 acting
tags:
- Email Verification
- Software-as-a-Service
- Data Quality
- Marketing
---
