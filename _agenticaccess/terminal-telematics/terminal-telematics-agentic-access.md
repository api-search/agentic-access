---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 30
api_specs:
- filename: terminal-telematics-applications-api-openapi.yml
  format: yaml
  label: Terminal Applications API
  slug: terminal-telematics-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-telematics/openapi/terminal-telematics-applications-api-openapi.yml
- filename: terminal-telematics-authentication-api-openapi.yml
  format: yaml
  label: Terminal Authentication API
  slug: terminal-telematics-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-telematics/openapi/terminal-telematics-authentication-api-openapi.yml
- filename: terminal-telematics-connections-api-openapi.yml
  format: yaml
  label: Terminal Connections API
  slug: terminal-telematics-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-telematics/openapi/terminal-telematics-connections-api-openapi.yml
- filename: terminal-telematics-data-management-api-openapi.yml
  format: yaml
  label: Terminal Data Management API
  slug: terminal-telematics-data-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-telematics/openapi/terminal-telematics-data-management-api-openapi.yml
- filename: terminal-telematics-devices-api-openapi.yml
  format: yaml
  label: Terminal Devices API
  slug: terminal-telematics-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-telematics/openapi/terminal-telematics-devices-api-openapi.yml
- filename: terminal-telematics-drivers-api-openapi.yml
  format: yaml
  label: Terminal Drivers API
  slug: terminal-telematics-drivers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-telematics/openapi/terminal-telematics-drivers-api-openapi.yml
- filename: terminal-telematics-fault-codes-api-openapi.yml
  format: yaml
  label: Terminal Fault Codes API
  slug: terminal-telematics-fault-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-telematics/openapi/terminal-telematics-fault-codes-api-openapi.yml
- filename: terminal-telematics-groups-api-openapi.yml
  format: yaml
  label: Terminal Groups API
  slug: terminal-telematics-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-telematics/openapi/terminal-telematics-groups-api-openapi.yml
- filename: terminal-telematics-hours-of-service-api-openapi.yml
  format: yaml
  label: Terminal Hours of Service API
  slug: terminal-telematics-hours-of-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-telematics/openapi/terminal-telematics-hours-of-service-api-openapi.yml
- filename: terminal-telematics-ifta-api-openapi.yml
  format: yaml
  label: Terminal IFTA API
  slug: terminal-telematics-ifta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-telematics/openapi/terminal-telematics-ifta-api-openapi.yml
- filename: terminal-telematics-issues-api-openapi.yml
  format: yaml
  label: Terminal Issues API
  slug: terminal-telematics-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-telematics/openapi/terminal-telematics-issues-api-openapi.yml
- filename: terminal-telematics-link-api-openapi.yml
  format: yaml
  label: Terminal Link API
  slug: terminal-telematics-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-telematics/openapi/terminal-telematics-link-api-openapi.yml
- filename: terminal-telematics-providers-api-openapi.yml
  format: yaml
  label: Terminal Providers API
  slug: terminal-telematics-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-telematics/openapi/terminal-telematics-providers-api-openapi.yml
- filename: terminal-telematics-safety-api-openapi.yml
  format: yaml
  label: Terminal Safety API
  slug: terminal-telematics-safety-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-telematics/openapi/terminal-telematics-safety-api-openapi.yml
- filename: terminal-telematics-trailers-api-openapi.yml
  format: yaml
  label: Terminal Trailers API
  slug: terminal-telematics-trailers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-telematics/openapi/terminal-telematics-trailers-api-openapi.yml
- filename: terminal-telematics-trips-api-openapi.yml
  format: yaml
  label: Terminal Trips API
  slug: terminal-telematics-trips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-telematics/openapi/terminal-telematics-trips-api-openapi.yml
- filename: terminal-telematics-usage-api-openapi.yml
  format: yaml
  label: Terminal Usage API
  slug: terminal-telematics-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-telematics/openapi/terminal-telematics-usage-api-openapi.yml
- filename: terminal-telematics-vehicle-utilization-api-openapi.yml
  format: yaml
  label: Terminal Vehicle Utilization API
  slug: terminal-telematics-vehicle-utilization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-telematics/openapi/terminal-telematics-vehicle-utilization-api-openapi.yml
