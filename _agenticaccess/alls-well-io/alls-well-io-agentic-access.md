---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 11
api_specs:
- filename: alls-well-io-badges-api-openapi.yml
  format: yaml
  label: All's Well Badges API
  slug: alls-well-io-badges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alls-well-io/openapi/alls-well-io-badges-api-openapi.yml
- filename: alls-well-io-checks-api-openapi.yml
  format: yaml
  label: All's Well Checks API
  slug: alls-well-io-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alls-well-io/openapi/alls-well-io-checks-api-openapi.yml
- filename: alls-well-io-heartbeats-api-openapi.yml
  format: yaml
  label: All's Well Heartbeats API
  slug: alls-well-io-heartbeats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alls-well-io/openapi/alls-well-io-heartbeats-api-openapi.yml
- filename: alls-well-io-incidents-api-openapi.yml
  format: yaml
  label: All's Well Incidents API
  slug: alls-well-io-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alls-well-io/openapi/alls-well-io-incidents-api-openapi.yml
- filename: alls-well-io-monitors-api-openapi.yml
  format: yaml
  label: All's Well Monitors API
  slug: alls-well-io-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alls-well-io/openapi/alls-well-io-monitors-api-openapi.yml
- filename: alls-well-io-notification-contacts-api-openapi.yml
  format: yaml
  label: All's Well Notification contacts API
  slug: alls-well-io-notification-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alls-well-io/openapi/alls-well-io-notification-contacts-api-openapi.yml
- filename: alls-well-io-projects-api-openapi.yml
  format: yaml
  label: All's Well Projects API
  slug: alls-well-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alls-well-io/openapi/alls-well-io-projects-api-openapi.yml
- filename: alls-well-io-teams-api-openapi.yml
  format: yaml
  label: All's Well Teams API
  slug: alls-well-io-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alls-well-io/openapi/alls-well-io-teams-api-openapi.yml
consequence_counts:
  physical: 1
  read: 11
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: All's Well Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /ping/{token}
operation_count: 22
overview: 'All''s Well exposes 22 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read, 10 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: All's Well
provider_slug: alls-well-io
slug: alls-well-io-agentic-access
source_filename: alls-well-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/alls-well-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    connected: 11\n    acting: 11\n  by_consequence:\n    read: 11\n    write: 10\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /monitors\n  method: get\n  operationId: listMonitors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitors\n  method: post\n  operationId: createMonitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitors/{monitor}\n  method: get\n  operationId: getMonitor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitors/{monitor}\n  method: patch\n  operationId: updateMonitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitors/{monitor}\n  method: put\n  operationId: updateMonitorWithPut\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n \
  \   audit: required\n- path: /monitors/{monitor}\n  method: delete\n  operationId: deleteMonitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitors/{monitor}/toggle\n  method: post\n  operationId: toggleMonitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monitors/{monitor}/checks\n  method: get\n  operationId: listMonitorChecks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitors/{monitor}/incidents\n\
  \  method: get\n  operationId: listMonitorIncidents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /incidents\n  method: get\n  operationId: listIncidents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects\n  method: post\n  operationId: createProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /team\n  method: get\n  operationId:\
  \ getTeam\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /notification-contacts\n  method: get\n  operationId: listNotificationContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /notification-contacts\n  method: post\n  operationId: createNotificationContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /notification-contacts/{notificationContact}\n  method: get\n  operationId: getNotificationContact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /notification-contacts/{notificationContact}\n  method: patch\n  operationId: updateNotificationContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /notification-contacts/{notificationContact}\n  method: put\n  operationId: updateNotificationContactWithPut\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /notification-contacts/{notificationContact}\n  method: delete\n  operationId: deleteNotificationContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ping/{token}\n  method: post\n  operationId: sendHeartbeat\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ping/{token}\n  method: get\n  operationId: sendHeartbeatWithGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /badge/{monitor}\n  method: get\n  operationId: getMonitorBadge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/alls-well-io/agentic-access/alls-well-io-agentic-access.yml
summary_line: 22 operations · 11 acting
tags:
- Company
- Uptime Monitoring
- Status Pages
- Incident Management
- Heartbeat Monitoring
- SSL Monitoring
- Observability
- MCP
- Alerting
---
