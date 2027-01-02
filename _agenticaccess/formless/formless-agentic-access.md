---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 2
api_specs:
- filename: formless-account-management-api-openapi.yml
  format: yaml
  label: Formless Account Management API
  slug: formless-account-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formless/openapi/formless-account-management-api-openapi.yml
- filename: formless-payouts-api-openapi.yml
  format: yaml
  label: Formless Payouts API
  slug: formless-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formless/openapi/formless-payouts-api-openapi.yml
- filename: formless-revenue-sharing-api-openapi.yml
  format: yaml
  label: Formless Revenue Sharing API
  slug: formless-revenue-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formless/openapi/formless-revenue-sharing-api-openapi.yml
consequence_counts:
  physical: 1
  read: 2
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Formless Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1#payouts
operation_count: 5
overview: 'Formless exposes 5 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read, 2 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Formless
provider_slug: formless
slug: formless-agentic-access
source_filename: formless-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: generated\nsource: openapi/formless-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    acting: 3\n    connected: 2\n  by_consequence:\n    write: 2\n    physical: 1\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1#identity_get_by_email_address\n  method: post\n  operationId: identity_get_by_email_address\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1#payouts\n  method: post\n  operationId: payouts\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1#payouts_query_batch\n  method: post\n  operationId: payouts_query_batch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1#contracts_get_splits_data\n  method: post\n  operationId: contracts_get_splits_data\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1#contracts_create\n  method: post\n  operationId: contracts_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/formless/agentic-access/formless-agentic-access.yml
summary_line: 5 operations · 3 acting
tags:
- Smart Contracts
- Payments
- Revenue Sharing
- Blockchain
---
