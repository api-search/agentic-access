---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 4
api_specs:
- filename: nextbid-us-account-api-openapi.yml
  format: yaml
  label: NextBid Account API
  slug: nextbid-us-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextbid-us/openapi/nextbid-us-account-api-openapi.yml
- filename: nextbid-us-health-api-openapi.yml
  format: yaml
  label: NextBid Health API
  slug: nextbid-us-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextbid-us/openapi/nextbid-us-health-api-openapi.yml
- filename: nextbid-us-opportunities-api-openapi.yml
  format: yaml
  label: NextBid Opportunities API
  slug: nextbid-us-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nextbid-us/openapi/nextbid-us-opportunities-api-openapi.yml
consequence_counts:
  read: 4
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: NextBid Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'NextBid exposes 5 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: NextBid
provider_slug: nextbid-us
slug: nextbid-us-agentic-access
source_filename: nextbid-us-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/nextbid-us-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 4\n    acting: 1\n  by_consequence:\n    read: 4\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/account\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/profile\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/profile\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/opportunities\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/nextbid-us/agentic-access/nextbid-us-agentic-access.yml
summary_line: 5 operations · 1 acting
tags:
- Government Bids
- Small Business
- Procurement
- Artificial Intelligence
- Set‑asides
---
