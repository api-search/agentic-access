---
acting_count: 0
action_class_counts:
  connected: 10
api_specs:
- filename: rtkmotion-io-catalog-api-openapi.yml
  format: yaml
  label: RTK Motion Catalog API
  slug: rtkmotion-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rtkmotion-io/openapi/rtkmotion-io-catalog-api-openapi.yml
- filename: rtkmotion-io-paid-api-openapi.yml
  format: yaml
  label: RTK Motion Paid API
  slug: rtkmotion-io-paid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rtkmotion-io/openapi/rtkmotion-io-paid-api-openapi.yml
- filename: rtkmotion-io-well-known-api-openapi.yml
  format: yaml
  label: RTK Motion .well Known API
  slug: rtkmotion-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rtkmotion-io/openapi/rtkmotion-io-well-known-api-openapi.yml
consequence_counts:
  read: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: RTK Motion Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'RTK Motion exposes 10 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: RTK Motion
provider_slug: rtkmotion-io
slug: rtkmotion-io-agentic-access
source_filename: rtkmotion-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/rtkmotion-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 10\n  by_consequence:\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /paid/mocap\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /paid/rehab\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /paid/threat\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /paid/bvh\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /paid/robotarget\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /paid/rehab-report\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /paid/threat-full\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /paid/spotter-sample\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/x402\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/rtkmotion-io/agentic-access/rtkmotion-io-agentic-access.yml
summary_line: 10 operations
tags:
- Company
- Artificial Intelligence
- Motion Capture
- Health
- Robotics
---
