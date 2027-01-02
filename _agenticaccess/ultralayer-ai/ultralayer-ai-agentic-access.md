---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 15
api_specs:
- filename: ultralayer-ai-account-api-openapi.yml
  format: yaml
  label: Ultralayer Account API
  slug: ultralayer-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ultralayer-ai/openapi/ultralayer-ai-account-api-openapi.yml
- filename: ultralayer-ai-alert-api-openapi.yml
  format: yaml
  label: Ultralayer Alert API
  slug: ultralayer-ai-alert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ultralayer-ai/openapi/ultralayer-ai-alert-api-openapi.yml
- filename: ultralayer-ai-filings-api-openapi.yml
  format: yaml
  label: Ultralayer Filings API
  slug: ultralayer-ai-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ultralayer-ai/openapi/ultralayer-ai-filings-api-openapi.yml
- filename: ultralayer-ai-search-api-openapi.yml
  format: yaml
  label: Ultralayer Search API
  slug: ultralayer-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ultralayer-ai/openapi/ultralayer-ai-search-api-openapi.yml
- filename: ultralayer-ai-signal-api-openapi.yml
  format: yaml
  label: Ultralayer Signal API
  slug: ultralayer-ai-signal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ultralayer-ai/openapi/ultralayer-ai-signal-api-openapi.yml
- filename: ultralayer-ai-source-api-openapi.yml
  format: yaml
  label: Ultralayer Source API
  slug: ultralayer-ai-source-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ultralayer-ai/openapi/ultralayer-ai-source-api-openapi.yml
consequence_counts:
  physical: 3
  read: 15
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Ultralayer Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0/account/send_feedback
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0/search/list_wire
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0/search/wire_storyline
operation_count: 26
overview: 'Ultralayer exposes 26 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read, 8 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Ultralayer
provider_slug: ultralayer-ai
slug: ultralayer-ai-agentic-access
source_filename: ultralayer-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/ultralayer-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    acting: 11\n    connected: 15\n  by_consequence:\n    write: 8\n    read: 15\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v0/search/identify_stakeholders\n  method: post\n  operationId: identify_stakeholders\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/search/screen_stocks\n  method: post\n  operationId: screen_stocks\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/search/search_developments\n  method: post\n  operationId: search_developments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/search/retrieve_development\n  method: post\n  operationId: retrieve_development\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/search/retrieve_event_developments\n  method: post\n  operationId: retrieve_event_developments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v0/search/search_events\n  method: post\n  operationId: search_events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/search/list_wire\n  method: post\n  operationId: list_wire\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/search/wire_storyline\n  method: post\n  operationId: wire_storyline\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /v0/search/retrieve_entity\n  method: post\n  operationId: retrieve_entity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/alert/create_alert\n  method: post\n  operationId: create_alert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/alert/get_alerts\n  method: get\n  operationId: get_alerts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/alert/deactivate_alert\n  method: post\n  operationId: deactivate_alert\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/alert/activate_alert\n  method: post\n  operationId: activate_alert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/alert/delete_alert\n  method: post\n  operationId: delete_alert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/signal/market\n  method: post\n  operationId: market_signal\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/signal/retrieve_signal\n  method: post\n  operationId: retrieve_signal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/signal/retrieve_signal_cross_section\n  method: post\n  operationId: retrieve_signal_cross_section\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/signal/list_signals\n  method: post\n  operationId: list_signals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/signal/retrieve_signal_coverage\n\
  \  method: post\n  operationId: retrieve_signal_coverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/filings/list_guidance\n  method: post\n  operationId: list_guidance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/filings/list_guidance_outcomes\n  method: post\n  operationId: list_guidance_outcomes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/filings/list_changes\n  method: post\n  operationId: list_changes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/filings/guidance_bias\n  method: post\n  operationId: guidance_bias\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /source/{source_table}/{source_id}/{access_key}\n  method: get\n  operationId: retrieve_source\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/account/get_account\n  method: get\n  operationId: get_account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/account/send_feedback\n  method: post\n  operationId: send_feedback\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/ultralayer-ai/agentic-access/ultralayer-ai-agentic-access.yml
summary_line: 26 operations · 11 acting
tags:
- Company
- Artificial Intelligence
- Finance
- Market Data
- Real-Time
- Stock Intelligence
---
