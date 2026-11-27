---
acting_count: 1
action_class_counts:
  acting: 1
api_specs:
- filename: hemmabo-com-federation-api-openapi.yml
  format: yaml
  label: Hemmabo Federation API
  slug: hemmabo-com-federation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hemmabo-com/openapi/hemmabo-com-federation-api-openapi.yml
consequence_counts:
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Hemmabo Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 1
overview: 'Hemmabo exposes 1 API operation that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hemmabo
provider_slug: hemmabo-com
slug: hemmabo-com-agentic-access
source_filename: hemmabo-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/hemmabo-com-federation-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 1\n  by_action_class:\n    acting: 1\n  by_consequence:\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/federation/search\n  method: post\n  operationId: post_api_federation_search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/hemmabo-com/agentic-access/hemmabo-com-agentic-access.yml
summary_line: 1 operation · 1 acting
tags:
- Vacation Rentals
- Software
- Booking
- Software-as-a-Service
- Property Management
---
