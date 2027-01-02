---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 5
api_specs:
- filename: runcycles-io-balances-api-openapi.yml
  format: yaml
  label: Cycles — Budget Authority for AI Agents Balances API
  slug: runcycles-io-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runcycles-io/openapi/runcycles-io-balances-api-openapi.yml
- filename: runcycles-io-decisions-api-openapi.yml
  format: yaml
  label: Cycles — Budget Authority for AI Agents Decisions API
  slug: runcycles-io-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runcycles-io/openapi/runcycles-io-decisions-api-openapi.yml
- filename: runcycles-io-events-api-openapi.yml
  format: yaml
  label: Cycles — Budget Authority for AI Agents Events API
  slug: runcycles-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runcycles-io/openapi/runcycles-io-events-api-openapi.yml
- filename: runcycles-io-evidence-api-openapi.yml
  format: yaml
  label: Cycles — Budget Authority for AI Agents Evidence API
  slug: runcycles-io-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runcycles-io/openapi/runcycles-io-evidence-api-openapi.yml
- filename: runcycles-io-reservations-api-openapi.yml
  format: yaml
  label: Cycles — Budget Authority for AI Agents Reservations API
  slug: runcycles-io-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runcycles-io/openapi/runcycles-io-reservations-api-openapi.yml
consequence_counts:
  read: 5
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Cycles — Budget Authority for AI Agents Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Cycles — Budget Authority for AI Agents exposes 11 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Cycles — Budget Authority for AI Agents
provider_slug: runcycles-io
slug: runcycles-io-agentic-access
source_filename: runcycles-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: generated\nsource: openapi/runcycles-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    acting: 6\n    connected: 5\n  by_consequence:\n    write: 6\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/decide\n  method: post\n  operationId: decide\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/reservations\n  method: post\n  operationId: createReservation\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/reservations\n  method: get\n  operationId: listReservations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reservations/{reservation_id}\n  method: get\n  operationId: getReservation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reservations/{reservation_id}/commit\n  method: post\n  operationId: commitReservation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/reservations/{reservation_id}/release\n  method: post\n  operationId: releaseReservation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/reservations/{reservation_id}/extend\n  method: post\n  operationId: extendReservation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/evidence/{evidence_id}\n  method: get\n  operationId: getEvidence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/.well-known/cycles-jwks.json\n  method: get\n  operationId: getEvidenceJwks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/balances\n  method: get\n  operationId: getBalances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events\n  method: post\n  operationId: createEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/runcycles-io/agentic-access/runcycles-io-agentic-access.yml
summary_line: 11 operations · 6 acting
tags:
- AI
- Runtime
- Budgeting
- OpenSource
- AutonomousAgents
---
