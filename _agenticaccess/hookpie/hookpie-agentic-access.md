---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 7
api_specs:
- filename: hookpie-account-api-openapi.yml
  format: yaml
  label: Hookpie Account API
  slug: hookpie-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hookpie/openapi/hookpie-account-api-openapi.yml
- filename: hookpie-accounts-api-openapi.yml
  format: yaml
  label: Hookpie Accounts API
  slug: hookpie-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hookpie/openapi/hookpie-accounts-api-openapi.yml
- filename: hookpie-i-api-openapi.yml
  format: yaml
  label: Hookpie I API
  slug: hookpie-i-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hookpie/openapi/hookpie-i-api-openapi.yml
- filename: hookpie-inboxes-api-openapi.yml
  format: yaml
  label: Hookpie Inboxes API
  slug: hookpie-inboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hookpie/openapi/hookpie-inboxes-api-openapi.yml
- filename: hookpie-pricing-api-openapi.yml
  format: yaml
  label: Hookpie Pricing API
  slug: hookpie-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hookpie/openapi/hookpie-pricing-api-openapi.yml
- filename: hookpie-usage-api-openapi.yml
  format: yaml
  label: Hookpie Usage API
  slug: hookpie-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hookpie/openapi/hookpie-usage-api-openapi.yml
consequence_counts:
  read: 7
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Hookpie Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'Hookpie exposes 13 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hookpie
provider_slug: hookpie
slug: hookpie-agentic-access
source_filename: hookpie-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/hookpie-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    acting: 6\n    connected: 7\n  by_consequence:\n    write: 6\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/inboxes\n  method: post\n  operationId: create_inbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/inboxes\n  method: get\n  operationId: list_inboxes\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/inboxes/{id}/events\n  method: get\n  operationId: list_events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/inboxes/{id}/events/{event_id}\n  method: get\n  operationId: get_event\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/inboxes/{id}/ack\n  method: post\n  operationId: ack_events\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/inboxes/{id}/wait\n  method: get\n  operationId: wait_for_event\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/inboxes/{id}\n  method: patch\n  operationId: set_relay\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/inboxes/{id}\n  method: delete\n  operationId: delete_inbox\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts\n  method: post\n  operationId: create_account\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account\n  method: get\n  operationId: get_account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: get_usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pricing\n  method: get\n  operationId: get_pricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /i/{inbox_id}\n  method: post\n  operationId: receiveWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/hookpie/agentic-access/hookpie-agentic-access.yml
summary_line: 13 operations · 6 acting
tags:
- Company
- Webhook
- AI Agents
- MCP
- Event Inbox
- Developer Tools
- Pay-as-you-go
---
