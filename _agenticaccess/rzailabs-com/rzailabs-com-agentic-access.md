---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 11
api_specs:
- filename: rzailabs-com-analyses-api-openapi.yml
  format: yaml
  label: RZ AI Labs Analyses API
  slug: rzailabs-com-analyses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rzailabs-com/openapi/rzailabs-com-analyses-api-openapi.yml
- filename: rzailabs-com-config-api-openapi.yml
  format: yaml
  label: RZ AI Labs Config API
  slug: rzailabs-com-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rzailabs-com/openapi/rzailabs-com-config-api-openapi.yml
- filename: rzailabs-com-credits-api-openapi.yml
  format: yaml
  label: RZ AI Labs Credits API
  slug: rzailabs-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rzailabs-com/openapi/rzailabs-com-credits-api-openapi.yml
- filename: rzailabs-com-devices-api-openapi.yml
  format: yaml
  label: RZ AI Labs Devices API
  slug: rzailabs-com-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rzailabs-com/openapi/rzailabs-com-devices-api-openapi.yml
- filename: rzailabs-com-me-api-openapi.yml
  format: yaml
  label: RZ AI Labs Me API
  slug: rzailabs-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rzailabs-com/openapi/rzailabs-com-me-api-openapi.yml
- filename: rzailabs-com-progress-api-openapi.yml
  format: yaml
  label: RZ AI Labs Progress API
  slug: rzailabs-com-progress-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rzailabs-com/openapi/rzailabs-com-progress-api-openapi.yml
consequence_counts:
  read: 11
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: RZ AI Labs Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 18
overview: 'RZ AI Labs exposes 18 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: RZ AI Labs
provider_slug: rzailabs-com
slug: rzailabs-com-agentic-access
source_filename: rzailabs-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/rzailabs-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    connected: 11\n    acting: 7\n  by_consequence:\n    read: 11\n    write: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/me\n  method: get\n  operationId: get_me_v1_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me\n  method: delete\n  operationId: delete_account_v1_me_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me\n  method: patch\n  operationId: update_me_v1_me_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/devices\n  method: post\n  operationId: register_device_v1_devices_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/analyses\n  method: post\n  operationId: submit_analysis_v1_analyses_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/analyses\n  method: get\n  operationId: list_analyses_v1_analyses_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/analyses/{analysis_id}/progress\n  method: get\n  operationId: get_analysis_progress_v1_analyses__analysis_id__progress_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/analyses/{analysis_id}\n  method: get\n  operationId: get_analysis_v1_analyses__analysis_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/analyses/{analysis_id}\n  method: delete\n  operationId:\
  \ delete_analysis_v1_analyses__analysis_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/analyses/{analysis_id}/debug\n  method: get\n  operationId: get_analysis_debug_v1_analyses__analysis_id__debug_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/analyses/{analysis_id}/frames/{index}.jpg\n  method: get\n  operationId: get_analysis_frame_v1_analyses__analysis_id__frames__index__jpg_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/analyses/{analysis_id}/media/{index}.jpg\n  method: get\n  operationId: get_retained_media_v1_analyses__analysis_id__media__index__jpg_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/analyses/{analysis_id}/thumbnail.jpg\n  method: get\n  operationId: get_analysis_thumbnail_v1_analyses__analysis_id__thumbnail_jpg_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/progress\n  method: get\n  operationId: get_progress_v1_progress_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credits/ledger\n  method: get\n  operationId: get_credit_ledger_v1_credits_ledger_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/analyses/{analysis_id}/takes\n  method: post\n  operationId: submit_take_v1_analyses__analysis_id__takes_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/config\n  method: get\n  operationId: get_public_config_v1_config_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/analyses/{analysis_id}/exercise\n  method: post\n  operationId: answer_exercise_v1_analyses__analysis_id__exercise_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/rzailabs-com/agentic-access/rzailabs-com-agentic-access.yml
summary_line: 18 operations · 7 acting
tags:
- Artificial Intelligence
- Consulting
- Automation
- Enterprise
- Workshops
---
