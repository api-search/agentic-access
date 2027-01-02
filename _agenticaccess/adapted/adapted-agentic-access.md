---
acting_count: 27
action_class_counts:
  acting: 27
  connected: 17
api_specs:
- filename: adapted-adapted-api-api-openapi.yml
  format: yaml
  label: Adapted Adapted API
  slug: adapted-adapted-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adapted/openapi/adapted-adapted-api-api-openapi.yml
- filename: adapted-chat-api-openapi.yml
  format: yaml
  label: Adapted Chat API
  slug: adapted-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adapted/openapi/adapted-chat-api-openapi.yml
- filename: adapted-concierge-api-openapi.yml
  format: yaml
  label: Adapted Concierge API
  slug: adapted-concierge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adapted/openapi/adapted-concierge-api-openapi.yml
- filename: adapted-exercises-api-openapi.yml
  format: yaml
  label: Adapted Exercises API
  slug: adapted-exercises-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adapted/openapi/adapted-exercises-api-openapi.yml
- filename: adapted-health-api-openapi.yml
  format: yaml
  label: Adapted Health API
  slug: adapted-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adapted/openapi/adapted-health-api-openapi.yml
- filename: adapted-integrations-api-openapi.yml
  format: yaml
  label: Adapted Integrations API
  slug: adapted-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adapted/openapi/adapted-integrations-api-openapi.yml
- filename: adapted-jobs-api-openapi.yml
  format: yaml
  label: Adapted Jobs API
  slug: adapted-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adapted/openapi/adapted-jobs-api-openapi.yml
- filename: adapted-profiles-api-openapi.yml
  format: yaml
  label: Adapted Profiles API
  slug: adapted-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adapted/openapi/adapted-profiles-api-openapi.yml
- filename: adapted-programs-api-openapi.yml
  format: yaml
  label: Adapted Programs API
  slug: adapted-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adapted/openapi/adapted-programs-api-openapi.yml
- filename: adapted-sessions-api-openapi.yml
  format: yaml
  label: Adapted Sessions API
  slug: adapted-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adapted/openapi/adapted-sessions-api-openapi.yml
- filename: adapted-webhooks-api-openapi.yml
  format: yaml
  label: Adapted Webhooks API
  slug: adapted-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adapted/openapi/adapted-webhooks-api-openapi.yml
- filename: adapted-check-ins-api-openapi.yml
  format: yaml
  label: Adapted Check Ins API
  slug: adapted-check-ins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adapted/openapi/adapted-check-ins-api-openapi.yml
