---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 12
api_specs:
- filename: steledger-com-addresses-api-openapi.yml
  format: yaml
  label: Steledger Addresses API
  slug: steledger-com-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steledger-com/openapi/steledger-com-addresses-api-openapi.yml
- filename: steledger-com-auth-api-openapi.yml
  format: yaml
  label: Steledger Auth API
  slug: steledger-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steledger-com/openapi/steledger-com-auth-api-openapi.yml
- filename: steledger-com-feedback-api-openapi.yml
  format: yaml
  label: Steledger Feedback API
  slug: steledger-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steledger-com/openapi/steledger-com-feedback-api-openapi.yml
- filename: steledger-com-healthz-api-openapi.yml
  format: yaml
  label: Steledger Healthz API
  slug: steledger-com-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steledger-com/openapi/steledger-com-healthz-api-openapi.yml
- filename: steledger-com-history-api-openapi.yml
  format: yaml
  label: Steledger History API
  slug: steledger-com-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steledger-com/openapi/steledger-com-history-api-openapi.yml
- filename: steledger-com-info-api-openapi.yml
  format: yaml
  label: Steledger Info API
  slug: steledger-com-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steledger-com/openapi/steledger-com-info-api-openapi.yml
- filename: steledger-com-me-api-openapi.yml
  format: yaml
  label: Steledger Me API
  slug: steledger-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steledger-com/openapi/steledger-com-me-api-openapi.yml
- filename: steledger-com-nvs-api-openapi.yml
  format: yaml
  label: Steledger Nvs API
  slug: steledger-com-nvs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steledger-com/openapi/steledger-com-nvs-api-openapi.yml
- filename: steledger-com-records-api-openapi.yml
  format: yaml
  label: Steledger Records API
  slug: steledger-com-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steledger-com/openapi/steledger-com-records-api-openapi.yml
- filename: steledger-com-stats-api-openapi.yml
  format: yaml
  label: Steledger Stats API
  slug: steledger-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steledger-com/openapi/steledger-com-stats-api-openapi.yml
- filename: steledger-com-status-api-openapi.yml
  format: yaml
  label: Steledger Status API
  slug: steledger-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steledger-com/openapi/steledger-com-status-api-openapi.yml
- filename: steledger-com-steledger-edge-api-openapi.yml
  format: yaml
  label: Steledger Steledger (edge) API
  slug: steledger-com-steledger-edge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steledger-com/openapi/steledger-com-steledger-edge-api-openapi.yml
consequence_counts:
  physical: 1
  read: 12
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Steledger Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /nvs/transfer
operation_count: 22
overview: 'Steledger exposes 22 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read, 9 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Steledger
provider_slug: steledger-com
slug: steledger-com-agentic-access
source_filename: steledger-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/steledger-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    connected: 12\n    acting: 10\n  by_consequence:\n    read: 12\n    write: 9\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: root__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /healthz\n  method: get\n  operationId: healthz_healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/mcp\n  method: get\n\
  \  operationId: mcp_stats_stats_mcp_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /info\n  method: get\n  operationId: info_info_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status\n  method: get\n  operationId: status_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/login\n  method: post\n  operationId: login_auth_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/github/device/start\n  method:\
  \ post\n  operationId: github_device_start_auth_github_device_start_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/github/device/poll\n  method: post\n  operationId: github_device_poll_auth_github_device_poll_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/github/start\n  method: get\n  operationId: github_web_start_auth_github_start_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/github/callback\n\
  \  method: get\n  operationId: github_web_callback_auth_github_callback_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/challenge\n  method: post\n  operationId: auth_challenge_auth_challenge_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/agent-login\n  method: post\n  operationId: agent_login_auth_agent_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me\n  method: get\n  operationId:\
  \ me_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /nvs/identity\n  method: post\n  operationId: create_identity_nvs_identity_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /nvs/mem\n  method: post\n  operationId: create_mem_nvs_mem_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /nvs/mem/batch\n  method: post\n  operationId: create_mem_batch_nvs_mem_batch_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /feedback\n  method: post\n  operationId: feedback_feedback_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /nvs/transfer\n  method: post\n  operationId: transfer_records_nvs_transfer_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /records/{github_id}\n  method: get\n  operationId: list_records_records__github_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /history/{name}\n  method: get\n  operationId: name_history_history__name__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /addresses/{address}/names\n  method: get\n  operationId: address_names_addresses__address__names_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /nvs/{name}\n  method: get\n  operationId: read_nvs_nvs__name__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/steledger-com/agentic-access/steledger-com-agentic-access.yml
summary_line: 22 operations · 10 acting
tags:
- Artificial Intelligence
- Identity
- Blockchain
- Memory
- Emercoin
---
