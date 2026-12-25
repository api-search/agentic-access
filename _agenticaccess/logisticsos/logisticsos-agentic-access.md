---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 10
api_specs:
- filename: logisticsos-clustering-apis-api-openapi.yml
  format: yaml
  label: LogisticsOS Clustering APIs API
  slug: logisticsos-clustering-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logisticsos/openapi/logisticsos-clustering-apis-api-openapi.yml
- filename: logisticsos-optimization-apis-api-openapi.yml
  format: yaml
  label: LogisticsOS Optimization APIs API
  slug: logisticsos-optimization-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logisticsos/openapi/logisticsos-optimization-apis-api-openapi.yml
- filename: logisticsos-route-optimization-api-openapi.yml
  format: yaml
  label: LogisticsOS route optimization API
  slug: logisticsos-route-optimization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logisticsos/openapi/logisticsos-route-optimization-api-openapi.yml
- filename: logisticsos-routing-apis-api-openapi.yml
  format: yaml
  label: LogisticsOS Routing APIs API
  slug: logisticsos-routing-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logisticsos/openapi/logisticsos-routing-apis-api-openapi.yml
consequence_counts:
  read: 10
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: LogisticsOS Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 23
overview: 'LogisticsOS exposes 23 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 13 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: LogisticsOS
provider_slug: logisticsos
slug: logisticsos-agentic-access
source_filename: logisticsos-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/logisticsos-openapi.yml, openapi/logisticsos-v2-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    acting: 13\n    connected: 10\n  by_consequence:\n    write: 13\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /vrp/v3\n  method: post\n  operationId: vrp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vrp/v3\n  method: get\n  operationId: vrp_result\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tsp/v3\n  method: post\n  operationId: tsp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tsp/v3\n  method: get\n  operationId: tsp_result\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ondemand/v3\n  method: post\n  operationId: ondemand\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ondemand/v3\n  method:\
  \ get\n  operationId: ondemand_result\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /replan/v3\n  method: post\n  operationId: replan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /replan/v3\n  method: get\n  operationId: replan_result\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /route/v1\n  method: post\n  operationId: route\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /matrix/v1\n  method: post\n  operationId: matrix\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /matrix/v1\n  method: get\n  operationId: matrix_result\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /match/v1\n  method: post\n  operationId: match\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cflp/v1\n  method: post\n  operationId: cflp\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cflp/v1\n  method: get\n  operationId: cflp_result\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vrp\n  method: post\n  operationId: vrp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vrp\n  method: get\n  operationId: vrp_result\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /tsp\n  method: post\n  operationId: tsp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tsp\n  method: get\n  operationId: tsp_result\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ondemand\n  method: post\n  operationId: ondemand\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ondemand\n  method: get\n  operationId: ondemand_result\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /replan\n  method: post\n  operationId: replan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /replan\n  method: get\n  operationId: replan_result\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vrp/plot\n  method: post\n  operationId: vrp_plot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/logisticsos/agentic-access/logisticsos-agentic-access.yml
summary_line: 23 operations · 13 acting
tags:
- Company
- Route Optimization
- Logistics
- Last-Mile Delivery
- Fleet Management
- Delivery Planning
- Vehicle Routing
---
