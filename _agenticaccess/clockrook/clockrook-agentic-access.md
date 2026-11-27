---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 6
api_specs:
- filename: clockrook-account-api-openapi.yml
  format: yaml
  label: Clockrook Account API
  slug: clockrook-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clockrook/openapi/clockrook-account-api-openapi.yml
- filename: clockrook-accounts-api-openapi.yml
  format: yaml
  label: Clockrook Accounts API
  slug: clockrook-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clockrook/openapi/clockrook-accounts-api-openapi.yml
- filename: clockrook-jobs-api-openapi.yml
  format: yaml
  label: Clockrook Jobs API
  slug: clockrook-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clockrook/openapi/clockrook-jobs-api-openapi.yml
- filename: clockrook-pricing-api-openapi.yml
  format: yaml
  label: Clockrook Pricing API
  slug: clockrook-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clockrook/openapi/clockrook-pricing-api-openapi.yml
- filename: clockrook-usage-api-openapi.yml
  format: yaml
  label: Clockrook Usage API
  slug: clockrook-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clockrook/openapi/clockrook-usage-api-openapi.yml
consequence_counts:
  read: 6
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Clockrook Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'Clockrook exposes 12 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Clockrook
provider_slug: clockrook
slug: clockrook-agentic-access
source_filename: clockrook-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/clockrook-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    acting: 6\n    connected: 6\n  by_consequence:\n    write: 6\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/jobs\n  method: post\n  operationId: create_job\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs\n  method: get\n  operationId: list_jobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{id}\n  method: get\n  operationId: get_job\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{id}\n  method: delete\n  operationId: delete_job\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{id}/run\n  method: post\n  operationId: run_job\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{id}/runs\n \
  \ method: get\n  operationId: list_runs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{id}/pause\n  method: post\n  operationId: pause_job\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{id}/resume\n  method: post\n  operationId: resume_job\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts\n  method: post\n  operationId: create_account\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account\n  method: get\n  operationId: get_account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: get_usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pricing\n  method: get\n  operationId: get_pricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/clockrook/agentic-access/clockrook-agentic-access.yml
summary_line: 12 operations · 6 acting
tags:
- Company
- Scheduling
- Cron
- Job
- AI Agents
- Webhook
- Uptime Monitoring
- MCP
---
