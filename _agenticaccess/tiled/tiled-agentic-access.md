---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 16
api_specs:
- filename: tiled-analytics-api-openapi.yml
  format: yaml
  label: Tiled Analytics API
  slug: tiled-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiled/openapi/tiled-analytics-api-openapi.yml
- filename: tiled-embed-api-openapi.yml
  format: yaml
  label: Tiled Embed API
  slug: tiled-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiled/openapi/tiled-embed-api-openapi.yml
- filename: tiled-microapps-api-openapi.yml
  format: yaml
  label: Tiled Microapps API
  slug: tiled-microapps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiled/openapi/tiled-microapps-api-openapi.yml
- filename: tiled-personalization-api-openapi.yml
  format: yaml
  label: Tiled Personalization API
  slug: tiled-personalization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiled/openapi/tiled-personalization-api-openapi.yml
- filename: tiled-sharedmicroapps-api-openapi.yml
  format: yaml
  label: Tiled Sharedmicroapps API
  slug: tiled-sharedmicroapps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiled/openapi/tiled-sharedmicroapps-api-openapi.yml
- filename: tiled-universal-link-api-openapi.yml
  format: yaml
  label: Tiled universal link API
  slug: tiled-universal-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiled/openapi/tiled-universal-link-api-openapi.yml
- filename: tiled-users-api-openapi.yml
  format: yaml
  label: Tiled Users API
  slug: tiled-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiled/openapi/tiled-users-api-openapi.yml
consequence_counts:
  read: 16
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Tiled Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 22
overview: 'Tiled exposes 22 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tiled
provider_slug: tiled
slug: tiled-agentic-access
source_filename: tiled-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/tiled-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    connected: 16\n    acting: 6\n  by_consequence:\n    read: 16\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /analytics/sessions\n  method: get\n  operationId: listSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/sessions.csv\n  method: get\n  operationId: listSessionsCSV\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/aggregated\n\
  \  method: get\n  operationId: getAggregation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/aggregated.csv\n  method: get\n  operationId: getAggregationCSV\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/session-events/{sessionId}\n  method: get\n  operationId: listSessionEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/session-events/{sessionId}.csv\n  method: get\n  operationId: listSessionEventsCSV\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /microapps\n  method: get\n  operationId: listMicroapps\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /microapps/{microappId}/completion-events\n  method: get\n  operationId: listCompletionEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /microapps/{microappId}/share\n  method: post\n  operationId: shareMicroappById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /microapps/{microappId}/instance\n  method: post\n  operationId: createdInstanceForMicroappById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /instances/{instanceId}\n  method: put\n  operationId: createdInstanceForMicroappByInstanceId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sharedMicroapps\n  method: get\n  operationId: listSharedMicroapps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sharedMicroapps/{microappId}\n  method: get\n  operationId: getShareMicroappById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sharedMicroapps/{microappId}\n  method:\
  \ put\n  operationId: updateShareMicroappById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{shortUrlKey}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{microappId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /personalization/{microappId}/info\n  method: get\n  operationId: personalizationMicroappInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /personalization/{microappId}/instances\n  method:\
  \ post\n  operationId: personalizationMicroappInstances\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /personalization/{microappId}/instances/{instanceId}\n  method: patch\n  operationId: personalizationInstanceCreation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users\n  method: get\n  operationId: listUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users.csv\n  method: get\n  operationId: listUsersCsv\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{id}\n  method: get\n  operationId: getUserById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tiled/agentic-access/tiled-agentic-access.yml
summary_line: 22 operations · 6 acting
tags:
- Company
- No-Code
- Interactive Content
- Micro Apps
- Sales Enablement
- Marketing
- Content Management
- Artificial Intelligence
---
