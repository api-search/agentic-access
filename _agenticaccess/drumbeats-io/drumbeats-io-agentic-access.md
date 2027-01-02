---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 20
api_specs:
- filename: drumbeats-io-incidents-api-openapi.yml
  format: yaml
  label: Drumbeats.io Incidents API
  slug: drumbeats-io-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drumbeats-io/openapi/drumbeats-io-incidents-api-openapi.yml
- filename: drumbeats-io-monitors-api-openapi.yml
  format: yaml
  label: Drumbeats.io Monitors API
  slug: drumbeats-io-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drumbeats-io/openapi/drumbeats-io-monitors-api-openapi.yml
- filename: drumbeats-io-notification-channels-api-openapi.yml
  format: yaml
  label: Drumbeats.io Notification Channels API
  slug: drumbeats-io-notification-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drumbeats-io/openapi/drumbeats-io-notification-channels-api-openapi.yml
- filename: drumbeats-io-notification-groups-api-openapi.yml
  format: yaml
  label: Drumbeats.io Notification Groups API
  slug: drumbeats-io-notification-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drumbeats-io/openapi/drumbeats-io-notification-groups-api-openapi.yml
- filename: drumbeats-io-ping-api-openapi.yml
  format: yaml
  label: Drumbeats.io Ping API
  slug: drumbeats-io-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drumbeats-io/openapi/drumbeats-io-ping-api-openapi.yml
- filename: drumbeats-io-projects-api-openapi.yml
  format: yaml
  label: Drumbeats.io Projects API
  slug: drumbeats-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drumbeats-io/openapi/drumbeats-io-projects-api-openapi.yml
consequence_counts:
  read: 20
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Drumbeats.io Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 31
overview: 'Drumbeats.io exposes 31 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read and 11 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Drumbeats.io
provider_slug: drumbeats-io
slug: drumbeats-io-agentic-access
source_filename: drumbeats-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/drumbeats-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 31\n  by_action_class:\n    connected: 20\n    acting: 11\n  by_consequence:\n    read: 20\n    write: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/ping/{monitorId}\n  method: get\n  operationId: getV1PingByMonitorId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ping/{monitorId}\n  method: post\n  operationId: postV1PingByMonitorId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ping/{monitorId}/{event}\n  method: get\n  operationId: getV1PingByMonitorIdByEvent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ping/{monitorId}/{event}\n  method: post\n  operationId: postV1PingByMonitorIdByEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/s-ping/{projectId}/{slug}\n  method: get\n  operationId: getV1SPingByProjectIdBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/s-ping/{projectId}/{slug}\n\
  \  method: post\n  operationId: postV1SPingByProjectIdBySlug\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/s-ping/{projectId}/{slug}/{event}\n  method: get\n  operationId: getV1SPingByProjectIdBySlugByEvent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/s-ping/{projectId}/{slug}/{event}\n  method: post\n  operationId: postV1SPingByProjectIdBySlugByEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/incidents\n\
  \  method: get\n  operationId: getV1Incidents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/incidents/{id}\n  method: get\n  operationId: getV1IncidentsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/incidents/{id}/acknowledge\n  method: post\n  operationId: postV1IncidentsByIdAcknowledge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/incidents/{id}/resolve\n  method: post\n  operationId: postV1IncidentsByIdResolve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/monitors\n  method: post\n  operationId: postV1Monitors\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/monitors\n  method: get\n  operationId: getV1Monitors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/monitors/{monitorId}\n  method: get\n  operationId: getV1MonitorsByMonitorId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/monitors/{monitorId}\n\
  \  method: patch\n  operationId: patchV1MonitorsByMonitorId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/monitors/{monitorId}\n  method: delete\n  operationId: deleteV1MonitorsByMonitorId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/monitors/{monitorId}/pause\n  method: post\n  operationId: postV1MonitorsByMonitorIdPause\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/monitors/{monitorId}/resume\n  method: post\n  operationId: postV1MonitorsByMonitorIdResume\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/monitors/{monitorId}/pings\n  method: get\n  operationId: getV1MonitorsByMonitorIdPings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/monitors/{monitorId}/incidents\n  method: get\n  operationId: getV1MonitorsByMonitorIdIncidents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects\n  method:\
  \ get\n  operationId: getV1Projects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}\n  method: get\n  operationId: getV1ProjectsByProjectId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/monitors/{monitorId}/pings/{pingId}/payload\n  method: get\n  operationId: getV1MonitorsByMonitorIdPingsByPingIdPayload\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/monitors/{monitorId}/warnings\n  method: get\n  operationId: getV1MonitorsByMonitorIdWarnings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/notification-channels/types\n  method:\
  \ get\n  operationId: getV1NotificationChannelsTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/notification-channels\n  method: get\n  operationId: getV1NotificationChannels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/notification-channels/{id}\n  method: get\n  operationId: getV1NotificationChannelsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/notification-groups\n  method: get\n  operationId: getV1NotificationGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/notification-groups/{id}\n  method: get\n  operationId: getV1NotificationGroupsById\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/notification-groups/{id}/channels\n  method: get\n  operationId: getV1NotificationGroupsByIdChannels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/drumbeats-io/agentic-access/drumbeats-io-agentic-access.yml
summary_line: 31 operations · 11 acting
tags:
- Company
- Monitoring
- Cron Jobs
- Heartbeat Monitoring
- Uptime Monitoring
- Incident Management
- Alerting
- MCP
- DevOps
---