- filename: terminal-telematics-vehicles-api-openapi.yml
  format: yaml
  label: Terminal Vehicles API
  slug: terminal-telematics-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terminal-telematics/openapi/terminal-telematics-vehicles-api-openapi.yml
consequence_counts:
  read: 30
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Terminal Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 43
overview: 'Terminal exposes 43 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 30 read and 13 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Terminal
provider_slug: terminal-telematics
slug: terminal-telematics-agentic-access
source_filename: terminal-telematics-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-15'\nmethod: generated\nsource: openapi/terminal.openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 43\n  by_action_class:\n    acting: 13\n    connected: 30\n  by_consequence:\n    write: 13\n    read: 30\n  human_in_the_loop_required: 0\noperations:\n- path: /public-token/exchange\n  method: post\n  operationId: publicTokenExchange\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications\n  method: get\n  operationId: listApplications\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /link/short\n  method: post\n  operationId: createShortLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /link/short/{id}\n  method: delete\n  operationId: deleteShortLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ingestion/row-counts\n  method: get\n  operationId: listRowCounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /usage\n  method: get\n  operationId: listUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vehicles\n  method: get\n  operationId: listVehicles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vehicles/{id}\n  method: get\n  operationId: getVehicle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /drivers\n  method: get\n  operationId: listDrivers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /drivers/{id}\n  method: get\n  operationId: getDriver\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hos/available-time\n  method: get\n  operationId: listHOSAvailableTime\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hos/logs\n  method: get\n  operationId: listHOSLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hos/daily-logs\n  method: get\n  operationId: listHOSDailyLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vehicles/locations\n  method: get\n  operationId: listLatestVehicleLocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vehicles/{vehicleId}/locations\n  method:\
  \ get\n  operationId: listHistoricalVehicleLocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vehicles/utilization\n  method: get\n  operationId: getVehicleUtilization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vehicles/{vehicleId}/stats/historical\n  method: get\n  operationId: listHistoricalVehicleStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trips\n  method: get\n  operationId: listTrips\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /devices\n  method: get\n  operationId: listDevices\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /safety/events\n  method: get\n  operationId: listSafetyEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /safety/events/{id}\n  method: get\n  operationId: getSafetyEvent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /safety/events/{id}/camera-media\n  method: get\n  operationId: getEventCameraMedia\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups\n  method: get\n  operationId: listGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trailers\n  method:\
  \ get\n  operationId: listTrailers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trailers/locations\n  method: get\n  operationId: listLatestTrailerLocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ifta/summary\n  method: get\n  operationId: getIFTASummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connections\n  method: get\n  operationId: listConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connections\n  method: post\n  operationId: createConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connections/current\n  method: get\n  operationId: getCurrentConnection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connections/current\n  method: patch\n  operationId: updateCurrentConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connections/current\n  method: delete\n  operationId: deleteCurrentConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /developer/replay-connection-creation\n  method: post\n  operationId: replayConnectionCreation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /syncs\n  method: post\n  operationId: requestSync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /syncs\n  method: get\n  operationId: listSyncHistory\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /syncs/{id}\n  method: get\n  operationId: getSyncJobStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /syncs/{id}/retry\n  method: post\n  operationId: retrySync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /syncs/{id}/cancel\n  method: post\n  operationId: cancelSync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /passthrough\n\
  \  method: post\n  operationId: passthrough\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /passthrough/raw\n  method: post\n  operationId: passthroughRaw\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /providers\n  method: get\n  operationId: listProviders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /issues\n  method: get\n  operationId: listIssues\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /issues/{issueId}/resolve\n  method: post\n  operationId: resolveIssue\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fault-codes/events\n  method: get\n  operationId: listFaultCodeEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/terminal-telematics/agentic-access/terminal-telematics-agentic-access.yml
summary_line: 43 operations · 13 acting
tags:
- Company
- Telematics
- Data
- Fleet Management
- Insurance
---
