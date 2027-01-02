---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 12
api_specs:
- filename: parse-bot-dispatch-api-openapi.yml
  format: yaml
  label: Parse Dispatch API
  slug: parse-bot-dispatch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parse-bot/openapi/parse-bot-dispatch-api-openapi.yml
- filename: parse-bot-execute-api-openapi.yml
  format: yaml
  label: Parse Execute API
  slug: parse-bot-execute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parse-bot/openapi/parse-bot-execute-api-openapi.yml
- filename: parse-bot-export-api-openapi.yml
  format: yaml
  label: Parse Export API
  slug: parse-bot-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parse-bot/openapi/parse-bot-export-api-openapi.yml
- filename: parse-bot-marketplace-api-openapi.yml
  format: yaml
  label: Parse Marketplace API
  slug: parse-bot-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parse-bot/openapi/parse-bot-marketplace-api-openapi.yml
consequence_counts:
  read: 12
  safety-critical: 7
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 7
kind: agentic-access
layout: agentic-access
method: generated
name: Parse Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /dispatch
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /dispatch/tasks/{task_id}/cancel
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /dispatch/tasks/{task_id}/merge-updates
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /dispatch/tasks/{task_id}/preview-update/{endpoint_name}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /dispatch/tasks/{task_id}/revise
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /dispatch/tasks/{task_id}/rollback-merge
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /dispatch/{task_id}
operation_count: 22
overview: 'Parse exposes 22 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read, 3 write, and 7 safety-critical.


  7 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Parse
provider_slug: parse-bot
slug: parse-bot-agentic-access
source_filename: parse-bot-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/parse-bot-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    acting: 10\n    connected: 12\n  by_consequence:\n    safety-critical: 7\n    read: 12\n    write: 3\n  human_in_the_loop_required: 7\noperations:\n- path: /dispatch\n  method: post\n  operationId: create_dispatch_task\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /dispatch/tasks\n  method: get\n  operationId: list_tasks\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dispatch/tasks/{task_id}\n  method: get\n  operationId: get_task\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dispatch/{task_id}\n  method: post\n  operationId: respond_to_input\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /dispatch/tasks/{task_id}/revise\n  method: post\n  operationId: revise_task\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n\
  \      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /dispatch/tasks/{task_id}/cancel\n  method: post\n  operationId: cancel_task\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /dispatch/scrapers/{scraper_id}/active-task\n  method: get\n  operationId: get_active_task\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dispatch/tasks/{task_id}/sdk-example\n  method: get\n  operationId: get_sdk_example\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /dispatch/tasks/{task_id}/revisions\n  method: get\n  operationId: list_revisions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apis/{scraper_id}/openapi.json\n  method: get\n  operationId: get_openapi_document\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dispatch/tasks/{task_id}/export/mcp\n  method: get\n  operationId: export_mcp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dispatch/tasks/{task_id}/updates\n  method: get\n  operationId: check_updates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dispatch/tasks/{task_id}/merge-updates\n\
  \  method: post\n  operationId: merge_updates\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /dispatch/tasks/{task_id}/rollback-merge\n  method: post\n  operationId: rollback_merge\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /dispatch/tasks/{task_id}/preview-update/{endpoint_name}\n  method: post\n  operationId: preview_update\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /marketplace/apis\n  method: get\n  operationId: search_marketplace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/search-endpoints\n  method: get\n  operationId: search_marketplace_endpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/apis/{id}\n  method: get\n  operationId: get_marketplace_api\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/apis/{id}/subscribe\n  method: post\n  operationId: subscribe_to_marketplace_api\n \
  \ x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketplace/apis/{id}/fork\n  method: post\n  operationId: fork_marketplace_api\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /scraper/{scraper_id}/{endpoint_name}\n  method: get\n  operationId: run_scraper_endpoint_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /scraper/{scraper_id}/{endpoint_name}\n  method: post\n  operationId: run_scraper_endpoint\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/parse-bot/agentic-access/parse-bot-agentic-access.yml
summary_line: 22 operations · 10 acting · 7 human-in-the-loop
tags:
- Company
- Web Scraping
- Data Extraction
- API Generation
- MCP
- AI Agents
- Marketplace
---
