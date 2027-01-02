---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 4
api_specs:
- filename: stabledrop-me-authorization-api-openapi.yml
  format: yaml
  label: Stabledrop Authorization API
  slug: stabledrop-me-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stabledrop-me/openapi/stabledrop-me-authorization-api-openapi.yml
- filename: stabledrop-me-escrow-api-openapi.yml
  format: yaml
  label: Stabledrop Escrow API
  slug: stabledrop-me-escrow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stabledrop-me/openapi/stabledrop-me-escrow-api-openapi.yml
- filename: stabledrop-me-health-api-openapi.yml
  format: yaml
  label: Stabledrop Health API
  slug: stabledrop-me-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stabledrop-me/openapi/stabledrop-me-health-api-openapi.yml
- filename: stabledrop-me-parties-api-openapi.yml
  format: yaml
  label: Stabledrop Parties API
  slug: stabledrop-me-parties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stabledrop-me/openapi/stabledrop-me-parties-api-openapi.yml
- filename: stabledrop-me-prepare-api-openapi.yml
  format: yaml
  label: Stabledrop Prepare API
  slug: stabledrop-me-prepare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stabledrop-me/openapi/stabledrop-me-prepare-api-openapi.yml
- filename: stabledrop-me-request-api-openapi.yml
  format: yaml
  label: Stabledrop Request API
  slug: stabledrop-me-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stabledrop-me/openapi/stabledrop-me-request-api-openapi.yml
- filename: stabledrop-me-requests-api-openapi.yml
  format: yaml
  label: Stabledrop Requests API
  slug: stabledrop-me-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stabledrop-me/openapi/stabledrop-me-requests-api-openapi.yml
- filename: stabledrop-me-reserve-api-openapi.yml
  format: yaml
  label: Stabledrop Reserve API
  slug: stabledrop-me-reserve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stabledrop-me/openapi/stabledrop-me-reserve-api-openapi.yml
- filename: stabledrop-me-settle-api-openapi.yml
  format: yaml
  label: Stabledrop Settle API
  slug: stabledrop-me-settle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stabledrop-me/openapi/stabledrop-me-settle-api-openapi.yml
- filename: stabledrop-me-well-known-api-openapi.yml
  format: yaml
  label: Stabledrop .well Known API
  slug: stabledrop-me-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stabledrop-me/openapi/stabledrop-me-well-known-api-openapi.yml
consequence_counts:
  physical: 7
  read: 4
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Stabledrop Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /escrow/address
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /parties/resolve
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /parties/screen
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /prepare
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /request/{request_id}/prepare
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /reserve
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /settle
operation_count: 13
overview: 'Stabledrop exposes 13 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read, 2 write, and 7 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Stabledrop
provider_slug: stabledrop-me
slug: stabledrop-me-agentic-access
source_filename: stabledrop-me-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/stabledrop-me-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    acting: 9\n    connected: 4\n  by_consequence:\n    physical: 7\n    write: 2\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /settle\n  method: post\n  operationId: settle_settle_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reserve\n  method: post\n  operationId: reserve_reserve_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /prepare\n  method: post\n  operationId: prepare_prepare_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /request\n  method: post\n  operationId: create_request_request_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /requests\n  method: get\n  operationId: list_requests_requests_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /request/{request_id}/prepare\n  method: post\n  operationId: prepare_request_request__request_id__prepare_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /parties/resolve\n  method: post\n  operationId: resolve_parties_parties_resolve_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /escrow/address\n  method: post\n  operationId: escrow_address_escrow_address_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /parties/screen\n  method: post\n  operationId: screen_parties_parties_screen_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n  \
  \    - high-value\n    audit: required\n- path: /authorization\n  method: post\n  operationId: build_authorization_authorization_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/jwks.json\n  method: get\n  operationId: jwks__well_known_jwks_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp.json\n  method: get\n  operationId: server_card__well_known_mcp_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/stabledrop-me/agentic-access/stabledrop-me-agentic-access.yml
summary_line: 13 operations · 9 acting
tags:
- Company
- Payments
- Fintech
- Escrow
---
