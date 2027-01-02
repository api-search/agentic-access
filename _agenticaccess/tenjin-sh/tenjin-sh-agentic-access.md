---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 2
api_specs:
- filename: tenjin-sh-docs-lookup-api-openapi.yml
  format: yaml
  label: Tenjin Docs Lookup API
  slug: tenjin-sh-docs-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenjin-sh/openapi/tenjin-sh-docs-lookup-api-openapi.yml
- filename: tenjin-sh-feedback-api-openapi.yml
  format: yaml
  label: Tenjin Feedback API
  slug: tenjin-sh-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenjin-sh/openapi/tenjin-sh-feedback-api-openapi.yml
- filename: tenjin-sh-health-api-openapi.yml
  format: yaml
  label: Tenjin Health API
  slug: tenjin-sh-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenjin-sh/openapi/tenjin-sh-health-api-openapi.yml
- filename: tenjin-sh-phone-lookup-api-openapi.yml
  format: yaml
  label: Tenjin Phone Lookup API
  slug: tenjin-sh-phone-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenjin-sh/openapi/tenjin-sh-phone-lookup-api-openapi.yml
- filename: tenjin-sh-x402-router-api-openapi.yml
  format: yaml
  label: Tenjin X402 Router API
  slug: tenjin-sh-x402-router-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenjin-sh/openapi/tenjin-sh-x402-router-api-openapi.yml
consequence_counts:
  physical: 2
  read: 2
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Tenjin Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/feedback
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/x402-router/route
operation_count: 6
overview: 'Tenjin exposes 6 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read, 2 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tenjin
provider_slug: tenjin-sh
slug: tenjin-sh-agentic-access
source_filename: tenjin-sh-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/tenjin-sh-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    acting: 4\n    connected: 2\n  by_consequence:\n    write: 2\n    physical: 2\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/x402-router\n  method: post\n  operationId: x402Router\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/x402-router/route\n  method: post\n  operationId: x402RouterPaid\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/docs-lookup\n  method: get\n  operationId: docsLookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/phone-lookup\n  method: post\n  operationId: phoneLookup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/feedback\n  method: post\n  operationId: submitFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tenjin-sh/agentic-access/tenjin-sh-agentic-access.yml
summary_line: 6 operations · 4 acting
tags:
- Artificial Intelligence
- Tool Router
- Pay-per-use
- Automation
- Coding Agents
---
