---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 7
api_specs:
- filename: swanum-com-comps-api-openapi.yml
  format: yaml
  label: Comps — Vinted sold prices Comps API
  slug: swanum-com-comps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swanum-com/openapi/swanum-com-comps-api-openapi.yml
consequence_counts:
  read: 7
  safety-critical: 1
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Comps — Vinted sold prices Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /comps/api/v1/watches/{watch_id}
operation_count: 11
overview: 'Comps — Vinted sold prices exposes 11 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read, 3 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Comps — Vinted sold prices
provider_slug: swanum-com
slug: swanum-com-agentic-access
source_filename: swanum-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-31'\nmethod: generated\nsource: openapi/swanum-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 7\n    acting: 4\n  by_consequence:\n    read: 7\n    write: 3\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /comps/api/v1/vinted/sold\n  method: get\n  operationId: vinted_sold_comps_api_v1_vinted_sold_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /comps/api/v1/vinted/compare\n  method: get\n  operationId: vinted_compare_comps_api_v1_vinted_compare_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n   \
  \ subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /comps/api/v1/watches\n  method: get\n  operationId: list_watches_comps_api_v1_watches_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /comps/api/v1/watches\n  method: post\n  operationId: create_watch_comps_api_v1_watches_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /comps/api/v1/watches/{watch_id}\n  method: delete\n  operationId: delete_watch_comps_api_v1_watches__watch_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n\
  \      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /comps/api/v1/alerts\n  method: get\n  operationId: list_alerts_comps_api_v1_alerts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /comps/api/v1/alerts\n  method: post\n  operationId: create_alert_comps_api_v1_alerts_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /comps/api/v1/alerts/{alert_id}\n  method: delete\n  operationId: delete_alert_comps_api_v1_alerts__alert_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n  \
  \  token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /comps/api/v1/vinted/categories\n  method: get\n  operationId: vinted_categories_comps_api_v1_vinted_categories_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /comps/api/v1/usage\n  method: get\n  operationId: usage_comps_api_v1_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /comps/api/v1/health\n  method: get\n  operationId: health_comps_api_v1_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/swanum-com/agentic-access/swanum-com-agentic-access.yml
summary_line: 11 operations · 4 acting · 1 human-in-the-loop
tags:
- Company
- Vinted
- PriceData
- Marketplace
- Europe
---
