---
acting_count: 40
action_class_counts:
  acting: 40
  connected: 53
api_specs:
- filename: vapagent-com-a2a-protocol-api-openapi.yml
  format: yaml
  label: VAP AI A2A Protocol API
  slug: vapagent-com-a2a-protocol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vapagent-com/openapi/vapagent-com-a2a-protocol-api-openapi.yml
- filename: vapagent-com-agents-api-openapi.yml
  format: yaml
  label: VAP AI Agents API
  slug: vapagent-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vapagent-com/openapi/vapagent-com-agents-api-openapi.yml
- filename: vapagent-com-authentication-api-openapi.yml
  format: yaml
  label: VAP AI Authentication API
  slug: vapagent-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vapagent-com/openapi/vapagent-com-authentication-api-openapi.yml
- filename: vapagent-com-deposits-api-openapi.yml
  format: yaml
  label: VAP AI Deposits API
  slug: vapagent-com-deposits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vapagent-com/openapi/vapagent-com-deposits-api-openapi.yml
- filename: vapagent-com-files-api-openapi.yml
  format: yaml
  label: VAP AI Files API
  slug: vapagent-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vapagent-com/openapi/vapagent-com-files-api-openapi.yml
- filename: vapagent-com-nsfw-child-backend-api-openapi.yml
  format: yaml
  label: VAP AI NSFW Child Backend API
  slug: vapagent-com-nsfw-child-backend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vapagent-com/openapi/vapagent-com-nsfw-child-backend-api-openapi.yml
- filename: vapagent-com-operations-api-openapi.yml
  format: yaml
  label: VAP AI Operations API
  slug: vapagent-com-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vapagent-com/openapi/vapagent-com-operations-api-openapi.yml
- filename: vapagent-com-tasks-api-openapi.yml
  format: yaml
  label: VAP AI Tasks API
  slug: vapagent-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vapagent-com/openapi/vapagent-com-tasks-api-openapi.yml
- filename: vapagent-com-trial-api-openapi.yml
  format: yaml
  label: VAP AI Trial API
  slug: vapagent-com-trial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vapagent-com/openapi/vapagent-com-trial-api-openapi.yml
- filename: vapagent-com-vap-api-api-openapi.yml
  format: yaml
  label: VAP AI VAP API
  slug: vapagent-com-vap-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vapagent-com/openapi/vapagent-com-vap-api-api-openapi.yml
- filename: vapagent-com-vap-code-api-openapi.yml
  format: yaml
  label: VAP AI VAP Code API
  slug: vapagent-com-vap-code-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vapagent-com/openapi/vapagent-com-vap-code-api-openapi.yml
- filename: vapagent-com-vap-human-api-openapi.yml
  format: yaml
  label: VAP AI VAP Human API
  slug: vapagent-com-vap-human-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vapagent-com/openapi/vapagent-com-vap-human-api-openapi.yml
- filename: vapagent-com-vap-room-api-openapi.yml
  format: yaml
  label: VAP AI VAP Room API
  slug: vapagent-com-vap-room-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vapagent-com/openapi/vapagent-com-vap-room-api-openapi.yml
- filename: vapagent-com-vap-support-api-openapi.yml
  format: yaml
  label: VAP AI VAP Support API
  slug: vapagent-com-vap-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vapagent-com/openapi/vapagent-com-vap-support-api-openapi.yml
