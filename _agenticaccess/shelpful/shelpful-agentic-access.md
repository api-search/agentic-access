---
acting_count: 39
action_class_counts:
  acting: 39
  connected: 20
api_specs:
- filename: shelpful-accounts-api-openapi.yml
  format: yaml
  label: Shelpful Accounts API
  slug: shelpful-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelpful/openapi/shelpful-accounts-api-openapi.yml
- filename: shelpful-buckets-api-openapi.yml
  format: yaml
  label: Shelpful Buckets API
  slug: shelpful-buckets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelpful/openapi/shelpful-buckets-api-openapi.yml
- filename: shelpful-completions-api-openapi.yml
  format: yaml
  label: Shelpful Completions API
  slug: shelpful-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelpful/openapi/shelpful-completions-api-openapi.yml
- filename: shelpful-funnel-event-api-openapi.yml
  format: yaml
  label: Shelpful Funnel Event API
  slug: shelpful-funnel-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelpful/openapi/shelpful-funnel-event-api-openapi.yml
- filename: shelpful-health-api-openapi.yml
  format: yaml
  label: Shelpful Health API
  slug: shelpful-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelpful/openapi/shelpful-health-api-openapi.yml
- filename: shelpful-location-triggers-api-openapi.yml
  format: yaml
  label: Shelpful Location Triggers API
  slug: shelpful-location-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelpful/openapi/shelpful-location-triggers-api-openapi.yml
- filename: shelpful-messages-api-openapi.yml
  format: yaml
  label: Shelpful Messages API
  slug: shelpful-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelpful/openapi/shelpful-messages-api-openapi.yml
- filename: shelpful-notifications-api-openapi.yml
  format: yaml
  label: Shelpful Notifications API
  slug: shelpful-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelpful/openapi/shelpful-notifications-api-openapi.yml
- filename: shelpful-onboarding-api-openapi.yml
  format: yaml
  label: Shelpful Onboarding API
  slug: shelpful-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelpful/openapi/shelpful-onboarding-api-openapi.yml
- filename: shelpful-organization-api-openapi.yml
  format: yaml
  label: Shelpful Organization API
  slug: shelpful-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelpful/openapi/shelpful-organization-api-openapi.yml
- filename: shelpful-revenuecat-api-openapi.yml
  format: yaml
  label: Shelpful Revenue Cat API
  slug: shelpful-revenuecat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelpful/openapi/shelpful-revenuecat-api-openapi.yml
- filename: shelpful-shortcuts-api-openapi.yml
  format: yaml
  label: Shelpful Shortcuts API
  slug: shelpful-shortcuts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelpful/openapi/shelpful-shortcuts-api-openapi.yml
- filename: shelpful-smart-tag-triggers-api-openapi.yml
  format: yaml
  label: Shelpful Smart Tag Triggers API
  slug: shelpful-smart-tag-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelpful/openapi/shelpful-smart-tag-triggers-api-openapi.yml
- filename: shelpful-user-profile-api-openapi.yml
  format: yaml
  label: Shelpful User Profile API
  slug: shelpful-user-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelpful/openapi/shelpful-user-profile-api-openapi.yml
- filename: shelpful-user-settings-api-openapi.yml
  format: yaml
  label: Shelpful User Settings API
  slug: shelpful-user-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelpful/openapi/shelpful-user-settings-api-openapi.yml
- filename: shelpful-well-known-api-openapi.yml
  format: yaml
  label: Shelpful .well Known API
  slug: shelpful-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelpful/openapi/shelpful-well-known-api-openapi.yml
- filename: shelpful-to-dos-api-openapi.yml
  format: yaml
  label: Shelpful To Dos API
  slug: shelpful-to-dos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shelpful/openapi/shelpful-to-dos-api-openapi.yml
