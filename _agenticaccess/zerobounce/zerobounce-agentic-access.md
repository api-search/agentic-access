---
acting_count: 0
action_class_counts:
  connected: 2
api_specs:
- filename: zerobounce-openapi.yml
  format: yaml
  label: ZeroBounce Email Validation API
  slug: email-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerobounce/openapi/zerobounce-openapi.yml
- filename: zerobounce-validation-api-openapi.yml
  format: yaml
  label: ZeroBounce Validate Email Plugin API (legacy)
  slug: zerobounce-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerobounce/openapi/zerobounce-validation-api-openapi.yml
consequence_counts:
  read: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ZeroBounce Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 2
overview: 'ZeroBounce exposes 2 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ZeroBounce
provider_slug: zerobounce
slug: zerobounce-agentic-access
source_filename: zerobounce-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/zerobounce-validation-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 2\n  by_action_class:\n    connected: 2\n  by_consequence:\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/validation/chatgpt-single-email-validation/\n  method: post\n  operationId: validate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/validation/chatgpt-batch-validation/\n  method: post\n  operationId: validateBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/zerobounce/agentic-access/zerobounce-agentic-access.yml
summary_line: 2 operations
tags:
- Email Verification
- Email Deliverability
- Marketing
- Lead Scoring
- Anti-Spam
- Data Quality
- Email Finder
- Deliverability Monitoring
- DMARC
- Email
---
