---
acting_count: 1
action_class_counts:
  acting: 1
api_specs:
- filename: insignary-auth-api-openapi.yml
  format: yaml
  label: Insignary Auth API
  slug: insignary-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insignary/openapi/insignary-auth-api-openapi.yml
consequence_counts:
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Insignary Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 1
overview: 'Insignary exposes 1 API operation that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Insignary
provider_slug: insignary
slug: insignary-agentic-access
source_filename: insignary-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: generated\nsource: openapi/insignary-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 1\n  by_action_class:\n    acting: 1\n  by_consequence:\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/auth/login\n  method: post\n  operationId: post_user_login_/api/v1/auth/login\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/insignary/agentic-access/insignary-agentic-access.yml
summary_line: 1 operation · 1 acting
tags:
- Company
- Software Composition Analysis
- Open Source
- SBOM
- Security
- Compliance
---
