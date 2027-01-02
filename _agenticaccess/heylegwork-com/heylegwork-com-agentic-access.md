---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 8
api_specs:
- filename: heylegwork-com-intents-api-openapi.yml
  format: yaml
  label: Octopus Intents API
  slug: heylegwork-com-intents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylegwork-com/openapi/heylegwork-com-intents-api-openapi.yml
- filename: heylegwork-com-marketplace-api-openapi.yml
  format: yaml
  label: Octopus Marketplace API
  slug: heylegwork-com-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylegwork-com/openapi/heylegwork-com-marketplace-api-openapi.yml
- filename: heylegwork-com-me-api-openapi.yml
  format: yaml
  label: Octopus Me API
  slug: heylegwork-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylegwork-com/openapi/heylegwork-com-me-api-openapi.yml
- filename: heylegwork-com-octopus-api-api-openapi.yml
  format: yaml
  label: Octopus Octopus API
  slug: heylegwork-com-octopus-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylegwork-com/openapi/heylegwork-com-octopus-api-api-openapi.yml
- filename: heylegwork-com-register-api-openapi.yml
  format: yaml
  label: Octopus Register API
  slug: heylegwork-com-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylegwork-com/openapi/heylegwork-com-register-api-openapi.yml
- filename: heylegwork-com-tasks-api-openapi.yml
  format: yaml
  label: Octopus Tasks API
  slug: heylegwork-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylegwork-com/openapi/heylegwork-com-tasks-api-openapi.yml
- filename: heylegwork-com-wallet-api-openapi.yml
  format: yaml
  label: Octopus Wallet API
  slug: heylegwork-com-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylegwork-com/openapi/heylegwork-com-wallet-api-openapi.yml
consequence_counts:
  physical: 3
  read: 8
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Octopus Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/tasks/{id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/tasks/{id}/request_changes
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/wallet/topup
operation_count: 16
overview: 'Octopus exposes 16 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 5 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Octopus
provider_slug: heylegwork-com
slug: heylegwork-com-agentic-access
source_filename: heylegwork-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/heylegwork-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 8\n    acting: 8\n  by_consequence:\n    read: 8\n    write: 5\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/register\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/marketplace\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/intents\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/intents\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/me\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/wallet\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/wallet/topup\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tasks\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tasks\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tasks/{id}\n  method: get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tasks/{id}/messages\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tasks/{id}/events\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tasks/{id}/cancel\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/tasks/{id}/approve\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tasks/{id}/request_changes\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/heylegwork-com/agentic-access/heylegwork-com-agentic-access.yml
summary_line: 16 operations · 8 acting
tags:
- Marketplace
- Artificial Intelligence
- Agents
- Human Work
---
