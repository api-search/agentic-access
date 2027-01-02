---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 20
api_specs:
- filename: bestcall-dev-account-api-openapi.yml
  format: yaml
  label: BestCall Account API
  slug: bestcall-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bestcall-dev/openapi/bestcall-dev-account-api-openapi.yml
- filename: bestcall-dev-agent-sign-up-api-openapi.yml
  format: yaml
  label: BestCall Agent sign-up API
  slug: bestcall-dev-agent-sign-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bestcall-dev/openapi/bestcall-dev-agent-sign-up-api-openapi.yml
- filename: bestcall-dev-companies-api-openapi.yml
  format: yaml
  label: BestCall Companies API
  slug: bestcall-dev-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bestcall-dev/openapi/bestcall-dev-companies-api-openapi.yml
- filename: bestcall-dev-coverage-api-openapi.yml
  format: yaml
  label: BestCall Coverage API
  slug: bestcall-dev-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bestcall-dev/openapi/bestcall-dev-coverage-api-openapi.yml
- filename: bestcall-dev-events-api-openapi.yml
  format: yaml
  label: BestCall Events API
  slug: bestcall-dev-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bestcall-dev/openapi/bestcall-dev-events-api-openapi.yml
- filename: bestcall-dev-monitors-api-openapi.yml
  format: yaml
  label: BestCall Monitors API
  slug: bestcall-dev-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bestcall-dev/openapi/bestcall-dev-monitors-api-openapi.yml
- filename: bestcall-dev-people-api-openapi.yml
  format: yaml
  label: BestCall People API
  slug: bestcall-dev-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bestcall-dev/openapi/bestcall-dev-people-api-openapi.yml
- filename: bestcall-dev-phone-api-openapi.yml
  format: yaml
  label: BestCall Phone API
  slug: bestcall-dev-phone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bestcall-dev/openapi/bestcall-dev-phone-api-openapi.yml
- filename: bestcall-dev-tasks-api-openapi.yml
  format: yaml
  label: BestCall Tasks API
  slug: bestcall-dev-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bestcall-dev/openapi/bestcall-dev-tasks-api-openapi.yml
- filename: bestcall-dev-webhooks-api-openapi.yml
  format: yaml
  label: BestCall Webhooks API
  slug: bestcall-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bestcall-dev/openapi/bestcall-dev-webhooks-api-openapi.yml
consequence_counts:
  read: 20
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: BestCall Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 37
overview: 'BestCall exposes 37 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read and 17 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: BestCall
provider_slug: bestcall-dev
slug: bestcall-dev-agentic-access
source_filename: bestcall-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/bestcall-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 37\n  by_action_class:\n    connected: 20\n    acting: 17\n  by_consequence:\n    read: 20\n    write: 17\n  human_in_the_loop_required: 0\noperations:\n- path: /phone/validate\n  method: post\n  operationId: phone_validate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /phone/lookup\n  method: post\n  operationId: phone_lookup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /phone/check\n  method: post\n  operationId: phone_check\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /phone/lookup/batch\n  method: post\n  operationId: phone_lookup_batch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /phone/history\n  method: post\n  operationId: phone_history\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /companies/find\n  method: post\n  operationId: companies_find\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /phone/find\n  method: post\n  operationId: phone_find\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /people/phone/find\n  method: post\n  operationId: people_phone_find\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /coverage\n  method: get\n  operationId: coverage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /tasks\n  method: post\n  operationId: tasks_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks\n  method: get\n  operationId: tasks_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{id}\n  method: get\n  operationId: tasks_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{id}/cancel\n  method: post\n  operationId: tasks_cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitors\n  method: post\n  operationId: monitors_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitors\n  method: get\n  operationId: monitors_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitors/{id}\n  method: get\n  operationId: monitors_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitors/{id}\n  method: patch\n  operationId: monitors_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitors/{id}\n  method: delete\n  operationId: monitors_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitors/{id}/run\n  method: post\n  operationId: monitors_run\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitors/{id}/runs\n  method: get\n  operationId: monitors_runs_list\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitors/{id}/runs/{run_id}\n  method: get\n  operationId: monitors_runs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitors/sources\n  method: get\n  operationId: monitors_sources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitors/limits\n  method: get\n  operationId: monitors_limits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitors/usage\n  method: get\n  operationId: monitors_usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /events\n  method: get\n  operationId: events_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: post\n  operationId: webhooks_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks\n  method: get\n  operationId: webhooks_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{id}/deliveries\n  method: get\n  operationId: webhooks_deliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /webhooks/{id}\n  method: delete\n  operationId: webhooks_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}\n  method: patch\n  operationId: webhooks_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}/test\n  method: post\n  operationId: webhooks_test\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}/deliveries/{delivery_id}/replay\n  method: post\n  operationId: webhooks_replay\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}/rotate-secret\n  method: post\n  operationId: webhooks_rotate-secret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account\n  method: get\n  operationId: account_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /account/charges\n  method: get\n  operationId: account_charges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/agent-sign-up\n  method: post\n  operationId: agent_sign_up_start\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/agent-sign-up/keys\n  method: post\n  operationId: agent_sign_up_keys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/bestcall-dev/agentic-access/bestcall-dev-agentic-access.yml
summary_line: 37 operations · 17 acting
tags:
- Company
- Phone Numbers
- Phone Validation
- Data Enrichment
- Business Data
- WhatsApp
- Brazil
- MCP
- AI Agents
- Reverse Phone Lookup
---
