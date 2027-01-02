---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 5
api_specs:
- filename: tabfleet-com-health-api-openapi.yml
  format: yaml
  label: Tabfleet Health API
  slug: tabfleet-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabfleet-com/openapi/tabfleet-com-health-api-openapi.yml
- filename: tabfleet-com-sessions-api-openapi.yml
  format: yaml
  label: Tabfleet Sessions API
  slug: tabfleet-com-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabfleet-com/openapi/tabfleet-com-sessions-api-openapi.yml
- filename: tabfleet-com-usage-api-openapi.yml
  format: yaml
  label: Tabfleet Usage API
  slug: tabfleet-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabfleet-com/openapi/tabfleet-com-usage-api-openapi.yml
- filename: tabfleet-com-viewer-settings-api-openapi.yml
  format: yaml
  label: Tabfleet Viewer Settings API
  slug: tabfleet-com-viewer-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabfleet-com/openapi/tabfleet-com-viewer-settings-api-openapi.yml
consequence_counts:
  read: 5
  safety-critical: 3
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: Tabfleet Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/sessions/{id}/connection
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/sessions/{id}/share
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/viewer-settings
operation_count: 12
overview: 'Tabfleet exposes 12 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 4 write, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tabfleet
provider_slug: tabfleet-com
slug: tabfleet-com-agentic-access
source_filename: tabfleet-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/tabfleet-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 5\n    acting: 7\n  by_consequence:\n    read: 5\n    write: 4\n    safety-critical: 3\n  human_in_the_loop_required: 3\noperations:\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sessions\n  method: get\n  operationId: listSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sessions\n  method:\
  \ post\n  operationId: createSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sessions/{id}\n  method: get\n  operationId: getSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sessions/{id}\n  method: delete\n  operationId: closeSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sessions/{id}/connection\n  method: post\n  operationId: refreshConnection\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/sessions/{id}/viewer\n  method: post\n  operationId: createViewerConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sessions/{id}/share\n  method: post\n  operationId: createLiveView\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/sessions/{id}/share\n  method: delete\n  operationId: revokeLiveViews\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/viewer-settings\n  method: get\n  operationId: getViewerSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/viewer-settings\n  method: post\n  operationId: setViewerSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit:\
  \ required\n- path: /v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tabfleet-com/agentic-access/tabfleet-com-agentic-access.yml
summary_line: 12 operations · 7 acting · 3 human-in-the-loop
tags:
- Cloud
- Browser
- Artificial Intelligence
- Automation
- MCP
---
