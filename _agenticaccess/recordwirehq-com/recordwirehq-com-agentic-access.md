---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 7
api_specs:
- filename: recordwirehq-com-businesses-api-openapi.yml
  format: yaml
  label: Recordwire Businesses API
  slug: recordwirehq-com-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recordwirehq-com/openapi/recordwirehq-com-businesses-api-openapi.yml
- filename: recordwirehq-com-events-api-openapi.yml
  format: yaml
  label: Recordwire Events API
  slug: recordwirehq-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recordwirehq-com/openapi/recordwirehq-com-events-api-openapi.yml
- filename: recordwirehq-com-sources-api-openapi.yml
  format: yaml
  label: Recordwire Sources API
  slug: recordwirehq-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recordwirehq-com/openapi/recordwirehq-com-sources-api-openapi.yml
- filename: recordwirehq-com-subscriptions-api-openapi.yml
  format: yaml
  label: Recordwire Subscriptions API
  slug: recordwirehq-com-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recordwirehq-com/openapi/recordwirehq-com-subscriptions-api-openapi.yml
consequence_counts:
  read: 7
  safety-critical: 1
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Recordwire Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/subscriptions/{id}/enable
operation_count: 10
overview: 'Recordwire exposes 10 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read, 2 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Recordwire
provider_slug: recordwirehq-com
slug: recordwirehq-com-agentic-access
source_filename: recordwirehq-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/recordwirehq-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 7\n    acting: 3\n  by_consequence:\n    read: 7\n    write: 2\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/businesses\n  method: get\n  operationId: listBusinesses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/businesses/{id}\n  method: get\n  operationId: getBusiness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/businesses/{id}/events\n  method: get\n  operationId: listBusinessEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events\n  method: get\n  operationId: listEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources\n  method: get\n  operationId: listSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/subscriptions\n  method: get\n  operationId: listSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/subscriptions\n  method: post\n  operationId: createSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/subscriptions/{id}\n  method: get\n  operationId: getSubscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/subscriptions/{id}\n  method: delete\n  operationId: deleteSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/subscriptions/{id}/enable\n  method: post\n  operationId: enableSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n   \
  \ audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/recordwirehq-com/agentic-access/recordwirehq-com-agentic-access.yml
summary_line: 10 operations · 3 acting · 1 human-in-the-loop
tags:
- Business Data
- Company Formation
- Webhook
- Market Intelligence
- KYB
- State Records
---
