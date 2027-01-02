---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 1
api_specs:
- filename: douyu-helloworld-v1-greeterservice-api-openapi.yml
  format: yaml
  label: Douyu Helloworld.v1.Greeter Service API
  slug: douyu-helloworld-v1-greeterservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/douyu/openapi/douyu-helloworld-v1-greeterservice-api-openapi.yml
- filename: douyu-project-001-api-openapi.yml
  format: yaml
  label: Douyu Project 001 API
  slug: douyu-project-001-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/douyu/openapi/douyu-project-001-api-openapi.yml
consequence_counts:
  physical: 2
  read: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Douyu Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /helloworld.v1.GreeterService/SayHi
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/helloworld.Greeter/SayHello
operation_count: 3
overview: 'Douyu exposes 3 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Douyu
provider_slug: douyu
slug: douyu-agentic-access
source_filename: douyu-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: generated\nsource: openapi/douyu-helloworld-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    acting: 2\n    connected: 1\n  by_consequence:\n    physical: 2\n    read: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /helloworld.v1.GreeterService/SayHi\n  method: post\n  operationId: GreeterService_SayHi\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/helloworld.Greeter/SayHello\n\
  \  method: post\n  operationId: GreeterService_SayHello\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/helloworld.Greeter/SayHello/{name}\n  method: get\n  operationId: GreeterService_SayHello2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/douyu/agentic-access/douyu-agentic-access.yml
summary_line: 3 operations · 2 acting
tags:
- Company
- Live Streaming
- Gaming
- Entertainment
- Video
- Community
---
