---
acting_count: 20
action_class_counts:
  acting: 20
  connected: 15
api_specs:
- filename: shortimize-com-account-management-api-openapi.yml
  format: yaml
  label: Shortimize Account Management API
  slug: shortimize-com-account-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortimize-com/openapi/shortimize-com-account-management-api-openapi.yml
- filename: shortimize-com-authentication-api-openapi.yml
  format: yaml
  label: Shortimize Authentication API
  slug: shortimize-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortimize-com/openapi/shortimize-com-authentication-api-openapi.yml
- filename: shortimize-com-collection-management-api-openapi.yml
  format: yaml
  label: Shortimize Collection Management API
  slug: shortimize-com-collection-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortimize-com/openapi/shortimize-com-collection-management-api-openapi.yml
- filename: shortimize-com-data-operations-api-openapi.yml
  format: yaml
  label: Shortimize Data Operations API
  slug: shortimize-com-data-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortimize-com/openapi/shortimize-com-data-operations-api-openapi.yml
- filename: shortimize-com-integration-api-openapi.yml
  format: yaml
  label: Shortimize Integration API
  slug: shortimize-com-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortimize-com/openapi/shortimize-com-integration-api-openapi.yml
- filename: shortimize-com-organisation-management-api-openapi.yml
  format: yaml
  label: Shortimize Organisation Management API
  slug: shortimize-com-organisation-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortimize-com/openapi/shortimize-com-organisation-management-api-openapi.yml
- filename: shortimize-com-statistics-api-openapi.yml
  format: yaml
  label: Shortimize Statistics API
  slug: shortimize-com-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortimize-com/openapi/shortimize-com-statistics-api-openapi.yml
- filename: shortimize-com-video-management-api-openapi.yml
  format: yaml
  label: Shortimize Video Management API
  slug: shortimize-com-video-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortimize-com/openapi/shortimize-com-video-management-api-openapi.yml
consequence_counts:
  read: 15
  safety-critical: 6
  write: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 6
kind: agentic-access
layout: agentic-access
method: generated
name: Shortimize Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /accounts
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /accounts/bulk
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /accounts/{account_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /videos
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /videos/bulk
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /videos/{ad_id}
operation_count: 35
overview: 'Shortimize exposes 35 API operations that an AI agent could call, of which 20 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read, 14 write, and 6 safety-critical.


  6 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Shortimize
provider_slug: shortimize-com
slug: shortimize-com-agentic-access
source_filename: shortimize-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/shortimize-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 35\n  by_action_class:\n    connected: 15\n    acting: 20\n  by_consequence:\n    read: 15\n    write: 14\n    safety-critical: 6\n  human_in_the_loop_required: 6\noperations:\n- path: /accounts\n  method: get\n  operationId: get_all_accounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts\n  method: post\n  operationId: track_account\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts\n  method: delete\n  operationId: stop_tracking_account\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /accounts/bulk\n  method: post\n  operationId: bulk_track_accounts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/bulk\n  method: delete\n  operationId: bulk_stop_tracking_accounts\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /videos\n  method: get\n  operationId: get_all_videos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos\n  method: post\n  operationId: track_video\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos\n  method: delete\n  operationId: stop_tracking_video\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /videos/bulk\n  method: post\n  operationId: bulk_track_videos\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/bulk\n  method: delete\n  operationId: bulk_stop_tracking_videos\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /authenticate\n  method: get\n  operationId: authenticate\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organisation/history\n  method: get\n  operationId: get_organisation_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/{ad_id}\n  method: get\n  operationId: get_video\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/{ad_id}\n  method: delete\n  operationId: stop_tracking_video_by_id\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /videos/{ad_id}/history\n\
  \  method: get\n  operationId: get_video_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{account_id}/history\n  method: get\n  operationId: get_account_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{account_id}\n  method: get\n  operationId: get_account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{account_id}\n  method: delete\n  operationId: stop_tracking_account_by_id\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n\
  \      human-in-the-loop: required\n    audit: required\n- path: /accounts/{account_id}/videos\n  method: get\n  operationId: get_videos_linked_to_account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /total/videos\n  method: get\n  operationId: total_videos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /total/accounts\n  method: get\n  operationId: total_accounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /refresh/accounts/\n  method: post\n  operationId: refresh_account_data\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /refresh/videos/\n  method: post\n  operationId: refresh_video_data\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /collections\n  method: get\n  operationId: get_all_collections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collections\n  method: post\n  operationId: create_collection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /collections/{collection_id}\n  method: get\n  operationId: get_collection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collections/{collection_id}\n  method: patch\n  operationId: update_collection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /collections/{collection_id}\n  method: delete\n  operationId: delete_collection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /collections/{collection_id}/videos\n\
  \  method: get\n  operationId: get_collection_videos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collections/{collection_id}/videos\n  method: post\n  operationId: add_videos_to_collection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /collections/{collection_id}/videos\n  method: delete\n  operationId: remove_videos_from_collection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /collections/{collection_id}/accounts\n\
  \  method: get\n  operationId: get_collection_accounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /collections/{collection_id}/accounts\n  method: post\n  operationId: add_accounts_to_collection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /collections/{collection_id}/accounts\n  method: delete\n  operationId: remove_accounts_from_collection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: post\n\
  \  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/shortimize-com/agentic-access/shortimize-com-agentic-access.yml
summary_line: 35 operations · 20 acting · 6 human-in-the-loop
tags:
- Video Analytics
- Marketing
- Social Media
- Software-as-a-Service
- Dashboards
---
