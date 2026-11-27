---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 15
api_specs:
- filename: zh-ch-collector-configuration-api-openapi.yml
  format: yaml
  label: Kanton Zürich Collector configuration API
  slug: zh-ch-collector-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zh-ch/openapi/zh-ch-collector-configuration-api-openapi.yml
- filename: zh-ch-collector-state-api-openapi.yml
  format: yaml
  label: Kanton Zürich Collector state API
  slug: zh-ch-collector-state-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zh-ch/openapi/zh-ch-collector-state-api-openapi.yml
- filename: zh-ch-funktional-api-openapi.yml
  format: yaml
  label: Kanton Zürich Funktional API
  slug: zh-ch-funktional-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zh-ch/openapi/zh-ch-funktional-api-openapi.yml
- filename: zh-ch-online-data-api-openapi.yml
  format: yaml
  label: Kanton Zürich Online Data API
  slug: zh-ch-online-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zh-ch/openapi/zh-ch-online-data-api-openapi.yml
- filename: zh-ch-tests-api-openapi.yml
  format: yaml
  label: Kanton Zürich Tests API
  slug: zh-ch-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zh-ch/openapi/zh-ch-tests-api-openapi.yml
consequence_counts:
  read: 15
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Kanton Zürich Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 19
overview: 'Kanton Zürich exposes 19 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Kanton Zürich
provider_slug: zh-ch
slug: zh-ch-agentic-access
source_filename: zh-ch-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/zh-ch-education-statistics-openapi.yml, openapi/zh-ch-traffic-counts-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 15\n    acting: 4\n  by_consequence:\n    read: 15\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /basictest\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cleanup\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dbtest\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /files/{fn}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /files/{fn}\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /files/{fn}\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /files/{fn}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /html/{fn}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ogd/{sp}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recache\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /secured/{sp}\n  method: get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /umbraco/{kanton}/procedures\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /umbraco/{kanton}/filters\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /umbraco/{kanton}/{sprache}/{sp}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /zhweb/{sp}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public-service/readOnlineVbvData/{collectorid}\n  method: get\n  operationId: readOnlineVbvData\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public-service/readOnlineAggregationData/{aggregationtype}/{collectorid}\n  method: get\n  operationId: readOnlineAggregationData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public-service/readCollectorsCfg\n  method: get\n  operationId: readCollectorsCfg\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public-service/readCollectorState/{collectorid}\n  method: get\n  operationId: readCollectorState\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/zh-ch/agentic-access/zh-ch-agentic-access.yml
summary_line: 19 operations · 4 acting
tags:
- Government
- Open Data
- Switzerland
- Statistics
- Traffic
- Education
- Geodata
---
