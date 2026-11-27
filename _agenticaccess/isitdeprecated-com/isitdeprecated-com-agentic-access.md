---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 6
api_specs:
- filename: isitdeprecated-com-calendar-api-openapi.yml
  format: yaml
  label: Is It Deprecated Calendar API
  slug: isitdeprecated-com-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isitdeprecated-com/openapi/isitdeprecated-com-calendar-api-openapi.yml
- filename: isitdeprecated-com-events-api-openapi.yml
  format: yaml
  label: Is It Deprecated Events API
  slug: isitdeprecated-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isitdeprecated-com/openapi/isitdeprecated-com-events-api-openapi.yml
- filename: isitdeprecated-com-healthz-api-openapi.yml
  format: yaml
  label: Is It Deprecated Healthz API
  slug: isitdeprecated-com-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isitdeprecated-com/openapi/isitdeprecated-com-healthz-api-openapi.yml
- filename: isitdeprecated-com-mcp-api-openapi.yml
  format: yaml
  label: Is It Deprecated MCP API
  slug: isitdeprecated-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isitdeprecated-com/openapi/isitdeprecated-com-mcp-api-openapi.yml
- filename: isitdeprecated-com-models-api-openapi.yml
  format: yaml
  label: Is It Deprecated Models API
  slug: isitdeprecated-com-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isitdeprecated-com/openapi/isitdeprecated-com-models-api-openapi.yml
- filename: isitdeprecated-com-stats-api-openapi.yml
  format: yaml
  label: Is It Deprecated Stats API
  slug: isitdeprecated-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isitdeprecated-com/openapi/isitdeprecated-com-stats-api-openapi.yml
- filename: isitdeprecated-com-webhooks-api-openapi.yml
  format: yaml
  label: Is It Deprecated Webhooks API
  slug: isitdeprecated-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isitdeprecated-com/openapi/isitdeprecated-com-webhooks-api-openapi.yml
consequence_counts:
  read: 6
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Is It Deprecated Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Is It Deprecated exposes 9 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Is It Deprecated
provider_slug: isitdeprecated-com
slug: isitdeprecated-com-agentic-access
source_filename: isitdeprecated-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/isitdeprecated-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 6\n    acting: 3\n  by_consequence:\n    read: 6\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /mcp\n  method: get\n  operationId: mcp_info_mcp_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcp_endpoint_mcp_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /healthz\n  method: get\n  operationId: healthz_healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events\n  method: get\n  operationId: events_v1_events_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/calendar\n  method: get\n  operationId: calendar_v1_calendar_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/models/{vendor}/{model}\n  method: get\n  operationId: model_v1_models__vendor___model__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/stats\n  method: get\n  operationId: stats_v1_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: post\n  operationId: create_webhook_v1_webhooks_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{webhook_id}\n  method: delete\n  operationId: delete_webhook_v1_webhooks__webhook_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/isitdeprecated-com/agentic-access/isitdeprecated-com-agentic-access.yml
summary_line: 9 operations · 3 acting
tags:
- AI Models
- Price Changes
- Capacity Limits
- Provider Changes
---
