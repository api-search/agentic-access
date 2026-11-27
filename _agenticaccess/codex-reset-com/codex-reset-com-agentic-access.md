---
acting_count: 0
action_class_counts:
  connected: 16
api_specs:
- filename: codex-reset-com-data-api-openapi.yml
  format: yaml
  label: Codex Reset Data API
  slug: codex-reset-com-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codex-reset-com/openapi/codex-reset-com-data-api-openapi.yml
- filename: codex-reset-com-effort-evidence-api-openapi.yml
  format: yaml
  label: Codex Reset Effort Evidence API
  slug: codex-reset-com-effort-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codex-reset-com/openapi/codex-reset-com-effort-evidence-api-openapi.yml
- filename: codex-reset-com-feed-api-openapi.yml
  format: yaml
  label: Codex Reset Feed API
  slug: codex-reset-com-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codex-reset-com/openapi/codex-reset-com-feed-api-openapi.yml
- filename: codex-reset-com-feed-xml-api-openapi.yml
  format: yaml
  label: Codex Reset Feed.xml API
  slug: codex-reset-com-feed-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codex-reset-com/openapi/codex-reset-com-feed-xml-api-openapi.yml
- filename: codex-reset-com-forecast-api-openapi.yml
  format: yaml
  label: Codex Reset Forecast API
  slug: codex-reset-com-forecast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codex-reset-com/openapi/codex-reset-com-forecast-api-openapi.yml
- filename: codex-reset-com-health-api-openapi.yml
  format: yaml
  label: Codex Reset Health API
  slug: codex-reset-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codex-reset-com/openapi/codex-reset-com-health-api-openapi.yml
- filename: codex-reset-com-juice-api-openapi.yml
  format: yaml
  label: Codex Reset Juice API
  slug: codex-reset-com-juice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codex-reset-com/openapi/codex-reset-com-juice-api-openapi.yml
- filename: codex-reset-com-push-api-openapi.yml
  format: yaml
  label: Codex Reset Push API
  slug: codex-reset-com-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codex-reset-com/openapi/codex-reset-com-push-api-openapi.yml
- filename: codex-reset-com-reset-poll-api-openapi.yml
  format: yaml
  label: Codex Reset Reset Poll API
  slug: codex-reset-com-reset-poll-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codex-reset-com/openapi/codex-reset-com-reset-poll-api-openapi.yml
- filename: codex-reset-com-status-api-openapi.yml
  format: yaml
  label: Codex Reset Status API
  slug: codex-reset-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codex-reset-com/openapi/codex-reset-com-status-api-openapi.yml
- filename: codex-reset-com-status-history-api-openapi.yml
  format: yaml
  label: Codex Reset Status History API
  slug: codex-reset-com-status-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codex-reset-com/openapi/codex-reset-com-status-history-api-openapi.yml
- filename: codex-reset-com-timeline-api-openapi.yml
  format: yaml
  label: Codex Reset Timeline API
  slug: codex-reset-com-timeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codex-reset-com/openapi/codex-reset-com-timeline-api-openapi.yml
- filename: codex-reset-com-usage-reference-api-openapi.yml
  format: yaml
  label: Codex Reset Usage Reference API
  slug: codex-reset-com-usage-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codex-reset-com/openapi/codex-reset-com-usage-reference-api-openapi.yml
consequence_counts:
  read: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Codex Reset Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'Codex Reset exposes 16 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Codex Reset
provider_slug: codex-reset-com
slug: codex-reset-com-agentic-access
source_filename: codex-reset-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/codex-reset-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 16\n  by_consequence:\n    read: 16\n  human_in_the_loop_required: 0\noperations:\n- path: /api/forecast\n  method: get\n  operationId: getForecast\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/timeline\n  method: get\n  operationId: getTimeline\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/feed\n  method: get\n  operationId: getFeed\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/push/latest\n  method: get\n  operationId: getLatestPushAlert\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/push/key\n  method: get\n  operationId: getPushKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/status-history\n\
  \  method: get\n  operationId: getStatusHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/juice\n  method: get\n  operationId: getJuice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/usage-reference\n  method: get\n  operationId: getUsageReference\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reset-poll\n  method: get\n  operationId: getResetPoll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/effort-evidence\n  method: get\n  operationId: getEffortEvidence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feed.xml\n  method: get\n  operationId: getAtomFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/codex-resets.csv\n  method: get\n  operationId: getResetHistoryCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/codex-resets.json\n  method: get\n  operationId: getResetHistoryJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/datapackage.json\n  method: get\n  operationId: getResetHistoryDataPackage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/codex-reset-com/agentic-access/codex-reset-com-agentic-access.yml
summary_line: 16 operations
tags:
- Company
- OpenAI Codex
- usage-limits
- Forecasting
- Alerts
- MCP
- Open Data
- Developer Tools
---
