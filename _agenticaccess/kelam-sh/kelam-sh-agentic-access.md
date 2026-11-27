---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 5
api_specs:
- filename: kelam-sh-allowlist-number-api-openapi.yml
  format: yaml
  label: Nousdata Inc. Allowlist Number API
  slug: kelam-sh-allowlist-number-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelam-sh/openapi/kelam-sh-allowlist-number-api-openapi.yml
- filename: kelam-sh-balance-api-openapi.yml
  format: yaml
  label: Nousdata Inc. Balance API
  slug: kelam-sh-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelam-sh/openapi/kelam-sh-balance-api-openapi.yml
- filename: kelam-sh-build-api-openapi.yml
  format: yaml
  label: Nousdata Inc. Build API
  slug: kelam-sh-build-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelam-sh/openapi/kelam-sh-build-api-openapi.yml
- filename: kelam-sh-build-view-api-openapi.yml
  format: yaml
  label: Nousdata Inc. Build View API
  slug: kelam-sh-build-view-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelam-sh/openapi/kelam-sh-build-view-api-openapi.yml
- filename: kelam-sh-call-status-api-openapi.yml
  format: yaml
  label: Nousdata Inc. Call Status API
  slug: kelam-sh-call-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelam-sh/openapi/kelam-sh-call-status-api-openapi.yml
- filename: kelam-sh-create-agent-api-openapi.yml
  format: yaml
  label: Nousdata Inc. Create Agent API
  slug: kelam-sh-create-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelam-sh/openapi/kelam-sh-create-agent-api-openapi.yml
- filename: kelam-sh-health-api-openapi.yml
  format: yaml
  label: Nousdata Inc. Health API
  slug: kelam-sh-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelam-sh/openapi/kelam-sh-health-api-openapi.yml
- filename: kelam-sh-list-agents-api-openapi.yml
  format: yaml
  label: Nousdata Inc. List Agents API
  slug: kelam-sh-list-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelam-sh/openapi/kelam-sh-list-agents-api-openapi.yml
- filename: kelam-sh-place-call-api-openapi.yml
  format: yaml
  label: Nousdata Inc. Place Call API
  slug: kelam-sh-place-call-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelam-sh/openapi/kelam-sh-place-call-api-openapi.yml
- filename: kelam-sh-top-up-api-openapi.yml
  format: yaml
  label: Nousdata Inc. Top Up API
  slug: kelam-sh-top-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelam-sh/openapi/kelam-sh-top-up-api-openapi.yml
consequence_counts:
  physical: 1
  read: 5
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Nousdata Inc. Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/create_agent
operation_count: 10
overview: 'Nousdata Inc. exposes 10 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 4 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Nousdata Inc.
provider_slug: kelam-sh
slug: kelam-sh-agentic-access
source_filename: kelam-sh-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/kelam-sh-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    acting: 5\n    connected: 5\n  by_consequence:\n    write: 4\n    physical: 1\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/place_call\n  method: post\n  operationId: place_call\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/create_agent\n  method: post\n  operationId: create_agent\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/allowlist_number\n  method: post\n  operationId: allowlist_number\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/list_agents\n  method: get\n  operationId: list_agents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/call_status\n  method: get\n  operationId: call_status\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/top_up\n  method: post\n  operationId: top_up\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/balance\n  method: get\n  operationId: balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/build\n  method: post\n  operationId: build\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/build_view\n  method: get\n\
  \  operationId: build_view\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/kelam-sh/agentic-access/kelam-sh-agentic-access.yml
summary_line: 10 operations · 5 acting
tags:
- CLI
- Voice Agents
- Installer
- Homebrew
- Python
---
