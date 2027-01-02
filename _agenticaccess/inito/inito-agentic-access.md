---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 8
api_specs:
- filename: inito-bottomsheets-api-openapi.yml
  format: yaml
  label: Inito Bottomsheets API
  slug: inito-bottomsheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inito/openapi/inito-bottomsheets-api-openapi.yml
- filename: inito-custom-cards-api-openapi.yml
  format: yaml
  label: Inito Custom Cards API
  slug: inito-custom-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inito/openapi/inito-custom-cards-api-openapi.yml
- filename: inito-dyk-notification-api-openapi.yml
  format: yaml
  label: Inito Dyk Notification API
  slug: inito-dyk-notification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inito/openapi/inito-dyk-notification-api-openapi.yml
- filename: inito-fastapi-api-openapi.yml
  format: yaml
  label: Inito Fast API
  slug: inito-fastapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inito/openapi/inito-fastapi-api-openapi.yml
- filename: inito-format-cycle-api-openapi.yml
  format: yaml
  label: Inito Format Cycle API
  slug: inito-format-cycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inito/openapi/inito-format-cycle-api-openapi.yml
- filename: inito-get-cards-api-openapi.yml
  format: yaml
  label: Inito Get Cards API
  slug: inito-get-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inito/openapi/inito-get-cards-api-openapi.yml
- filename: inito-popup-list-api-openapi.yml
  format: yaml
  label: Inito Popup List API
  slug: inito-popup-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inito/openapi/inito-popup-list-api-openapi.yml
- filename: inito-replacement-cards-api-openapi.yml
  format: yaml
  label: Inito Replacement Cards API
  slug: inito-replacement-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inito/openapi/inito-replacement-cards-api-openapi.yml
- filename: inito-results-ui-api-openapi.yml
  format: yaml
  label: Inito Results Ui API
  slug: inito-results-ui-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inito/openapi/inito-results-ui-api-openapi.yml
- filename: inito-run-tracking-algo-api-openapi.yml
  format: yaml
  label: Inito Run Tracking Algo API
  slug: inito-run-tracking-algo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inito/openapi/inito-run-tracking-algo-api-openapi.yml
consequence_counts:
  read: 8
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Inito Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'Inito exposes 12 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Inito
provider_slug: inito
slug: inito-agentic-access
source_filename: inito-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: generated\nsource: openapi/inito-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 8\n    acting: 4\n  by_consequence:\n    read: 8\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /custom_cards\n  method: get\n  operationId: get_custom_cards_custom_cards_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/custom_cards\n  method: get\n  operationId: get_custom_cards_v2_custom_cards_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /popup_list\n  method: get\n  operationId: get_popup_list_popup_list_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bottomsheets\n  method: get\n  operationId: get_bottomsheets_bottomsheets_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dyk_notification\n  method: post\n  operationId: dyk_notification_dyk_notification_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /results_ui\n  method: get\n  operationId: get_results_ui_results_ui_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /replacement_cards\n  method: get\n  operationId: get_replacement_cards_replacement_cards_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /get_cards\n  method: get\n  operationId: get_cards_from_triggers_get_cards_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: root__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /format_cycle\n  method: post\n  operationId: format_cycle_format_cycle_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /run_tracking_algo\n  method: post\n  operationId: run_reasoning_engine_run_tracking_algo_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/run_tracking_algo\n  method: post\n  operationId: run_reasoning_engine_v2_v2_run_tracking_algo_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/inito/agentic-access/inito-agentic-access.yml
summary_line: 12 operations · 4 acting
tags:
- Company
- Fertility
- Health Tech
- Wearables
- Artificial Intelligence
---
