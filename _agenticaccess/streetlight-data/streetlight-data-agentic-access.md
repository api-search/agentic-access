---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 16
api_specs:
- filename: streetlight-data-analyses-api-openapi.yml
  format: yaml
  label: StreetLight Data Analyses API
  slug: streetlight-data-analyses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetlight-data/openapi/streetlight-data-analyses-api-openapi.yml
- filename: streetlight-data-date-ranges-api-openapi.yml
  format: yaml
  label: StreetLight Data Date Ranges API
  slug: streetlight-data-date-ranges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetlight-data/openapi/streetlight-data-date-ranges-api-openapi.yml
- filename: streetlight-data-debug-api-openapi.yml
  format: yaml
  label: StreetLight Data Debug API
  slug: streetlight-data-debug-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetlight-data/openapi/streetlight-data-debug-api-openapi.yml
- filename: streetlight-data-downloads-api-openapi.yml
  format: yaml
  label: StreetLight Data Downloads API
  slug: streetlight-data-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetlight-data/openapi/streetlight-data-downloads-api-openapi.yml
- filename: streetlight-data-geometry-api-openapi.yml
  format: yaml
  label: StreetLight Data Geometry API
  slug: streetlight-data-geometry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetlight-data/openapi/streetlight-data-geometry-api-openapi.yml
- filename: streetlight-data-metrics-api-openapi.yml
  format: yaml
  label: StreetLight Data Metrics API
  slug: streetlight-data-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetlight-data/openapi/streetlight-data-metrics-api-openapi.yml
- filename: streetlight-data-segment-count-api-openapi.yml
  format: yaml
  label: StreetLight Data Segment Count API
  slug: streetlight-data-segment-count-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetlight-data/openapi/streetlight-data-segment-count-api-openapi.yml
- filename: streetlight-data-tags-api-openapi.yml
  format: yaml
  label: StreetLight Data Tags API
  slug: streetlight-data-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetlight-data/openapi/streetlight-data-tags-api-openapi.yml
- filename: streetlight-data-usage-api-openapi.yml
  format: yaml
  label: StreetLight Data Usage API
  slug: streetlight-data-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetlight-data/openapi/streetlight-data-usage-api-openapi.yml
- filename: streetlight-data-zones-api-openapi.yml
  format: yaml
  label: StreetLight Data Zones API
  slug: streetlight-data-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streetlight-data/openapi/streetlight-data-zones-api-openapi.yml
consequence_counts:
  read: 16
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: StreetLight Data Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 32
overview: 'StreetLight Data exposes 32 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read and 16 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: StreetLight Data
provider_slug: streetlight-data
slug: streetlight-data-agentic-access
source_filename: streetlight-data-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: generated\nsource: openapi/streetlight-data-advanced-traffic-counts-api-openapi.yml, openapi/streetlight-data-insight-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 32\n  by_action_class:\n    connected: 16\n    acting: 16\n  by_consequence:\n    read: 16\n    write: 16\n  human_in_the_loop_required: 0\noperations:\n- path: /date_ranges/{country}/{travel_mode}/{source}\n  method: get\n  operationId: satc-date-ranges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /echo\n  method: post\n  operationId: satc-echo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /geometry\n  method: post\n  operationId: satc-geometry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /geometry/paging/{uuid}\n  method: post\n  operationId: satc-geometry-paging\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /metrics\n  method: post\n  operationId: satc-metrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metrics/paging/{uuid}\n\
  \  method: post\n  operationId: satc-metrics-paging\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /segmentcount\n  method: post\n  operationId: satc-segmentcount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  operationId: satc-usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analyses\n  method: post\n  operationId: create-and-run-an-analysis\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analyses/cancel/{analysis_name}\n  method: post\n  operationId: cancel-an-analysis-by-name\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analyses/cancel/{analysis_uuid}\n  method: post\n  operationId: cancel-an-analysis-by-uuid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analyses/download/name/{name}/{metric}\n  method: get\n  operationId: get-metrics-by-analysis-name\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analyses/download/name/{name}/{shapefile}\n  method: get\n  operationId: get-shapefile-by-analysis-name\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analyses/download/uuid/{uuid}/{metric}\n  method: get\n  operationId: get-metrics-by-uuid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analyses/download/uuid/{uuid}/{shapefile}\n  method: get\n  operationId: get-shapefile-by-uuid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analyses/search\n  method: get\n  operationId: search-analyses\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analyses/status\n  method: post\n  operationId: query-analysis-status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analyses/tags\n  method: post\n  operationId: create-a-tag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analyses/tags\n  method: delete\n  operationId: delete-a-tag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n   \
  \ audit: required\n- path: /analyses/{analysis_name}\n  method: put\n  operationId: edit-an-analysis-by-name\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analyses/{analysis_name}\n  method: delete\n  operationId: delete-an-analysis-by-name\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analyses/{analysis_uuid}\n  method: put\n  operationId: edit-an-analysis-by-uuid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n  \
  \  escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analyses/{analysis_uuid}\n  method: delete\n  operationId: delete-an-analysis-by-uuid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analyses/{analysis_uuid}/review_detail\n  method: get\n  operationId: get-information-for-an-analysis-in-review\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /date_ranges/{country}/{travel_mode_type}\n  method: get\n  operationId: query-available-data-periods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /debug/echo\n  method: post\n  operationId: echo-a-message-for-debugging\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /osm_ids/search\n  method: post\n  operationId: search-osm-ids\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags\n  method: get\n  operationId: list-available-tags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags/remove_analyses_tag\n  method: post\n  operationId: remove-tag-from-an-analysis\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/tag_analyses\n  method: post\n  operationId: tag-an-analysis\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /zone_sets\n  method: post\n  operationId: create-a-zone-set\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /zone_sets/search\n  method: get\n  operationId: search-zones\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/streetlight-data/agentic-access/streetlight-data-agentic-access.yml
summary_line: 32 operations · 16 acting
tags:
- Company
- Transportation
- Data
- Analytics
---
