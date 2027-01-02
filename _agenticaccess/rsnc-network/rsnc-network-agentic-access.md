---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 2
api_specs:
- filename: rsnc-network-events-api-openapi.yml
  format: yaml
  label: Resonance Events API
  slug: rsnc-network-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rsnc-network/openapi/rsnc-network-events-api-openapi.yml
- filename: rsnc-network-gas-relayer-api-openapi.yml
  format: yaml
  label: Resonance Gas Relayer API
  slug: rsnc-network-gas-relayer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rsnc-network/openapi/rsnc-network-gas-relayer-api-openapi.yml
- filename: rsnc-network-health-api-openapi.yml
  format: yaml
  label: Resonance Health API
  slug: rsnc-network-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rsnc-network/openapi/rsnc-network-health-api-openapi.yml
consequence_counts:
  read: 2
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Resonance Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'Resonance exposes 5 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Resonance
provider_slug: rsnc-network
slug: rsnc-network-agentic-access
source_filename: rsnc-network-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/rsnc-network-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    acting: 3\n    connected: 2\n  by_consequence:\n    write: 3\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /resonance-api/manual-event\n  method: post\n  operationId: trackEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /resonance-api/bulk-events\n  method: post\n  operationId: trackBulkEvents\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /resonance-api/event-config\n  method: get\n  operationId: getEventConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /resonance-api/diagnostic\n  method: get\n  operationId: getDiagnostics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /relay\n  method: post\n  operationId: relayTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n  \
  \    - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/rsnc-network/agentic-access/rsnc-network-agentic-access.yml
summary_line: 5 operations · 3 acting
tags:
- LiveOps
- Avatars
- Blockchain
---
