---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 12
api_specs:
- filename: rabbitsync-io-appservice-api-openapi.yml
  format: yaml
  label: RabbitSync App Service API
  slug: rabbitsync-io-appservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rabbitsync-io/openapi/rabbitsync-io-appservice-api-openapi.yml
- filename: rabbitsync-io-callerservice-api-openapi.yml
  format: yaml
  label: RabbitSync Caller Service API
  slug: rabbitsync-io-callerservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rabbitsync-io/openapi/rabbitsync-io-callerservice-api-openapi.yml
- filename: rabbitsync-io-issueservice-api-openapi.yml
  format: yaml
  label: RabbitSync Issue Service API
  slug: rabbitsync-io-issueservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rabbitsync-io/openapi/rabbitsync-io-issueservice-api-openapi.yml
- filename: rabbitsync-io-runservice-api-openapi.yml
  format: yaml
  label: RabbitSync Run Service API
  slug: rabbitsync-io-runservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rabbitsync-io/openapi/rabbitsync-io-runservice-api-openapi.yml
- filename: rabbitsync-io-syncservice-api-openapi.yml
  format: yaml
  label: RabbitSync Sync Service API
  slug: rabbitsync-io-syncservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rabbitsync-io/openapi/rabbitsync-io-syncservice-api-openapi.yml
consequence_counts:
  physical: 1
  read: 12
  safety-critical: 2
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: RabbitSync Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/syncs/{sync_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/syncs/{sync_id}:pause
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/syncs:suggest_field_mappings
operation_count: 22
overview: 'RabbitSync exposes 22 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read, 7 write, 1 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: RabbitSync
provider_slug: rabbitsync-io
slug: rabbitsync-io-agentic-access
source_filename: rabbitsync-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: generated\nsource: openapi/rabbitsync-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    connected: 12\n    acting: 10\n  by_consequence:\n    read: 12\n    write: 7\n    safety-critical: 2\n    physical: 1\n  human_in_the_loop_required: 2\noperations:\n- path: /v1/apps\n  method: get\n  operationId: list_apps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connected_accounts\n  method: get\n  operationId: list_connected_accounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n- path: /v1/connected_accounts/{connected_account_id}/resources\n  method: get\n  operationId: list_resources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connected_accounts/{connected_account_id}/resources:describe\n  method: get\n  operationId: describe_resource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/issues\n  method: get\n  operationId: list_issues\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/issues/{issue_id}/conflict_values\n  method: get\n  operationId: read_conflict_values\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/issues/{issue_id}:dismiss\n  method: post\n  operationId: dismiss_issue\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/issues:decide_conflicts\n  method: post\n  operationId: decide_conflicts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/issues:describe_records\n  method: get\n  operationId: describe_issue_records\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me\n  method: get\n  operationId:\
  \ get_me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/syncs\n  method: get\n  operationId: list_syncs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/syncs\n  method: post\n  operationId: create_sync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/syncs/{sync_id}\n  method: get\n  operationId: get_sync\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/syncs/{sync_id}\n  method: delete\n  operationId: delete_sync\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/syncs/{sync_id}\n  method: patch\n  operationId: update_sync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/syncs/{sync_id}/runs\n  method: get\n  operationId: list_runs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/syncs/{sync_id}/runs/{run_id}\n  method: get\n  operationId: get_run\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/syncs/{sync_id}/runs/{run_id}:cancel\n  method: post\n  operationId: cancel_run\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/syncs/{sync_id}:pause\n  method: post\n  operationId: pause_sync\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/syncs/{sync_id}:resume\n  method: post\n  operationId: resume_sync\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/syncs/{sync_id}:run\n  method: post\n  operationId: run_sync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/syncs:suggest_field_mappings\n  method: post\n  operationId: suggest_field_mappings\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/rabbitsync-io/agentic-access/rabbitsync-io-agentic-access.yml
summary_line: 22 operations · 10 acting · 2 human-in-the-loop
tags:
- Data Sync
- AI Mapping
- Two‑Way Sync
---
