---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 8
api_specs:
- filename: mercantry-org-bookings-api-openapi.yml
  format: yaml
  label: Mercantry Bookings API
  slug: mercantry-org-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercantry-org/openapi/mercantry-org-bookings-api-openapi.yml
- filename: mercantry-org-export-api-openapi.yml
  format: yaml
  label: Mercantry Export API
  slug: mercantry-org-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercantry-org/openapi/mercantry-org-export-api-openapi.yml
- filename: mercantry-org-healthz-api-openapi.yml
  format: yaml
  label: Mercantry Healthz API
  slug: mercantry-org-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercantry-org/openapi/mercantry-org-healthz-api-openapi.yml
- filename: mercantry-org-keys-api-openapi.yml
  format: yaml
  label: Mercantry Keys API
  slug: mercantry-org-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercantry-org/openapi/mercantry-org-keys-api-openapi.yml
- filename: mercantry-org-merchants-api-openapi.yml
  format: yaml
  label: Mercantry Merchants API
  slug: mercantry-org-merchants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercantry-org/openapi/mercantry-org-merchants-api-openapi.yml
- filename: mercantry-org-meta-api-openapi.yml
  format: yaml
  label: Mercantry Meta API
  slug: mercantry-org-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercantry-org/openapi/mercantry-org-meta-api-openapi.yml
- filename: mercantry-org-stats-api-openapi.yml
  format: yaml
  label: Mercantry Stats API
  slug: mercantry-org-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercantry-org/openapi/mercantry-org-stats-api-openapi.yml
- filename: mercantry-org-well-known-api-openapi.yml
  format: yaml
  label: Mercantry .well Known API
  slug: mercantry-org-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercantry-org/openapi/mercantry-org-well-known-api-openapi.yml
consequence_counts:
  read: 8
  safety-critical: 1
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Mercantry Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/keys
operation_count: 13
overview: 'Mercantry exposes 13 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 4 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Mercantry
provider_slug: mercantry-org
slug: mercantry-org-agentic-access
source_filename: mercantry-org-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/mercantry-org-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 8\n    acting: 5\n  by_consequence:\n    read: 8\n    safety-critical: 1\n    write: 4\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/meta\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stats\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /healthz\n  method: get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/merchants\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/merchants/{merchant_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/export/merchants.ndjson\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/bookings\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookings/{booking_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bookings/{booking_id}/modify\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n \
  \     - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookings/{booking_id}/cancel\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bookings/{booking_id}/feedback\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/mercantry-org/agentic-access/mercantry-org-agentic-access.yml
summary_line: 13 operations · 5 acting · 1 human-in-the-loop
tags:
- Commerce Registry
- AI Agents
- Merchant Data
- Booking Fulfillment
- Open Data
---
