---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 23
api_specs:
- filename: greynoise-callback-api-openapi.yml
  format: yaml
  label: GreyNoise Intelligence Callback API
  slug: greynoise-callback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greynoise/openapi/greynoise-callback-api-openapi.yml
- filename: greynoise-community-api-openapi.yml
  format: yaml
  label: GreyNoise Intelligence Community API
  slug: greynoise-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greynoise/openapi/greynoise-community-api-openapi.yml
- filename: greynoise-cve-api-openapi.yml
  format: yaml
  label: GreyNoise Intelligence CVE API
  slug: greynoise-cve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greynoise/openapi/greynoise-cve-api-openapi.yml
- filename: greynoise-gnql-api-openapi.yml
  format: yaml
  label: GreyNoise Intelligence GNQL API
  slug: greynoise-gnql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greynoise/openapi/greynoise-gnql-api-openapi.yml
- filename: greynoise-ip-lookup-api-openapi.yml
  format: yaml
  label: GreyNoise Intelligence IP Lookup API
  slug: greynoise-ip-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greynoise/openapi/greynoise-ip-lookup-api-openapi.yml
- filename: greynoise-ip-timeline-api-openapi.yml
  format: yaml
  label: GreyNoise Intelligence IP Timeline API
  slug: greynoise-ip-timeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greynoise/openapi/greynoise-ip-timeline-api-openapi.yml
- filename: greynoise-recall-api-openapi.yml
  format: yaml
  label: GreyNoise Intelligence Recall API
  slug: greynoise-recall-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greynoise/openapi/greynoise-recall-api-openapi.yml
- filename: greynoise-sessions-api-openapi.yml
  format: yaml
  label: GreyNoise Intelligence Sessions API
  slug: greynoise-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greynoise/openapi/greynoise-sessions-api-openapi.yml
- filename: greynoise-tags-api-openapi.yml
  format: yaml
  label: GreyNoise Intelligence Tags API
  slug: greynoise-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greynoise/openapi/greynoise-tags-api-openapi.yml
- filename: greynoise-utility-api-openapi.yml
  format: yaml
  label: GreyNoise Intelligence Utility API
  slug: greynoise-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greynoise/openapi/greynoise-utility-api-openapi.yml
- filename: greynoise-app-greynoise-settings-api-openapi.yml
  format: yaml
  label: GreyNoise Intelligence App Greynoise Settings API
  slug: greynoise-app-greynoise-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greynoise/openapi/greynoise-app-greynoise-settings-api-openapi.yml
- filename: greynoise-blocklists-api-openapi.yml
  format: yaml
  label: GreyNoise Intelligence Blocklists API
  slug: greynoise-blocklists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greynoise/openapi/greynoise-blocklists-api-openapi.yml
- filename: greynoise-business-service-intelligence-api-openapi.yml
  format: yaml
  label: GreyNoise Intelligence Business Service Intelligence API
  slug: greynoise-business-service-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greynoise/openapi/greynoise-business-service-intelligence-api-openapi.yml
- filename: greynoise-psychic-api-openapi.yml
  format: yaml
  label: GreyNoise Intelligence Psychic API
  slug: greynoise-psychic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greynoise/openapi/greynoise-psychic-api-openapi.yml
- filename: greynoise-threat-briefs-api-openapi.yml
  format: yaml
  label: GreyNoise Intelligence Threat Briefs API
  slug: greynoise-threat-briefs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greynoise/openapi/greynoise-threat-briefs-api-openapi.yml
consequence_counts:
  read: 23
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: GreyNoise Intelligence Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 27
overview: 'GreyNoise Intelligence exposes 27 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GreyNoise Intelligence
provider_slug: greynoise
slug: greynoise-agentic-access
source_filename: greynoise-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-09-23'\nmethod: generated\nsource: openapi/greynoise-callback-api-openapi.yml, openapi/greynoise-community-api-openapi.yml,\n  openapi/greynoise-cve-api-openapi.yml, openapi/greynoise-gnql-api-openapi.yml, openapi/greynoise-ip-lookup-api-openapi.yml,\n  openapi/greynoise-ip-timeline-api-openapi.yml, openapi/greynoise-recall-api-openapi.yml, openapi/greynoise-sessions-api-openapi.yml,\n  openapi/greynoise-tags-api-openapi.yml, openapi/greynoise-utility-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 27\n  by_action_class:\n    acting: 4\n    connected: 23\n  by_consequence:\n    write: 4\n    read: 23\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/callback/export-ips\n  method: post\n  operationId:\
  \ CallbackExportIPs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/callback/ip/{ip}\n  method: get\n  operationId: CallbackGetIP\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/callback/ips\n  method: post\n  operationId: CallbackListIPs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/callback/overview\n  method: post\n  operationId: CallbackOverview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/community/{ip}\n  method: get\n  operationId: getCommunityIP\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cve/{cve_id}\n  method: get\n  operationId: getCVE\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/cves\n  method: post\n  operationId: bulkCVELookup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/gnql\n  method: get\n  operationId: gnqlV3Query\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n   \
  \ subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/gnql/metadata\n  method: get\n  operationId: gnqlV3MetadataQuery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/gnql/stats\n  method: get\n  operationId: gnqlV3Stats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/ip\n  method: post\n  operationId: V3MultiIP\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/ip/{ip}\n  method: get\n  operationId: V3IP\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n   \
  \ token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/noise/ips/{ip}/timeline\n  method: get\n  operationId: getIPTimelineFieldSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/gnql/timeseries\n  method: get\n  operationId: gnqlTimeSeries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/gnql/timeseries/stats\n  method: get\n  operationId: gnqlTimeSeriesStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/sessions\n  method: get\n  operationId: getSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/sessions/connections\n  method: get\n\
  \  operationId: getSessionConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/sessions/counts\n  method: get\n  operationId: getSessionCounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/sessions/export\n  method: get\n  operationId: exportSessionsPcap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/sessions/fields\n  method: get\n  operationId: getSessionFields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/sessions/timeseries\n  method: get\n  operationId: getSessionTimeseries\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/sessions/unique\n  method: get\n  operationId: getSessionUniqueValues\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/sessions/{session_id}\n  method: get\n  operationId: getSessionById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/sessions/{session_id}/export\n  method: get\n  operationId: exportSessionData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/sessions/{session_id}/frames\n  method: get\n  operationId: getSessionPcap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v3/tags\n  method: get\n  operationId: listTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ping\n  method: get\n  operationId: ping\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/greynoise/agentic-access/greynoise-agentic-access.yml
summary_line: 27 operations · 4 acting
tags:
- Security
- Threat Intelligence
- Cybersecurity
- IP Reputation
- Vulnerability Management
- Network Telemetry
- SOC Automation
- Public APIs
---
