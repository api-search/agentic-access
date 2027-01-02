---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 1
api_specs:
- filename: free-sign-com-consent-api-openapi.yml
  format: yaml
  label: FreeSign Consent API
  slug: free-sign-com-consent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/free-sign-com/openapi/free-sign-com-consent-api-openapi.yml
- filename: free-sign-com-envelopes-api-openapi.yml
  format: yaml
  label: FreeSign Envelopes API
  slug: free-sign-com-envelopes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/free-sign-com/openapi/free-sign-com-envelopes-api-openapi.yml
consequence_counts:
  read: 1
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: FreeSign Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 2
overview: 'FreeSign exposes 2 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FreeSign
provider_slug: free-sign-com
slug: free-sign-com-agentic-access
source_filename: free-sign-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-09'\nmethod: generated\nsource: openapi/free-sign-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 2\n  by_action_class:\n    connected: 1\n    acting: 1\n  by_consequence:\n    read: 1\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/consent\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/envelopes\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n"
source_yaml_url: https://artifacts.apis.io/free-sign-com/agentic-access/free-sign-com-agentic-access.yml
summary_line: 2 operations · 1 acting
tags:
- E-Signature
- Free Software
- Browser App
- Open Source
---