consequence_counts:
  physical: 8
  read: 53
  write: 32
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: VAP AI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /nsfw/checkout/sessions
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /nsfw/webhooks/payments/{provider}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v3/agents/me/deposit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v3/agents/me/payment-method
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v3/agents/transfer
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v3/deposits/init
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v3/deposits/{deposit_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /vap-human/checkout/sessions
operation_count: 93
overview: 'VAP AI exposes 93 API operations that an AI agent could call, of which 40 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 53 read, 32 write, and 8 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: VAP AI
provider_slug: vapagent-com
slug: vapagent-com-agentic-access
source_filename: vapagent-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/vapagent-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 93\n  by_action_class:\n    acting: 40\n    connected: 53\n  by_consequence:\n    write: 32\n    read: 53\n    physical: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /v3/tasks\n  method: post\n  operationId: create_task_v3_tasks_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/tasks\n  method: get\n  operationId: list_tasks_v3_tasks_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/tasks/{task_id}\n  method: get\n  operationId: get_task_v3_tasks__task_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/tasks/{task_id}\n  method: delete\n  operationId: cancel_task_v3_tasks__task_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/tasks/{task_id}/events\n  method: get\n  operationId: get_task_events_v3_tasks__task_id__events_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v3/tasks/stats/overview\n  method: get\n  operationId: get_stats_v3_tasks_stats_overview_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/agents\n  method: post\n  operationId: create_agent_v3_agents_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/agents/me\n  method: get\n  operationId: get_current_agent_v3_agents_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/agents/me/balance\n  method: get\n  operationId: get_balance_v3_agents_me_balance_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/agents/me/deposit\n  method: post\n  operationId: deposit_funds_v3_agents_me_deposit_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/agents/me/transactions\n  method: get\n  operationId: get_transactions_v3_agents_me_transactions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/agents/me/can-afford/{amount}\n  method: get\n  operationId: can_afford_v3_agents_me_can_afford__amount__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v3/agents/transfer\n  method: post\n  operationId: transfer_balance_v3_agents_transfer_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/agents/me/auto-topup\n  method: get\n  operationId: get_auto_topup_settings_v3_agents_me_auto_topup_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/agents/me/auto-topup\n  method: post\n  operationId: update_auto_topup_settings_v3_agents_me_auto_topup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/agents/me/payment-method\n  method: post\n  operationId: setup_payment_method_v3_agents_me_payment_method_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/agents/me/auto-topup/history\n  method: get\n  operationId: get_auto_topup_history_v3_agents_me_auto_topup_history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/agents/me/oauth\n  method: put\n  operationId: link_oauth_client_v3_agents_me_oauth_put\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/agents/me/oauth\n  method: delete\n  operationId: unlink_oauth_client_v3_agents_me_oauth_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/agents/me/oauth\n  method: get\n  operationId: get_oauth_status_v3_agents_me_oauth_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/agents/me/api-key\n  method: get\n  operationId: get_api_key_v3_agents_me_api_key_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/deposits/init\n  method: post\n  operationId: init_deposit_v3_deposits_init_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/deposits/{deposit_id}\n  method: get\n  operationId: get_deposit_v3_deposits__deposit_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/deposits/{deposit_id}\n  method: delete\n  operationId: cancel_deposit_v3_deposits__deposit_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/deposits\n  method: get\n  operationId: list_deposits_v3_deposits_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/files/{file_id}\n  method: get\n  operationId: get_file_v3_files__file_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/files/{file_id}\n  method: head\n  operationId: head_file_v3_files__file_id__head\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/execute\n  method: post\n  operationId: execute_preset_v3_execute_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/presets\n  method: get\n  operationId: list_presets_v3_presets_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/operations\n  method: get\n  operationId: list_available_operations_v3_operations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/operations\n  method: post\n  operationId: create_operation_v3_operations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/operations/{operation_id}\n  method: get\n  operationId: get_operation_v3_operations__operation_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/trial/generate\n  method: post\n  operationId: trial_generate_v3_trial_generate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/trial/status/{task_id}\n  method: get\n  operationId: trial_status_v3_trial_status__task_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v3/trial/remaining\n  method: get\n  operationId: trial_remaining_v3_trial_remaining_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent-card.json\n  method: get\n  operationId: get_agent_card_endpoint__well_known_agent_card_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent-card.json\n  method: options\n  operationId: agent_card_options__well_known_agent_card_json_options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /a2a\n  method: post\n  operationId: handle_a2a_rpc_a2a_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n     \
  \ max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /a2a\n  method: options\n  operationId: a2a_options_a2a_options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/google\n  method: get\n  operationId: google_login_auth_google_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/google/callback\n  method: get\n  operationId: google_callback_auth_google_callback_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/status\n  method: get\n  operationId: auth_status_auth_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/session\n  method: get\n  operationId: get_session_auth_session_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/session\n  method: delete\n  operationId: logout_auth_session_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/session/refresh\n  method: post\n  operationId: refresh_session_auth_session_refresh_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /nsfw/auth/google/start\n  method: post\n  operationId: start_google_auth_nsfw_auth_google_start_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /nsfw/auth/google-native\n  method: post\n  operationId: google_native_auth_nsfw_auth_google_native_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /nsfw/auth/google/callback\n  method: get\n  operationId: google_callback_nsfw_auth_google_callback_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /nsfw/session\n  method: get\n  operationId: get_session_nsfw_session_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /nsfw/session\n  method: delete\n  operationId: delete_session_nsfw_session_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /nsfw/me/access\n  method: get\n  operationId: get_access_nsfw_me_access_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /nsfw/me/orders\n  method: get\n  operationId: list_orders_nsfw_me_orders_get\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /nsfw/me/delete\n  method: post\n  operationId: delete_account_nsfw_me_delete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /nsfw/checkout/sessions\n  method: post\n  operationId: create_checkout_session_nsfw_checkout_sessions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /nsfw/checkout/sessions/{order_id}\n\
  \  method: get\n  operationId: get_checkout_session_nsfw_checkout_sessions__order_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /nsfw/mobile-billing/claim\n  method: post\n  operationId: claim_mobile_billing_nsfw_mobile_billing_claim_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /nsfw/mobile-billing/restore\n  method: post\n  operationId: restore_mobile_billing_nsfw_mobile_billing_restore_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n   \
  \   - high-value\n    audit: required\n- path: /nsfw/webhooks/payments/{provider}\n  method: post\n  operationId: payment_webhook_nsfw_webhooks_payments__provider__post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /nsfw/generations\n  method: post\n  operationId: create_generation_nsfw_generations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /nsfw/generations/{generation_id}\n  method: get\n  operationId: get_generation_nsfw_generations__generation_id__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vap-human/auth/google/start\n  method: post\n  operationId: start_google_auth_vap_human_auth_google_start_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vap-human/auth/google/callback\n  method: get\n  operationId: google_callback_vap_human_auth_google_callback_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vap-human/session\n  method: get\n  operationId: get_session_vap_human_session_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /vap-human/session\n  method: delete\n  operationId: delete_session_vap_human_session_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vap-human/me/access\n  method: get\n  operationId: get_access_vap_human_me_access_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vap-human/me/api-key\n  method: get\n  operationId: get_api_key_vap_human_me_api_key_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vap-human/me/api-key\n  method: post\n  operationId: rotate_api_key_vap_human_me_api_key_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vap-human/me/code-access\n  method: get\n  operationId: get_code_access_vap_human_me_code_access_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vap-human/media/download\n  method: get\n  operationId: download_room_media_vap_human_media_download_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vap-human/generations\n  method: post\n  operationId: create_generation_vap_human_generations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vap-human/generations\n  method: get\n  operationId: list_generations_vap_human_generations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vap-human/generations/{task_id}\n  method: get\n  operationId: get_generation_vap_human_generations__task_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vap-human/checkout/sessions\n  method: post\n  operationId: create_checkout_session_vap_human_checkout_sessions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n\
  \      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /vap-human/checkout/sessions/{deposit_id}\n  method: get\n  operationId: get_checkout_session_vap_human_checkout_sessions__deposit_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/generations\n  method: post\n  operationId: create_generation_api_v1_generations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/generations\n  method: get\n  operationId: list_generations_api_v1_generations_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/operations\n  method: post\n  operationId: create_operation_api_v1_operations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/operations/{operation_id}\n  method: get\n  operationId: get_operation_api_v1_operations__operation_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/generations/{task_id}\n  method: get\n  operationId: get_generation_api_v1_generations__task_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/models\n  method: get\n  operationId: list_code_models_v1_models_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/models/{model_id}\n  method: get\n  operationId: get_code_model_v1_models__model_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chat/completions\n  method: post\n  operationId: create_chat_completion_v1_chat_completions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/responses\n  method: post\n  operationId: create_response_v1_responses_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/support\n  method: post\n  operationId: support_turn_v1_support_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chat\n  method: post\n  operationId: chat_v1_chat_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chat\n  method: options\n  operationId: chat_options_v1_chat_options\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/profile/context\n  method: get\n  operationId: profile_context_v1_profile_context_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/room-events\n  method: post\n  operationId: room_events_v1_room_events_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/room-sessions\n  method: get\n  operationId: list_room_sessions_v1_room_sessions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/room-sessions/{chat_id}\n  method: get\n  operationId: get_room_session_v1_room_sessions__chat_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/room-sessions/{chat_id}\n  method: put\n  operationId: put_room_session_v1_room_sessions__chat_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/speech\n  method: post\n  operationId: create_speech_v1_speech_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/speech/{prediction_id}\n  method: get\n  operationId: get_speech_v1_speech__prediction_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/vapagent-com/agentic-access/vapagent-com-agentic-access.yml
summary_line: 93 operations · 40 acting
tags:
- Artificial Intelligence
- Platform
- Media Generation
- Code Generation
- Developer Tools
---
