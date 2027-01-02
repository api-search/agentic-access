---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 11
api_specs:
- filename: ransomware-tracker-com-batch-api-openapi.yml
  format: yaml
  label: Dragons Eye Ransomware Tracker Batch API
  slug: ransomware-tracker-com-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ransomware-tracker-com/openapi/ransomware-tracker-com-batch-api-openapi.yml
- filename: ransomware-tracker-com-bulk-check-api-openapi.yml
  format: yaml
  label: Dragons Eye Ransomware Tracker Bulk Check API
  slug: ransomware-tracker-com-bulk-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ransomware-tracker-com/openapi/ransomware-tracker-com-bulk-check-api-openapi.yml
- filename: ransomware-tracker-com-cve-api-openapi.yml
  format: yaml
  label: Dragons Eye Ransomware Tracker Cve API
  slug: ransomware-tracker-com-cve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ransomware-tracker-com/openapi/ransomware-tracker-com-cve-api-openapi.yml
- filename: ransomware-tracker-com-cve-batch-api-openapi.yml
  format: yaml
  label: Dragons Eye Ransomware Tracker Cve Batch API
  slug: ransomware-tracker-com-cve-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ransomware-tracker-com/openapi/ransomware-tracker-com-cve-batch-api-openapi.yml
- filename: ransomware-tracker-com-group-api-openapi.yml
  format: yaml
  label: Dragons Eye Ransomware Tracker Group API
  slug: ransomware-tracker-com-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ransomware-tracker-com/openapi/ransomware-tracker-com-group-api-openapi.yml
- filename: ransomware-tracker-com-group-intel-api-openapi.yml
  format: yaml
  label: Dragons Eye Ransomware Tracker Group Intel API
  slug: ransomware-tracker-com-group-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ransomware-tracker-com/openapi/ransomware-tracker-com-group-intel-api-openapi.yml
- filename: ransomware-tracker-com-indicator-batch-api-openapi.yml
  format: yaml
  label: Dragons Eye Ransomware Tracker Indicator Batch API
  slug: ransomware-tracker-com-indicator-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ransomware-tracker-com/openapi/ransomware-tracker-com-indicator-batch-api-openapi.yml
- filename: ransomware-tracker-com-indicator-check-api-openapi.yml
  format: yaml
  label: Dragons Eye Ransomware Tracker Indicator Check API
  slug: ransomware-tracker-com-indicator-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ransomware-tracker-com/openapi/ransomware-tracker-com-indicator-check-api-openapi.yml
- filename: ransomware-tracker-com-lookup-api-openapi.yml
  format: yaml
  label: Dragons Eye Ransomware Tracker Lookup API
  slug: ransomware-tracker-com-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ransomware-tracker-com/openapi/ransomware-tracker-com-lookup-api-openapi.yml
- filename: ransomware-tracker-com-recent-api-openapi.yml
  format: yaml
  label: Dragons Eye Ransomware Tracker Recent API
  slug: ransomware-tracker-com-recent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ransomware-tracker-com/openapi/ransomware-tracker-com-recent-api-openapi.yml
- filename: ransomware-tracker-com-vendor-report-api-openapi.yml
  format: yaml
  label: Dragons Eye Ransomware Tracker Vendor Report API
  slug: ransomware-tracker-com-vendor-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ransomware-tracker-com/openapi/ransomware-tracker-com-vendor-report-api-openapi.yml
- filename: ransomware-tracker-com-watch-api-openapi.yml
  format: yaml
  label: Dragons Eye Ransomware Tracker Watch API
  slug: ransomware-tracker-com-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ransomware-tracker-com/openapi/ransomware-tracker-com-watch-api-openapi.yml
consequence_counts:
  read: 11
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Dragons Eye Ransomware Tracker Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'Dragons Eye Ransomware Tracker exposes 12 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Dragons Eye Ransomware Tracker
provider_slug: ransomware-tracker-com
slug: ransomware-tracker-com-agentic-access
source_filename: ransomware-tracker-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/ransomware-tracker-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 11\n    acting: 1\n  by_consequence:\n    read: 11\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/lookup\n  method: get\n  operationId: v1_lookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/recent\n  method: get\n  operationId: v1_recent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/group\n  method: get\n  operationId:\
  \ v1_group\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/batch\n  method: get\n  operationId: v1_batch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vendor-report\n  method: get\n  operationId: v1_vendor_report\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bulk-check\n  method: get\n  operationId: v1_bulk_check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/watch\n  method: post\n  operationId: v1_watch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/indicator-check\n  method: get\n  operationId: v1_indicator_check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/indicator-batch\n  method: get\n  operationId: v1_indicator_batch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cve\n  method: get\n  operationId: v1_cve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cve-batch\n  method: get\n  operationId: v1_cve_batch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/group-intel\n  method: get\n  operationId: v1_group_intel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ransomware-tracker-com/agentic-access/ransomware-tracker-com-agentic-access.yml
summary_line: 12 operations · 1 acting
tags:
- Ransomware
- Threat Intelligence
- Cybersecurity
- Public Data
- Analytics
- Company
---
