---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 4
api_specs:
- filename: packetrove-com-certificates-api-openapi.yml
  format: yaml
  label: Packetrove Certificates API
  slug: packetrove-com-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/packetrove-com/openapi/packetrove-com-certificates-api-openapi.yml
- filename: packetrove-com-cidr-api-openapi.yml
  format: yaml
  label: Packetrove CIDR API
  slug: packetrove-com-cidr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/packetrove-com/openapi/packetrove-com-cidr-api-openapi.yml
- filename: packetrove-com-ip-api-openapi.yml
  format: yaml
  label: Packetrove IP API
  slug: packetrove-com-ip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/packetrove-com/openapi/packetrove-com-ip-api-openapi.yml
- filename: packetrove-com-platform-api-openapi.yml
  format: yaml
  label: Packetrove Platform API
  slug: packetrove-com-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/packetrove-com/openapi/packetrove-com-platform-api-openapi.yml
consequence_counts:
  read: 4
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Packetrove Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Packetrove exposes 7 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Packetrove
provider_slug: packetrove-com
slug: packetrove-com-agentic-access
source_filename: packetrove-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/packetrove-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 4\n    acting: 3\n  by_consequence:\n    read: 4\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/cidr-cover\n  method: post\n  operationId: cidr-cover\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cidr-subtract\n  method: post\n  operationId: cidr-subtract\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/range-to-cidrs\n  method: post\n  operationId: range-to-cidrs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/certificate-bundle\n  method: post\n  operationId: certificate-bundle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/public-ip\n  method: get\n  operationId: public-ip\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: getOpenApiSpecification\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/packetrove-com/agentic-access/packetrove-com-agentic-access.yml
summary_line: 7 operations · 3 acting
tags:
- Networks
- Tools
- Open Source
- Developers
---
