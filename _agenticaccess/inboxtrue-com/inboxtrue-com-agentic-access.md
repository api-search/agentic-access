---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 1
api_specs:
- filename: inboxtrue-com-email-api-openapi.yml
  format: yaml
  label: InboxTrue Email API
  slug: inboxtrue-com-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxtrue-com/openapi/inboxtrue-com-email-api-openapi.yml
- filename: inboxtrue-com-zeroclick-api-openapi.yml
  format: yaml
  label: InboxTrue Zeroclick API
  slug: inboxtrue-com-zeroclick-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inboxtrue-com/openapi/inboxtrue-com-zeroclick-api-openapi.yml
consequence_counts:
  physical: 1
  read: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: InboxTrue Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /zeroclick/agent/quote
operation_count: 2
overview: 'InboxTrue exposes 2 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: InboxTrue
provider_slug: inboxtrue-com
slug: inboxtrue-com-agentic-access
source_filename: inboxtrue-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/inboxtrue-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 2\n  by_action_class:\n    connected: 1\n    acting: 1\n  by_consequence:\n    read: 1\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/email/validate\n  method: get\n  operationId: validateEmail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /zeroclick/agent/quote\n  method: post\n  operationId: sellerAgentQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange:\
  \ true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/inboxtrue-com/agentic-access/inboxtrue-com-agentic-access.yml
summary_line: 2 operations · 1 acting
tags:
- Company
- Email Verification
- Software-as-a-Service
- Developer Tools
---
