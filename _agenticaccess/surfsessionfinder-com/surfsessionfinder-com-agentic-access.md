---
acting_count: 18
action_class_counts:
  acting: 18
  connected: 15
api_specs:
- filename: surfsessionfinder-com-admin-api-openapi.yml
  format: yaml
  label: Surf Session Finder Admin API
  slug: surfsessionfinder-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surfsessionfinder-com/openapi/surfsessionfinder-com-admin-api-openapi.yml
- filename: surfsessionfinder-com-cron-api-openapi.yml
  format: yaml
  label: Surf Session Finder Cron API
  slug: surfsessionfinder-com-cron-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surfsessionfinder-com/openapi/surfsessionfinder-com-cron-api-openapi.yml
- filename: surfsessionfinder-com-health-api-openapi.yml
  format: yaml
  label: Surf Session Finder Health API
  slug: surfsessionfinder-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surfsessionfinder-com/openapi/surfsessionfinder-com-health-api-openapi.yml
- filename: surfsessionfinder-com-srf-session-finder-api-api-openapi.yml
  format: yaml
  label: Surf Session Finder SRF Session Finder API
  slug: surfsessionfinder-com-srf-session-finder-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surfsessionfinder-com/openapi/surfsessionfinder-com-srf-session-finder-api-api-openapi.yml
- filename: surfsessionfinder-com-user-api-openapi.yml
  format: yaml
  label: Surf Session Finder User API
  slug: surfsessionfinder-com-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surfsessionfinder-com/openapi/surfsessionfinder-com-user-api-openapi.yml
consequence_counts:
  physical: 4
  read: 15
  write: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Surf Session Finder Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/admin/send-notifications
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/send-test-push
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/send-verification-code
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /cron/send-notifications
operation_count: 33
overview: 'Surf Session Finder exposes 33 API operations that an AI agent could call, of which 18 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read, 14 write, and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Surf Session Finder
provider_slug: surfsessionfinder-com
slug: surfsessionfinder-com-agentic-access
source_filename: surfsessionfinder-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/surfsessionfinder-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 33\n  by_action_class:\n    acting: 18\n    connected: 15\n  by_consequence:\n    physical: 4\n    read: 15\n    write: 14\n  human_in_the_loop_required: 0\noperations:\n- path: /api/send-verification-code\n  method: post\n  operationId: send_verification_code_api_send_verification_code_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n  \
  \  audit: required\n- path: /api/session-levels\n  method: get\n  operationId: get_session_levels_api_session_levels_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/sessions\n  method: get\n  operationId: get_sessions_api_sessions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/sessions/filter\n  method: post\n  operationId: get_sessions_filtered_api_sessions_filter_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/preferences/add\n  method: post\n  operationId: create_user_preference_api_preferences_add_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/preferences/get/{guid}\n  method: post\n  operationId: get_user_preference_by_guid_api_preferences_get__guid__post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/preferences/delete/{guid}\n  method: delete\n  operationId: delete_preference_by_guid_api_preferences_delete__guid__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/preference\n  method: post\n  operationId:\
  \ handle_preference_action_api_preference_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/send-test-push\n  method: post\n  operationId: send_test_push_api_send_test_push_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/pools\n  method: get\n  operationId: get_all_pools_api_admin_pools_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/admin/generate-verification-code/{email}\n  method: post\n  operationId: generate_verification_code_for_admin_api_admin_generate_verification_code__email__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/session-levels\n  method: get\n  operationId: get_all_session_levels_api_admin_session_levels_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/session-levels\n  method: post\n  operationId: create_session_level_api_admin_session_levels_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/session-levels/{level_name}\n  method: put\n  operationId: update_session_level_api_admin_session_levels__level_name__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/session-levels/{level_name}\n  method: delete\n  operationId: delete_session_level_api_admin_session_levels__level_name__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/notifications\n  method: get\n  operationId: get_recent_notifications_api_admin_notifications_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/scrape-sessions\n  method: post\n  operationId: scrape_sessions_for_cron_api_admin_scrape_sessions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/send-notifications\n  method: post\n  operationId: send_notifications_for_cron_api_admin_send_notifications_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/admin/run-full-schedule\n  method: post\n  operationId: run_full_schedule_for_cron_api_admin_run_full_schedule_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/preferences\n  method: get\n  operationId: get_all_user_preferences_api_admin_preferences_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/preferences/{preference_id}\n  method: delete\n  operationId: delete_user_preference_api_admin_preferences__preference_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/sessions\n  method: get\n  operationId: get_sessions_api_admin_sessions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/users\n  method: get\n  operationId: get_all_users_api_admin_users_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/notifications/{notification_id}/resend\n  method: post\n  operationId: resend_notification_api_admin_notifications__notification_id__resend_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/admin/login\n  method: post\n  operationId: admin_login_api_admin_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/statistics\n  method: get\n  operationId: get_statistics_api_admin_statistics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/stats\n  method: get\n  operationId: get_enhanced_stats_api_admin_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/cf-d1-mirror\n  method: get\n  operationId: cf_mirror_api_admin_cf_d1_mirror_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_check_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: root__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cron/scrape-sessions\n  method: post\n  operationId: trigger_scrape_sessions_cron_scrape_sessions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cron/send-notifications\n  method: post\n  operationId: trigger_send_notifications_cron_send_notifications_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cron/status\n  method: get\n  operationId: cron_status_cron_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/surfsessionfinder-com/agentic-access/surfsessionfinder-com-agentic-access.yml
summary_line: 33 operations · 18 acting
tags:
- Surf Parks
- Session Alerts
- Wave Pools
---
