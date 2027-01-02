---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 9
api_specs:
- filename: projectfactor-io-bounties-api-openapi.yml
  format: yaml
  label: FACTOR — Integer Factorization Bounties Bounties API
  slug: projectfactor-io-bounties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectfactor-io/openapi/projectfactor-io-bounties-api-openapi.yml
- filename: projectfactor-io-bounty-requests-api-openapi.yml
  format: yaml
  label: FACTOR — Integer Factorization Bounties Bounty Requests API
  slug: projectfactor-io-bounty-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectfactor-io/openapi/projectfactor-io-bounty-requests-api-openapi.yml
- filename: projectfactor-io-capabilities-api-openapi.yml
  format: yaml
  label: FACTOR — Integer Factorization Bounties Capabilities API
  slug: projectfactor-io-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectfactor-io/openapi/projectfactor-io-capabilities-api-openapi.yml
- filename: projectfactor-io-clients-api-openapi.yml
  format: yaml
  label: FACTOR — Integer Factorization Bounties Clients API
  slug: projectfactor-io-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectfactor-io/openapi/projectfactor-io-clients-api-openapi.yml
- filename: projectfactor-io-openapi-json-api-openapi.yml
  format: yaml
  label: FACTOR — Integer Factorization Bounties Openapi.json API
  slug: projectfactor-io-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/projectfactor-io/openapi/projectfactor-io-openapi-json-api-openapi.yml
consequence_counts:
  physical: 1
  read: 9
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: FACTOR — Integer Factorization Bounties Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/bounty-requests/{bounty_request_id}/payment-submissions
operation_count: 12
overview: 'FACTOR — Integer Factorization Bounties exposes 12 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read, 2 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FACTOR — Integer Factorization Bounties
provider_slug: projectfactor-io
slug: projectfactor-io-agentic-access
source_filename: projectfactor-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/projectfactor-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 9\n    acting: 3\n  by_consequence:\n    read: 9\n    write: 2\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/capabilities\n  method: get\n  operationId: get_service_capabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/openapi.json\n  method: get\n  operationId: get_openapi_spec\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v1/clients\n  method: post\n  operationId: issue_client_token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/bounties\n  method: get\n  operationId: list_bounties\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/bounties/{bounty_id}\n  method: get\n  operationId: get_bounty\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/bounties/{bounty_id}/result\n  method: get\n  operationId: get_bounty_result\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/bounty-requests\n  method: post\n  operationId: create_bounty_request\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/bounty-requests/{bounty_request_id}\n  method: get\n  operationId: get_bounty_request\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/bounty-requests/{bounty_request_id}/invoice\n  method: get\n  operationId: get_payment_invoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/bounty-requests/{bounty_request_id}/payment-submissions\n  method: post\n\
  \  operationId: submit_payment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/bounty-requests/{bounty_request_id}/payment\n  method: get\n  operationId: get_payment_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/bounty-requests/{bounty_request_id}/publication\n  method: get\n  operationId: get_bounty_publication\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/projectfactor-io/agentic-access/projectfactor-io-agentic-access.yml
summary_line: 12 operations · 3 acting
tags:
- Company
- Blockchain
- Cryptography
- Bounty
---
