---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 12
api_specs:
- filename: toolpin-dev-healthz-api-openapi.yml
  format: yaml
  label: Toolpin Healthz API
  slug: toolpin-dev-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolpin-dev/openapi/toolpin-dev-healthz-api-openapi.yml
- filename: toolpin-dev-public-api-openapi.yml
  format: yaml
  label: Toolpin Public API
  slug: toolpin-dev-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolpin-dev/openapi/toolpin-dev-public-api-openapi.yml
- filename: toolpin-dev-stats-api-openapi.yml
  format: yaml
  label: Toolpin Stats API
  slug: toolpin-dev-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolpin-dev/openapi/toolpin-dev-stats-api-openapi.yml
- filename: toolpin-dev-status-api-openapi.yml
  format: yaml
  label: Toolpin Status API
  slug: toolpin-dev-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolpin-dev/openapi/toolpin-dev-status-api-openapi.yml
consequence_counts:
  read: 12
  safety-critical: 1
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Toolpin Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/watches/{watch_id}
operation_count: 14
overview: 'Toolpin exposes 14 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read, 1 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Toolpin
provider_slug: toolpin-dev
slug: toolpin-dev-agentic-access
source_filename: toolpin-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/toolpin-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 12\n    acting: 2\n  by_consequence:\n    read: 12\n    write: 1\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /healthz\n  method: get\n  operationId: healthz_healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status\n  method: get\n  operationId: status_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats\n\
  \  method: get\n  operationId: stats_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search\n  method: get\n  operationId: search_v1_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/spec\n  method: get\n  operationId: spec_v1_spec_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog/stats\n  method: get\n  operationId: catalog_stats_v1_catalog_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools\n  method: get\n  operationId: tools_v1_tools_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/changes\n  method: get\n  operationId: changes_v1_changes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/feed/events\n  method: get\n  operationId: feed_events_v1_feed_events_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/snapshots\n  method: get\n  operationId: snapshots_v1_snapshots_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/watches\n  method: get\n  operationId: get_watches_v1_watches_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/watches\n\
  \  method: post\n  operationId: post_watch_v1_watches_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/watches/{watch_id}\n  method: delete\n  operationId: delete_watch_v1_watches__watch_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/servers/{name}\n  method: get\n  operationId: get_server_v1_servers__name__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/toolpin-dev/agentic-access/toolpin-dev-agentic-access.yml
summary_line: 14 operations · 2 acting · 1 human-in-the-loop
tags:
- Monitoring
- MCP
- Uptime
- Integrity
- Open Source
---
