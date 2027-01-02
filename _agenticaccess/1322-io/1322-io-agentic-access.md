---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 25
api_specs:
- filename: 1322-io-accounts-api-openapi.yml
  format: yaml
  label: 1322 Monitors Accounts API
  slug: 1322-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-accounts-api-openapi.yml
- filename: 1322-io-client-api-openapi.yml
  format: yaml
  label: 1322 Monitors Client API
  slug: 1322-io-client-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-client-api-openapi.yml
- filename: 1322-io-dashboard-api-openapi.yml
  format: yaml
  label: 1322 Monitors Dashboard API
  slug: 1322-io-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-dashboard-api-openapi.yml
- filename: 1322-io-docs-api-openapi.yml
  format: yaml
  label: 1322 Monitors Docs API
  slug: 1322-io-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-docs-api-openapi.yml
- filename: 1322-io-health-api-openapi.yml
  format: yaml
  label: 1322 Monitors Health API
  slug: 1322-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-health-api-openapi.yml
- filename: 1322-io-limits-api-openapi.yml
  format: yaml
  label: 1322 Monitors Limits API
  slug: 1322-io-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-limits-api-openapi.yml
- filename: 1322-io-list-api-openapi.yml
  format: yaml
  label: 1322 Monitors List API
  slug: 1322-io-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-list-api-openapi.yml
- filename: 1322-io-media-api-openapi.yml
  format: yaml
  label: 1322 Monitors Media API
  slug: 1322-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-media-api-openapi.yml
- filename: 1322-io-monitoring-api-openapi.yml
  format: yaml
  label: 1322 Monitors Monitoring API
  slug: 1322-io-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-monitoring-api-openapi.yml
- filename: 1322-io-openapi-json-api-openapi.yml
  format: yaml
  label: 1322 Monitors Openapi.json API
  slug: 1322-io-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-openapi-json-api-openapi.yml
- filename: 1322-io-status-api-openapi.yml
  format: yaml
  label: 1322 Monitors Status API
  slug: 1322-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-status-api-openapi.yml
- filename: 1322-io-system-api-openapi.yml
  format: yaml
  label: 1322 Monitors System API
  slug: 1322-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-system-api-openapi.yml
- filename: 1322-io-track-api-openapi.yml
  format: yaml
  label: 1322 Monitors Track API
  slug: 1322-io-track-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-track-api-openapi.yml
- filename: 1322-io-untrack-api-openapi.yml
  format: yaml
  label: 1322 Monitors Untrack API
  slug: 1322-io-untrack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-untrack-api-openapi.yml
- filename: 1322-io-ws-api-openapi.yml
  format: yaml
  label: 1322 Monitors Ws API
  slug: 1322-io-ws-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1322-io/openapi/1322-io-ws-api-openapi.yml
consequence_counts:
  read: 25
  safety-critical: 2
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: 1322 Monitors Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/untrack
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/untrack
operation_count: 32
overview: '1322 Monitors exposes 32 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read, 5 write, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: 1322 Monitors
provider_slug: 1322-io
slug: 1322-io-agentic-access
source_filename: 1322-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/1322-io-tiktok-openapi.yml, openapi/1322-io-truth-openapi.yml, openapi/1322-io-youtube-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 32\n  by_action_class:\n    connected: 25\n    acting: 7\n  by_consequence:\n    read: 25\n    write: 5\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /\n  method: get\n  operationId: get_\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: get_health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /healthz\n  method: get\n  operationId: get_healthz\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: get_openapi_json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /readyz\n  method: get\n  operationId: get_readyz\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dashboard\n  method: get\n  operationId: get_v1_dashboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/docs\n  method: get\n  operationId: get_v1_docs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health\n  method: get\n  operationId: get_v1_health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/limits\n  method: get\n  operationId: get_v1_limits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/list\n  method: get\n  operationId: get_v1_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/media/{video_id}.mp4\n  method: get\n  operationId: client.media.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/status\n  method: get\n  operationId: get_v1_status\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/track\n  method: post\n  operationId: post_v1_track\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tracks/{track_id}\n  method: patch\n  operationId: patch_v1_tracks_track_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/untrack\n  method: post\n  operationId: post_v1_untrack\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/ws/status\n  method: get\n  operationId: get_v1_ws_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/status\n  method: get\n  operationId: getV1Status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/list\n  method: get\n  operationId: getV1List\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n   \
  \ token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/limits\n  method: get\n  operationId: getV1Limits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/track\n  method: post\n  operationId: postV1Track\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/untrack\n  method: post\n  operationId: postV1Untrack\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi.json\n  method: get\n  operationId: getOpenapiJson\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dashboard\n  method: get\n  operationId: getV1Dashboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/docs\n  method: get\n  operationId: getV1Docs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health\n  method: get\n  operationId: getV1Health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/limits\n  method: get\n  operationId: getV1Limits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/list\n\
  \  method: get\n  operationId: getV1List\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/status\n  method: get\n  operationId: getV1Status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/track\n  method: post\n  operationId: postV1Track\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/untrack\n  method: post\n  operationId: postV1Untrack\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required:\
  \ true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/ws/status\n  method: get\n  operationId: getV1WsStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/1322-io/agentic-access/1322-io-agentic-access.yml
summary_line: 32 operations · 7 acting · 2 human-in-the-loop
tags:
- Social Monitoring
- News Monitoring
- Real-Time API
- WebSocket
- Webhook
- Trading Bots
- Media Monitoring
- MCP
---
