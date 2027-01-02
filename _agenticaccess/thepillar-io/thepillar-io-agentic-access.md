---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 4
api_specs:
- filename: thepillar-io-leases-api-openapi.yml
  format: yaml
  label: The Pillar Leases API
  slug: thepillar-io-leases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thepillar-io/openapi/thepillar-io-leases-api-openapi.yml
- filename: thepillar-io-prices-api-openapi.yml
  format: yaml
  label: The Pillar Prices API
  slug: thepillar-io-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thepillar-io/openapi/thepillar-io-prices-api-openapi.yml
- filename: thepillar-io-windows-api-openapi.yml
  format: yaml
  label: The Pillar Windows API
  slug: thepillar-io-windows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thepillar-io/openapi/thepillar-io-windows-api-openapi.yml
consequence_counts:
  physical: 2
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: The Pillar Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /leases
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /leases/x402
operation_count: 6
overview: 'The Pillar exposes 6 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: The Pillar
provider_slug: thepillar-io
slug: thepillar-io-agentic-access
source_filename: thepillar-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/thepillar-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 4\n    acting: 2\n  by_consequence:\n    read: 4\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /windows\n  method: get\n  operationId: listWindows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /windows/{id}\n  method: get\n  operationId: getWindow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /leases\n  method: post\n  operationId: startLease\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - lease\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /leases/{leaseId}\n  method: get\n  operationId: getLease\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - lease\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /leases/x402\n  method: post\n  operationId: startX402Lease\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /prices\n  method: get\n  operationId: getPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/thepillar-io/agentic-access/thepillar-io-agentic-access.yml
summary_line: 6 operations · 2 acting
tags:
- Gaming
- Advertising
- Marketplace
- 3D
- Browser
---