consequence_counts:
  physical: 1
  read: 17
  write: 26
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Adapted Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0/chat/stream
operation_count: 44
overview: 'Adapted exposes 44 API operations that an AI agent could call, of which 27 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read, 26 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Adapted
provider_slug: adapted
slug: adapted-agentic-access
source_filename: adapted-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: generated\nsource: openapi/adapted-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 44\n  by_action_class:\n    connected: 17\n    acting: 27\n  by_consequence:\n    read: 17\n    physical: 1\n    write: 26\n  human_in_the_loop_required: 0\noperations:\n- path: /v0/chat\n  method: get\n  operationId: get_messages_v0_chat_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/chat/stream\n  method: post\n  operationId: send_message_stream_v0_chat_stream_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n     \
  \ max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/checkins\n  method: post\n  operationId: create_checkin_v0_checkins_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/checkins\n  method: get\n  operationId: list_completed_checkins_v0_checkins_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/checkins/current\n  method: get\n  operationId: get_current_checkin_v0_checkins_current_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/checkins/{checkin_id}/submit\n  method: post\n  operationId: submit_checkin_v0_checkins__checkin_id__submit_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/concierge/next-question-v2\n  method: post\n  operationId: get_next_question_v2_v0_concierge_next_question_v2_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/concierge/generate-summary\n  method: post\n  operationId: generate_summary_v0_concierge_generate_summary_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n \
  \   escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/exercises\n  method: get\n  operationId: get_exercises_v0_exercises_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/exercises/alternatives\n  method: post\n  operationId: get_exercise_alternatives_v0_exercises_alternatives_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/exercises/excluded\n  method: get\n  operationId: get_excluded_exercises_v0_exercises_excluded_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/jobs/{job_id}\n  method: get\n  operationId: get_job_v0_jobs__job_id__get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/jobs\n  method: get\n  operationId: get_jobs_v0_jobs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/profiles/me\n  method: get\n  operationId: get_my_profile_v0_profiles_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/profiles/me\n  method: patch\n  operationId: update_my_profile_v0_profiles_me_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/profiles/me/initial-assessment\n  method:\
  \ put\n  operationId: seed_initial_assessment_v0_profiles_me_initial_assessment_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/programs/plan\n  method: post\n  operationId: plan_program_v0_programs_plan_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/programs/from-plan\n  method: post\n  operationId: create_program_from_plan_v0_programs_from_plan_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/programs\n  method: get\n  operationId: get_programs_v0_programs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/programs\n  method: post\n  operationId: generate_program_v0_programs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/programs/{program_id}\n  method: get\n  operationId: get_program_v0_programs__program_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/programs/{program_id}\n  method:\
  \ patch\n  operationId: update_program_v0_programs__program_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/programs/async\n  method: post\n  operationId: generate_program_async_v0_programs_async_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/programs/{program_id}/sessions\n  method: post\n  operationId: generate_next_session_v0_programs__program_id__sessions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n     \
  \ max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/sessions/on-demand\n  method: post\n  operationId: create_on_demand_session_v0_sessions_on_demand_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/sessions\n  method: get\n  operationId: get_sessions_v0_sessions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/sessions/{session_id}\n  method: get\n  operationId: get_session_v0_sessions__session_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v0/sessions/{session_id}/start\n  method: patch\n  operationId: start_session_v0_sessions__session_id__start_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/sessions/{session_id}/cancel\n  method: patch\n  operationId: cancel_session_v0_sessions__session_id__cancel_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/sessions/{session_id}/complete\n  method: patch\n  operationId: complete_session_v0_sessions__session_id__complete_patch\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/sessions/{session_id}/exercise/{exercise_id}/complete\n  method: patch\n  operationId: complete_exercise_v0_sessions__session_id__exercise__exercise_id__complete_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/sessions/{session_id}/exercise/{exercise_id}/skip\n  method: patch\n  operationId: skip_exercise_v0_sessions__session_id__exercise__exercise_id__skip_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/sessions/{session_id}/exercise/{exercise_id}/remove\n  method: patch\n  operationId: remove_exercise_v0_sessions__session_id__exercise__exercise_id__remove_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/sessions/{session_id}/exercise/{exercise_id}/exclude\n  method: patch\n  operationId: exclude_exercise_v0_sessions__session_id__exercise__exercise_id__exclude_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n \
  \     - high-value\n    audit: required\n- path: /v0/sessions/{session_id}/exercise/{exercise_id}/exclude\n  method: delete\n  operationId: include_exercise_v0_sessions__session_id__exercise__exercise_id__exclude_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/sessions/{session_id}/exercise/{exercise_id}/swap\n  method: patch\n  operationId: swap_exercise_v0_sessions__session_id__exercise__exercise_id__swap_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/sessions/{session_id}/adjust\n  method: post\n\
  \  operationId: adjust_session_v0_sessions__session_id__adjust_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/sessions/{session_id}/regenerate\n  method: post\n  operationId: regenerate_session_v0_sessions__session_id__regenerate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/integrations/strava/status\n  method: get\n  operationId: strava_status_v0_integrations_strava_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v0/integrations/strava/disconnect\n  method: delete\n  operationId: disconnect_strava_v0_integrations_strava_disconnect_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/integrations/strava/connect\n  method: post\n  operationId: connect_strava_v0_integrations_strava_connect_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/superwall\n  method: post\n  operationId: superwall_webhook_webhooks_superwall_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /\n  method: get\n  operationId: root__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_check_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/adapted/agentic-access/adapted-agentic-access.yml
summary_line: 44 operations · 27 acting
tags:
- Company
- Health
- Fitness
- Mobility
- Prehab
---