consequence_counts:
  physical: 2
  read: 20
  safety-critical: 4
  write: 33
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 4
kind: agentic-access
layout: agentic-access
method: generated
name: Shelpful Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/onboarding/
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /api/v1/organize/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/todos/reset_order
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/todos/{todo_id}/mega-remind/disable
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /api/v1/buckets/custom_order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/todos/custom_order
operation_count: 59
overview: 'Shelpful exposes 59 API operations that an AI agent could call, of which 39 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read, 33 write, 2 physical, and 4 safety-critical.


  4 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Shelpful
provider_slug: shelpful
slug: shelpful-agentic-access
source_filename: shelpful-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: generated\nsource: openapi/shelpful-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 59\n  by_action_class:\n    connected: 20\n    acting: 39\n  by_consequence:\n    read: 20\n    write: 33\n    physical: 2\n    safety-critical: 4\n  human_in_the_loop_required: 4\noperations:\n- path: /api/v1/health/\n  method: get\n  operationId: health_check_api_v1_health__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/todos/today\n  method: get\n  operationId: list_todos_for_today_api_v1_todos_today_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/todos/completed\n  method: get\n  operationId: list_completed_todos_api_v1_todos_completed_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/todos/\n  method: post\n  operationId: create_todo_route_api_v1_todos__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/todos/{todo_id}\n  method: get\n  operationId: get_todo_api_v1_todos__todo_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/todos/{todo_id}\n  method: put\n  operationId: update_todo_api_v1_todos__todo_id__put\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/todos/{todo_id}\n  method: delete\n  operationId: delete_todo_api_v1_todos__todo_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/todos/custom_order\n  method: post\n  operationId: update_custom_sort_order_api_v1_todos_custom_order_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/todos/batch_update\n  method: patch\n  operationId: batch_update_todos_api_v1_todos_batch_update_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/todos/reset_order\n  method: post\n  operationId: reset_custom_sort_order_api_v1_todos_reset_order_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/todos/{todo_id}/mega-remind/enable\n\
  \  method: post\n  operationId: enable_mega_remind_api_v1_todos__todo_id__mega_remind_enable_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/todos/{todo_id}/mega-remind/disable\n  method: post\n  operationId: disable_mega_remind_api_v1_todos__todo_id__mega_remind_disable_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/completions/{todo_id}\n  method: post\n  operationId: create_completion_api_v1_completions__todo_id__post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/completions/{todo_id}\n  method: delete\n  operationId: delete_latest_completion_api_v1_completions__todo_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/messages/\n  method: get\n  operationId: list_messages_api_v1_messages__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/messages/\n  method: post\n  operationId: create_new_message_api_v1_messages__post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/messages/{message_id}/audio-url\n  method: get\n  operationId: get_message_audio_url_api_v1_messages__message_id__audio_url_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/messages/{message_id}/image-url\n  method: get\n  operationId: get_message_image_url_api_v1_messages__message_id__image_url_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/messages/{message_id}\n  method: get\n  operationId: get_message_api_v1_messages__message_id__get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/messages/{message_id}\n  method: put\n  operationId: add_quick_reply_api_v1_messages__message_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/messages/voice\n  method: post\n  operationId: voice_message_endpoint_api_v1_messages_voice_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/messages/image\n  method: post\n  operationId: image_message_endpoint_api_v1_messages_image_post\n \
  \ x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/notifications/tokens/\n  method: post\n  operationId: store_notification_token_api_v1_notifications_tokens__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/notifications/tokens\n  method: delete\n  operationId: delete_my_token_api_v1_notifications_tokens_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/user-settings/\n  method: get\n  operationId: read_user_settings_api_v1_user_settings__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/user-settings/\n  method: patch\n  operationId: update_settings_api_v1_user_settings__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/accounts/init_or_check_user\n  method: post\n  operationId: init_or_check_user_api_v1_accounts_init_or_check_user_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/accounts/\n  method: delete\n  operationId: burn_it_down_api_v1_accounts__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/accounts/hard_delete\n  method: delete\n  operationId: hard_delete_api_v1_accounts_hard_delete_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/user-profile/\n  method: get\n  operationId: read_user_profile_api_v1_user_profile__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/user-profile/\n  method: patch\n  operationId: update_profile_api_v1_user_profile__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/onboarding/complete\n  method: post\n  operationId: complete_onboarding_api_v1_onboarding_complete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/onboarding/\n  method: delete\n  operationId: reset_onboarding_api_v1_onboarding__delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/revenuecat/webhook\n  method: post\n  operationId: revenuecat_webhook_api_v1_revenuecat_webhook_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/revenuecat/subscription-status/{user_id}\n  method: get\n  operationId: get_subscription_status_api_v1_revenuecat_subscription_status__user_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/funnel-event/\n  method: get\n  operationId: get_funnel_events_api_v1_funnel_event__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/funnel-event/\n  method: post\n  operationId: track_funnel_event_api_v1_funnel_event__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/shortcuts/super-chat\n  method: post\n  operationId: super_chat_endpoint_api_v1_shortcuts_super_chat_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/location-triggers/\n  method: get\n  operationId: get_location_triggers_api_v1_location_triggers__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/location-triggers/\n  method: post\n  operationId: post_location_trigger_api_v1_location_triggers__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/location-triggers/place-search\n  method: get\n  operationId: get_location_place_search_api_v1_location_triggers_place_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v1/location-triggers/place-autocomplete\n  method: get\n  operationId: get_location_place_autocomplete_api_v1_location_triggers_place_autocomplete_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/location-triggers/place-details\n  method: get\n  operationId: get_location_place_details_route_api_v1_location_triggers_place_details_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/location-triggers/{automation_id}\n  method: patch\n  operationId: patch_location_trigger_api_v1_location_triggers__automation_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /api/v1/location-triggers/{automation_id}\n  method: delete\n  operationId: remove_location_trigger_api_v1_location_triggers__automation_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/location-triggers/events\n  method: post\n  operationId: post_location_trigger_event_api_v1_location_triggers_events_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/smart-tag-triggers/\n  method: get\n  operationId: get_smart_tag_triggers_api_v1_smart_tag_triggers__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/smart-tag-triggers/\n  method: post\n  operationId: post_smart_tag_trigger_api_v1_smart_tag_triggers__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/smart-tag-triggers/{automation_id}\n  method: patch\n  operationId: patch_smart_tag_trigger_api_v1_smart_tag_triggers__automation_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/smart-tag-triggers/{automation_id}\n\
  \  method: delete\n  operationId: remove_smart_tag_trigger_api_v1_smart_tag_triggers__automation_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/smart-tag-triggers/events\n  method: post\n  operationId: post_smart_tag_trigger_event_api_v1_smart_tag_triggers_events_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/organization-types/\n  method: get\n  operationId: get_organization_types_api_v1_organization_types__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/organize/\n  method: post\n  operationId: propose_organization_api_v1_organize__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/organize/commit\n  method: put\n  operationId: commit_organization_api_v1_organize_commit_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/organize/reset\n  method: put\n  operationId: reset_organization_api_v1_organize_reset_put\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/buckets/\n  method: get\n  operationId: get_user_buckets_api_v1_buckets__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/buckets/custom_order\n  method: patch\n  operationId: update_bucket_order_api_v1_buckets_custom_order_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/buckets/{bucket_id}\n\
  \  method: patch\n  operationId: update_bucket_api_v1_buckets__bucket_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/oauth-protected-resource/mcp\n  method: get\n  operationId: mcp_protected_resource_metadata__well_known_oauth_protected_resource_mcp_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/shelpful/agentic-access/shelpful-agentic-access.yml
summary_line: 59 operations · 39 acting · 4 human-in-the-loop
tags:
- AI Task Manager
- NFC Stickers
- Automation
- ADHD Support
---
