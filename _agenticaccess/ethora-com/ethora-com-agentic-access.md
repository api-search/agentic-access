---
acting_count: 148
action_class_counts:
  acting: 148
  connected: 73
api_specs:
- filename: ethora-com-agents-api-openapi.yml
  format: yaml
  label: Ethora Agents API
  slug: ethora-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ethora-com/openapi/ethora-com-agents-api-openapi.yml
- filename: ethora-com-ai-widget-api-openapi.yml
  format: yaml
  label: Ethora AI Widget API
  slug: ethora-com-ai-widget-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ethora-com/openapi/ethora-com-ai-widget-api-openapi.yml
- filename: ethora-com-apps-api-openapi.yml
  format: yaml
  label: Ethora Apps API
  slug: ethora-com-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ethora-com/openapi/ethora-com-apps-api-openapi.yml
- filename: ethora-com-auth-api-openapi.yml
  format: yaml
  label: Ethora Auth API
  slug: ethora-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ethora-com/openapi/ethora-com-auth-api-openapi.yml
- filename: ethora-com-chats-api-openapi.yml
  format: yaml
  label: Ethora Chats API
  slug: ethora-com-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ethora-com/openapi/ethora-com-chats-api-openapi.yml
- filename: ethora-com-files-api-openapi.yml
  format: yaml
  label: Ethora Files API
  slug: ethora-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ethora-com/openapi/ethora-com-files-api-openapi.yml
- filename: ethora-com-push-api-openapi.yml
  format: yaml
  label: Ethora Push API
  slug: ethora-com-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ethora-com/openapi/ethora-com-push-api-openapi.yml
- filename: ethora-com-sharelinks-api-openapi.yml
  format: yaml
  label: Ethora Sharelinks API
  slug: ethora-com-sharelinks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ethora-com/openapi/ethora-com-sharelinks-api-openapi.yml
- filename: ethora-com-users-api-openapi.yml
  format: yaml
  label: Ethora Users API
  slug: ethora-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ethora-com/openapi/ethora-com-users-api-openapi.yml
