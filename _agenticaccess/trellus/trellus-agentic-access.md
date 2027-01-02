---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: trellus-bootstrap-api-openapi.yml
  format: yaml
  label: Trellus Bootstrap API
  slug: trellus-bootstrap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellus/openapi/trellus-bootstrap-api-openapi.yml
- filename: trellus-get-audio-links-api-openapi.yml
  format: yaml
  label: Trellus Get Audio Links API
  slug: trellus-get-audio-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellus/openapi/trellus-get-audio-links-api-openapi.yml
- filename: trellus-metric-details-v7-api-openapi.yml
  format: yaml
  label: Trellus Metric Details V7 API
  slug: trellus-metric-details-v7-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellus/openapi/trellus-metric-details-v7-api-openapi.yml
- filename: trellus-session-api-openapi.yml
  format: yaml
  label: Trellus Session API
  slug: trellus-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellus/openapi/trellus-session-api-openapi.yml
- filename: trellus-session-list-v6-api-openapi.yml
  format: yaml
  label: Trellus Session List V6 API
  slug: trellus-session-list-v6-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellus/openapi/trellus-session-list-v6-api-openapi.yml
- filename: trellus-visible-api-openapi.yml
  format: yaml
  label: Trellus Visible API
  slug: trellus-visible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trellus/openapi/trellus-visible-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Trellus Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Trellus exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Trellus
provider_slug: trellus
slug: trellus-agentic-access
source_filename: trellus-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/trellus-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /visible\n  method: get\n  operationId: listVisibleResources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bootstrap\n  method: get\n  operationId: getReportingOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /session-list-v6\n  method: post\n  operationId: listCalls\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metric-details-v7\n  method: post\n  operationId: getCallMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /session\n  method: get\n  operationId: getCall\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /get-audio-links\n  method: get\n  operationId: getCallAudioLinks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/trellus/agentic-access/trellus-agentic-access.yml
summary_line: 6 operations
tags:
- Company
- Sales
- Sales Dialer
- Telephony
- Call Analytics
- Conversation Intelligence
- AI Coaching
- MCP
- Webhook
- SDK
---
