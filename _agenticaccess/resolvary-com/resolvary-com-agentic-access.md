---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 3
api_specs:
- filename: resolvary-com-account-api-openapi.yml
  format: yaml
  label: Resolvary Account API
  slug: resolvary-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvary-com/openapi/resolvary-com-account-api-openapi.yml
- filename: resolvary-com-find-email-api-openapi.yml
  format: yaml
  label: Resolvary Find Email API
  slug: resolvary-com-find-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvary-com/openapi/resolvary-com-find-email-api-openapi.yml
- filename: resolvary-com-verify-email-api-openapi.yml
  format: yaml
  label: Resolvary Verify Email API
  slug: resolvary-com-verify-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvary-com/openapi/resolvary-com-verify-email-api-openapi.yml
consequence_counts:
  read: 3
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Resolvary Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'Resolvary exposes 4 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Resolvary
provider_slug: resolvary-com
slug: resolvary-com-agentic-access
source_filename: resolvary-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: generated\nsource: openapi/resolvary-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 3\n    acting: 1\n  by_consequence:\n    read: 3\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/find-email\n  method: post\n  operationId: findEmail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/find-email/{id}\n  method: get\n  operationId:\
  \ getFindEmail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verify-email\n  method: post\n  operationId: verifyEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/resolvary-com/agentic-access/resolvary-com-agentic-access.yml
summary_line: 4 operations · 1 acting
tags:
- Email
- Verification
- MCP
- Chrome Extension
---