consequence_counts:
  physical: 8
  read: 73
  safety-critical: 8
  write: 132
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 8
kind: agentic-access
layout: agentic-access
method: generated
name: Ethora Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /v1/push/platform/{appId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/users/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/users/reset-passwords-with-app-id/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v2/apps/{appId}/tokens/{tokenId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v2/apps/{appId}/tokens/{tokenId}/rotate
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v2/apps/{appId}/users/{userId}/access
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v2/apps/{appId}/users/{userId}/mfa
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v2/users/me/mfa/totp
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/push/project/{appId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/push/user/{appId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/users/payments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/agents/{idOrAddress}/flow-submissions/push
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/agents/{idOrAddress}/flow-webhook/test
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/apps/{appId}/provision
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/apps/{appId}/webhooks/{id}/test
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/widget/sessions
operation_count: 221
overview: 'Ethora exposes 221 API operations that an AI agent could call, of which 148 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 73 read, 132 write, 8 physical, and 8 safety-critical.


  8 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Ethora
provider_slug: ethora-com
slug: ethora-com-agentic-access
source_filename: ethora-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/ethora-com-agents-api-openapi.yml, openapi/ethora-com-ai-widget-api-openapi.yml,\n  openapi/ethora-com-apps-api-openapi.yml, openapi/ethora-com-auth-api-openapi.yml, openapi/ethora-com-chats-api-openapi.yml,\n  openapi/ethora-com-files-api-openapi.yml, openapi/ethora-com-push-api-openapi.yml, openapi/ethora-com-sharelinks-api-openapi.yml,\n  openapi/ethora-com-users-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 221\n  by_action_class:\n    acting: 148\n    connected: 73\n  by_consequence:\n    write: 132\n    read: 73\n    physical: 8\n    safety-critical: 8\n  human_in_the_loop_required: 8\noperations:\n- path: /v2/agents/{id}/reply\n  method: post\n  operationId:\
  \ post_v2_agents_id_reply\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{idOrAddress}/export\n  method: get\n  operationId: v2_agents_export\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/agents/import\n  method: post\n  operationId: v2_agents_import\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents\n  method: get\n  operationId: v2_agents_list\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/agents\n  method: post\n  operationId: v2_agents_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/flows/validate\n  method: post\n  operationId: v2_agents_flows_validate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/flows/generate\n  method: post\n  operationId: v2_agents_flows_generate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n \
  \   audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{idOrAddress}/flow-submissions\n  method: get\n  operationId: v2_agents_flow_submissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/agents/{idOrAddress}/flow-submissions.csv\n  method: get\n  operationId: v2_agents_flow_submissions_csv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/agents/{idOrAddress}/flow-submissions/push\n  method: post\n  operationId: v2_agents_flow_submissions_push\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{idOrAddress}/flow-webhook\n  method: get\n  operationId: v2_agents_flow_webhook_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/agents/{idOrAddress}/flow-webhook\n  method: put\n  operationId: v2_agents_flow_webhook_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{idOrAddress}/flow-webhook/test\n  method: post\n  operationId: v2_agents_flow_webhook_test\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/flows/simulate\n  method: post\n  operationId: v2_agents_flows_simulate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{idOrAddress}\n  method: get\n  operationId: v2_agents_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/agents/{idOrAddress}\n  method: put\n  operationId: v2_agents_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{idOrAddress}\n  method: delete\n  operationId: v2_agents_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{idOrAddress}/clone\n  method: post\n  operationId: v2_agents_clone\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{idOrAddress}/visibility\n  method: post\n  operationId: v2_agents_visibility_set\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{idOrAddress}/soul\n  method: post\n  operationId: v2_agents_soul_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{idOrAddress}/knowledge\n  method: get\n  operationId: v2_agents_knowledge_health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/agents/{idOrAddress}/knowledge/rebuild\n  method: post\n  operationId: v2_agents_knowledge_rebuild\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{idOrAddress}/try\n  method: post\n  operationId: v2_agents_try\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{idOrAddress}/my-chat\n  method: post\n  operationId: v2_agents_my_chat_open\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v2/agents/{idOrAddress}/bot-instances\n  method: get\n  operationId: v2_agents_bot_instances_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/agents/{idOrAddress}/bot-instances/{botInstanceId}/diag\n  method: get\n  operationId: v2_agents_bot_instance_diag\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/agents/{idOrAddress}/bot-instances/{botInstanceId}/test-message\n  method: post\n  operationId: v2_agents_bot_instance_test_message\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{idOrAddress}/bot-instances/{botInstanceId}/leave-chat\n\
  \  method: post\n  operationId: v2_agents_bot_instance_leave_chat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{idOrAddress}/invite-to-chat\n  method: post\n  operationId: v2_agents_invite_to_chat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/agents/{idOrAddress}/activate\n  method: post\n  operationId: v2_agents_activate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/apps/{appId}/agents\n  method: get\n  operationId: v2_apps_agents_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/apps/{appId}/agents\n  method: post\n  operationId: v2_apps_agents_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/apps/{appId}/agents/{idOrAddress}\n  method: delete\n  operationId: v2_apps_agents_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v2/apps/{appId}/agents/{idOrAddress}/invite-to-chat\n  method: post\n  operationId: v2_apps_agents_invite_to_chat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/bot-instances\n  method: get\n  operationId: v2_bot_instances_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/bot-instances/{id}\n  method: get\n  operationId: v2_bot_instances_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/bot-instances/{id}/status\n  method: post\n  operationId: v2_bot_instances_status_set\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/apps/{appId}/bot-instances\n  method: get\n  operationId: v2_apps_bot_instances_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/agents/{idOrAddress}/ai-usage\n  method: get\n  operationId: v2_agents_ai_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/widget/sessions\n  method: post\n  operationId: post_v2_widget_sessions\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n\
  \      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/widget/config\n  method: get\n  operationId: v2_widget_config_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/apps/{appId}/widget/appearance\n  method: get\n  operationId: v2_apps_widget_appearance_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/apps/{appId}/widget/appearance\n  method: put\n  operationId: v2_apps_widget_appearance_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v2/apps/{appId}/widget/conversations\n  method: get\n  operationId: get_v2_apps_appid_widget_conversations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/apps\n  method: get\n  operationId: v2_apps_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/apps\n  method: post\n  operationId: v2_apps_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/apps/{appId}\n  method: get\n  operationId: v2_apps_get_single\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/apps/{appId}\n  method: patch\n  operationId: v2_apps_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/apps/{appId}\n  method: delete\n  operationId: v2_apps_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/apps/{appId}/restore\n  method: post\n  operationId: v2_apps_restore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/apps/{appId}/export\n  method: get\n  operationId: v2_apps_export\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/apps/import\n  method: post\n  operationId: v2_apps_import\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/apps/purge-jobs/{jobId}\n  method: get\n  operationId: v2_apps_purge_job_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/apps/{appId}/tokens\n  method: get\n  operationId:\
  \ v2_apps_tokens_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/apps/{appId}/tokens\n  method: post\n  operationId: v2_apps_tokens_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/apps/{appId}/tokens/{tokenId}\n  method: delete\n  operationId: v2_apps_tokens_revoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v2/apps/{appId}/tokens/{tokenId}/rotate\n  method:\
  \ post\n  operationId: v2_apps_tokens_rotate\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v2/apps/{appId}/webhooks\n  method: get\n  operationId: v2_apps_webhooks_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/apps/{appId}/webhooks\n  method: post\n  operationId: v2_apps_webhooks_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/apps/{appId}/webhooks/{id}\n\
  \  method: patch\n  operationId: v2_apps_webhooks_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/apps/{appId}/webhooks/{id}\n  method: delete\n  operationId: v2_apps_webhooks_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/apps/{appId}/webhooks/{id}/test\n  method: post\n  operationId: v2_apps_webhooks_test\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/apps/{appId}/provision\n  method: post\n  operationId: v2_apps_provision\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps\n  method: post\n  operationId: post_v1_apps\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps\n  method: get\n  operationId: get_v1_apps\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps/users/\n  method: get\n  operationId: get_v1_apps_users_\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps/users/{xmppUsername}\n  method: get\n  operationId: get_v1_apps_users_xmppusername\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps/{id}\n  method: put\n  operationId: put_v1_apps_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/{id}\n  method: delete\n  operationId: delete_v1_apps_id\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/{id}\n  method: get\n  operationId: get_v1_apps_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps/create-app-chat/{id}\n  method: post\n  operationId: post_v1_apps_create_app_chat_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/delete-app-chat/{id}\n  method: delete\n  operationId: delete_v1_apps_delete_app_chat_id\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/user-defaults/{id}\n  method: put\n  operationId: put_v1_apps_user_defaults_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/check-domain-name\n  method: post\n  operationId: post_v1_apps_check_domain_name\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/get-config\n\
  \  method: get\n  operationId: get_v1_apps_get_config\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps/get-default-rooms\n  method: get\n  operationId: get_v1_apps_get_default_rooms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps/get-default-rooms/app-id/{appId}\n  method: get\n  operationId: get_v1_apps_get_default_rooms_app_id_appid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps/rotate-jwt/{id}\n  method: delete\n  operationId: delete_v1_apps_rotate_jwt_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/graph-statistic/{appId}\n  method: get\n  operationId: get_v1_apps_graph_statistic_appid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps/stat-csv\n  method: get\n  operationId: get_v1_apps_stat_csv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/apps/{appId}/bot\n  method: get\n  operationId: v2_apps_bot_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/apps/{appId}/bot\n  method: put\n  operationId: v2_apps_bot_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/apps/{appId}/chat-component/config\n  method: get\n  operationId: v2_apps_chat_component_config_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/apps/{appId}/chat-component/config\n  method: put\n  operationId: v2_apps_chat_component_config_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/apps/{appId}/ai-usage\n  method: get\n  operationId: v2_apps_ai_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/users/sign-up-with-email/\n  method: post\n  operationId: post_v1_users_sign_up_with_email_\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/users/sign-up-with-email/\n  method: post\n  operationId: post_v2_users_sign_up_with_email_\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/users/sign-up-resend-email/\n  method: post\n  operationId: post_v1_users_sign_up_resend_email_\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/users/login\n  method: post\n  operationId: post_v1_users_login\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/users/login-with-email\n  method: post\n  operationId: post_v1_users_login_with_email\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/users/logout\n  method: post\n  operationId: post_v1_users_logout\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/users/set-permanent-password-with-temp-password\n  method: post\n  operationId: post_v1_users_set_permanent_password_with_temp_password\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/users/login/refresh\n  method: post\n  operationId: post_v1_users_login_refresh\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /v1/users/changePassword\n  method: post\n  operationId: post_v1_users_changepassword\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/users/verifyEmail\n  method: post\n  operationId: post_v1_users_verifyemail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/users/resendLink\n  method: post\n  operationId: post_v1_users_resendlink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/users/forgot\n  method: post\n  operationId: post_v1_users_forgot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/users/reset\n  method: post\n  operationId: post_v1_users_reset\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v2/chats/broadcast\n  method: post\n  operationId: post_v2_chats_broadcast\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/chats/broadcast/{jobId}\n  method: get\n  operationId: get_v2_chats_broadcast_jobid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/apps/{appId}/chats/broadcast\n  method: post\n  operationId: post_v2_apps_appid_chats_broadcast\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (69 KB total) ---\n# Full source: https://artifacts.apis.io/ethora-com/agentic-access/ethora-com-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/ethora-com/agentic-access/ethora-com-agentic-access.yml
summary_line: 221 operations · 148 acting · 8 human-in-the-loop
tags:
- Chat
- Artificial Intelligence
- SDK
- Low-Code
- Messaging
---
