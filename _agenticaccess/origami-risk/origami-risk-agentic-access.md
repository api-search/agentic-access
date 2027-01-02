---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 6
api_specs:
- filename: origami-risk-authentication-api-openapi.yml
  format: yaml
  label: Origami Risk Authentication API
  slug: origami-risk-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami-risk/openapi/origami-risk-authentication-api-openapi.yml
- filename: origami-risk-hastokenexpired-api-openapi.yml
  format: yaml
  label: Origami Risk Has Token Expired API
  slug: origami-risk-hastokenexpired-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami-risk/openapi/origami-risk-hastokenexpired-api-openapi.yml
- filename: origami-risk-new-endpoint-1-api-openapi.yml
  format: yaml
  label: Origami Risk New Endpoint 1 API
  slug: origami-risk-new-endpoint-1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami-risk/openapi/origami-risk-new-endpoint-1-api-openapi.yml
- filename: origami-risk-new-endpoint-api-openapi.yml
  format: yaml
  label: Origami Risk New Endpoint API
  slug: origami-risk-new-endpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami-risk/openapi/origami-risk-new-endpoint-api-openapi.yml
- filename: origami-risk-requests-api-openapi.yml
  format: yaml
  label: Origami Risk Requests API
  slug: origami-risk-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami-risk/openapi/origami-risk-requests-api-openapi.yml
consequence_counts:
  read: 6
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Origami Risk Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Origami Risk exposes 11 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Origami Risk
provider_slug: origami-risk
slug: origami-risk-agentic-access
source_filename: origami-risk-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: generated\nsource: openapi/origami-risk-authentication-api-openapi.yml, openapi/origami-risk-hastokenexpired-api-openapi.yml,\n  openapi/origami-risk-new-endpoint-1-api-openapi.yml, openapi/origami-risk-new-endpoint-api-openapi.yml,\n  openapi/origami-risk-requests-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 6\n    acting: 5\n  by_consequence:\n    read: 6\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /Authentication/HasTokenExpired\n  method: get\n  operationId: get_new-endpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /Authentication/Ping\n  method: get\n  operationId: get_AuthenticationPing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Authentication/Authenticate-DELETEME\n  method: post\n  operationId: post_new-endpoint-1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Authentication/Authenticate\n  method: post\n  operationId: post_new-endpoint-2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /HasTokenExpired\n  method:\
  \ get\n  operationId: get_HasToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /new-endpoint-1\n  method: get\n  operationId: get_new-endpoint-1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /new-endpoint\n  method: get\n  operationId: get_new-endpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Requests/sync\n  method: post\n  operationId: postRequestsSync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Requests/async\n  method:\
  \ post\n  operationId: postRequestsAsync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /Requests/{requestId}\n  method: get\n  operationId: getRequestsByRequestId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /Requests/{requestId}\n  method: delete\n  operationId: deleteRequestsByRequestId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/origami-risk/agentic-access/origami-risk-agentic-access.yml
summary_line: 11 operations · 5 acting
tags:
- Insurance
- United States
- Property and Casualty
- Policy Administration
- Claims
- Underwriting
- Core Systems
- Risk Management
- Workers Compensation
- Insurtech
- Billing
---
