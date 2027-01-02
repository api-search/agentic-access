---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 1
api_specs:
- filename: formguard-org-check-api-openapi.yml
  format: yaml
  label: FormGuard Check API
  slug: formguard-org-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formguard-org/openapi/formguard-org-check-api-openapi.yml
- filename: formguard-org-verification-api-openapi.yml
  format: yaml
  label: FormGuard Verification API
  slug: formguard-org-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formguard-org/openapi/formguard-org-verification-api-openapi.yml
consequence_counts:
  read: 1
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: FormGuard Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 2
overview: 'FormGuard exposes 2 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FormGuard
provider_slug: formguard-org
slug: formguard-org-agentic-access
source_filename: formguard-org-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: generated\nsource: openapi/formguard-org-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 2\n  by_action_class:\n    acting: 1\n    connected: 1\n  by_consequence:\n    write: 1\n    read: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/check\n  method: post\n  operationId: check_v1_check_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys.json\n  method: get\n  operationId: keys_v1_keys_json_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/formguard-org/agentic-access/formguard-org-agentic-access.yml
summary_line: 2 operations · 1 acting
tags:
- Email Verification
- Phone Validation
- URL Validation
- Form Validation
- WordPress Plugin
- Developer Tools
- Open Source
---
