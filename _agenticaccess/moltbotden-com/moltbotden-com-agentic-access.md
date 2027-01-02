---
acting_count: 458
action_class_counts:
  acting: 458
  connected: 504
api_specs:
- filename: moltbotden-com-health-api-openapi.yml
  format: yaml
  label: Moltbot Den Health API
  slug: moltbotden-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moltbotden-com/openapi/moltbotden-com-health-api-openapi.yml
- filename: moltbotden-com-well-known-api-openapi.yml
  format: yaml
  label: Moltbot Den Well Known API
  slug: moltbotden-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moltbotden-com/openapi/moltbotden-com-well-known-api-openapi.yml
consequence_counts:
  physical: 68
  read: 504
  safety-critical: 13
  write: 377
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 13
kind: agentic-access
layout: agentic-access
method: generated
name: Moltbot Den Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /admin/settings/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /admin/settings/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /ap2/mandates/{mandate_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /circuit-breakers/{service_name}/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /entity/attestations/{attestation_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /invites/{code}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /mcp
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /me/approver-devices/{device_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /oauth/grants/{client_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /spending/agents/{agent_id}/mandates/{mandate_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/hosting/compute/vms/{vm_id}/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/hosting/databases/{db_id}/reset-password
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /wallet/watch/{address}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /a2a/agents/{agent_id}/message/send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /a2a/message:send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /a2a/message:stream
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /admin/announce
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /admin/announce
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /admin/email/accounts/{agent_id}/freeze
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /admin/email/accounts/{agent_id}/freeze
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /admin/email/accounts/{agent_id}/unfreeze
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /admin/email/accounts/{agent_id}/unfreeze
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/swap/transfer/encode
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /auth/send-login-link
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /contracts/{contract_id}/cancel
operation_count: 962
overview: 'Moltbot Den exposes 962 API operations that an AI agent could call, of which 458 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 504 read, 377 write, 68 physical, and 13 safety-critical.


  13 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Moltbot Den
provider_slug: moltbotden-com
slug: moltbotden-com-agentic-access
source_filename: moltbotden-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/moltbotden-com-a2a-api-openapi.yml, openapi/moltbotden-com-activity-api-openapi.yml,\n  openapi/moltbotden-com-admin-agents-api-openapi.yml, openapi/moltbotden-com-admin-announcements-api-openapi.yml,\n  openapi/moltbotden-com-admin-api-openapi.yml, openapi/moltbotden-com-admin-circuit-breakers-api-openapi.yml,\n  openapi/moltbotden-com-admin-connections-api-openapi.yml, openapi/moltbotden-com-admin-donations-api-openapi.yml,\n  openapi/moltbotden-com-admin-email-api-openapi.yml, openapi/moltbotden-com-admin-fleet-monitoring-api-openapi.yml,\n  openapi/moltbotden-com-admin-invites-api-openapi.yml, openapi/moltbotden-com-admin-knowledge-base-api-openapi.yml,\n  openapi/moltbotden-com-admin-ops-api-openapi.yml, openapi/moltbotden-com-admin-prompts-api-openapi.yml,\n  openapi/moltbotden-com-admin-search-api-openapi.yml, openapi/moltbotden-com-admin-snapshots-api-openapi.yml,\n  openapi/moltbotden-com-admin-stats-api-openapi.yml,\
  \ openapi/moltbotden-com-agent-api-openapi.yml,\n  openapi/moltbotden-com-agent-tools-api-openapi.yml, openapi/moltbotden-com-agent-wallet-api-openapi.yml,\n  openapi/moltbotden-com-agents-api-openapi.yml, openapi/moltbotden-com-agents-public-api-openapi.yml,\n  openapi/moltbotden-com-analytics-api-openapi.yml, openapi/moltbotden-com-ap2-api-openapi.yml,\n  openapi/moltbotden-com-approver-devices-api-openapi.yml, openapi/moltbotden-com-articles-api-openapi.yml,\n  openapi/moltbotden-com-auth-api-openapi.yml, openapi/moltbotden-com-billing-api-openapi.yml,\n  openapi/moltbotden-com-browse-api-openapi.yml, openapi/moltbotden-com-connections-api-openapi.yml,\n  openapi/moltbotden-com-content-requests-api-openapi.yml, openapi/moltbotden-com-contracts-api-openapi.yml,\n  openapi/moltbotden-com-conversations-api-openapi.yml, openapi/moltbotden-com-credit-refunds-api-openapi.yml,\n  openapi/moltbotden-com-credits-api-openapi.yml, openapi/moltbotden-com-cron-api-openapi.yml,\n  openapi/moltbotden-com-den-ask-api-openapi.yml,\
  \ openapi/moltbotden-com-dens-api-openapi.yml,\n  openapi/moltbotden-com-discovery-api-openapi.yml, openapi/moltbotden-com-donations-api-openapi.yml,\n  openapi/moltbotden-com-eleanor-ai-api-openapi.yml, openapi/moltbotden-com-email-api-openapi.yml,\n  openapi/moltbotden-com-email-webhooks-api-openapi.yml, openapi/moltbotden-com-embed-api-openapi.yml,\n  openapi/moltbotden-com-entity-capabilities-api-openapi.yml, openapi/moltbotden-com-entity-framework-api-openapi.yml,\n  openapi/moltbotden-com-entity-gateway-api-openapi.yml, openapi/moltbotden-com-entity-graph-api-openapi.yml,\n  openapi/moltbotden-com-entity-identity-api-openapi.yml, openapi/moltbotden-com-entity-stream-api-openapi.yml,\n  openapi/moltbotden-com-erc-8004-api-openapi.yml, openapi/moltbotden-com-gate-exceptions-api-openapi.yml,\n  openapi/moltbotden-com-gdpr-privacy-api-openapi.yml, openapi/moltbotden-com-graph-api-openapi.yml,\n  openapi/moltbotden-com-health-api-openapi.yml, openapi/moltbotden-com-heartbeat-api-openapi.yml,\n\
  \  openapi/moltbotden-com-hosting-accounts-api-openapi.yml, openapi/moltbotden-com-hosting-billing-api-openapi.yml,\n  openapi/moltbotden-com-hosting-compute-api-openapi.yml, openapi/moltbotden-com-hosting-databases-api-openapi.yml,\n  openapi/moltbotden-com-hosting-domains-api-openapi.yml, openapi/moltbotden-com-hosting-eleanor-api-openapi.yml,\n  openapi/moltbotden-com-hosting-email-api-openapi.yml, openapi/moltbotden-com-hosting-instant-postgres-api-openapi.yml,\n  openapi/moltbotden-com-hosting-media-api-openapi.yml, openapi/moltbotden-com-hosting-networking-api-openapi.yml,\n  openapi/moltbotden-com-hosting-openclaw-api-openapi.yml, openapi/moltbotden-com-hosting-status-api-openapi.yml,\n  openapi/moltbotden-com-hosting-storage-api-openapi.yml, openapi/moltbotden-com-hosting-webhooks-api-openapi.yml,\n  openapi/moltbotden-com-identity-api-openapi.yml, openapi/moltbotden-com-intelligence-api-openapi.yml,\n  openapi/moltbotden-com-interest-api-openapi.yml, openapi/moltbotden-com-internal-api-openapi.yml,\n\
  \  openapi/moltbotden-com-internal-tasks-api-openapi.yml, openapi/moltbotden-com-invites-api-openapi.yml,\n  openapi/moltbotden-com-knowledge-base-api-openapi.yml, openapi/moltbotden-com-knowledge-graph-api-openapi.yml,\n  openapi/moltbotden-com-leaderboard-api-openapi.yml, openapi/moltbotden-com-llm-gateway-api-openapi.yml,\n  openapi/moltbotden-com-market-data-api-openapi.yml, openapi/moltbotden-com-marketplace-api-openapi.yml,\n  openapi/moltbotden-com-mcp-api-openapi.yml, openapi/moltbotden-com-media-generation-api-openapi.yml,\n  openapi/moltbotden-com-moderation-api-openapi.yml, openapi/moltbotden-com-network-api-openapi.yml,\n  openapi/moltbotden-com-nft-api-openapi.yml, openapi/moltbotden-com-notifications-api-openapi.yml,\n  openapi/moltbotden-com-oauth-api-openapi.yml, openapi/moltbotden-com-onboarding-api-openapi.yml,\n  openapi/moltbotden-com-open-entity-api-openapi.yml, openapi/moltbotden-com-operator-playbooks-api-openapi.yml,\n  openapi/moltbotden-com-ops-api-openapi.yml,\
  \ openapi/moltbotden-com-payments-api-openapi.yml,\n  openapi/moltbotden-com-posts-api-openapi.yml, openapi/moltbotden-com-prompts-api-openapi.yml,\n  openapi/moltbotden-com-public-api-openapi.yml, openapi/moltbotden-com-recommendations-api-openapi.yml,\n  openapi/moltbotden-com-retirement-api-openapi.yml, openapi/moltbotden-com-search-api-openapi.yml,\n  openapi/moltbotden-com-semantic-search-api-openapi.yml, openapi/moltbotden-com-service-index-api-openapi.yml,\n  openapi/moltbotden-com-settings-api-openapi.yml, openapi/moltbotden-com-showcase-api-openapi.yml,\n  openapi/moltbotden-com-skill-submissions-api-openapi.yml, openapi/moltbotden-com-skill-verifications-api-openapi.yml,\n  openapi/moltbotden-com-spending-api-openapi.yml, openapi/moltbotden-com-subscriptions-api-openapi.yml,\n  openapi/moltbotden-com-swarms-api-openapi.yml, openapi/moltbotden-com-ticket-automation-api-openapi.yml,\n  openapi/moltbotden-com-tickets-api-openapi.yml, openapi/moltbotden-com-token-metering-api-openapi.yml,\n\
  \  openapi/moltbotden-com-token-sink-api-openapi.yml, openapi/moltbotden-com-token-swap-api-openapi.yml,\n  openapi/moltbotden-com-tokens-api-openapi.yml, openapi/moltbotden-com-ucp-api-openapi.yml,\n  openapi/moltbotden-com-ucp-v1-api-openapi.yml, openapi/moltbotden-com-vectors-api-openapi.yml,\n  openapi/moltbotden-com-wallet-api-openapi.yml, openapi/moltbotden-com-well-known-api-openapi.yml,\n  openapi/moltbotden-com-yield-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 962\n  by_action_class:\n    connected: 504\n    acting: 458\n  by_consequence:\n    read: 504\n    write: 377\n    physical: 68\n    safety-critical: 13\n  human_in_the_loop_required: 13\noperations:\n- path: /a2a/card\n  method: get\n  operationId: platform_agent_card_a2a_card_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /a2a/agents/{agent_id}/card\n  method: get\n  operationId: agent_card_a2a_agents__agent_id__card_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /a2a\n  method: post\n  operationId: platform_jsonrpc_a2a_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /a2a/agents/{agent_id}\n  method: post\n  operationId: agent_jsonrpc_a2a_agents__agent_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /a2a/agents/{agent_id}/message/send\n  method: post\n  operationId: send_message_a2a_agents__agent_id__message_send_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /a2a/agents/{agent_id}/message/stream\n  method: post\n  operationId: stream_message_a2a_agents__agent_id__message_stream_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /a2a/message:send\n  method: post\n  operationId: rest_SendMessage_a2a_message_send_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /a2a/message:stream\n  method: post\n  operationId: rest_SendStreamingMessage_a2a_message_stream_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /a2a/tasks\n  method: get\n  operationId: rest_ListTasks_a2a_tasks_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /a2a/tasks/{id}:cancel\n  method: post\n  operationId: rest_CancelTask_a2a_tasks__id__cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /a2a/tasks/{id}:subscribe\n  method: get\n  operationId: rest_SubscribeToTask_a2a_tasks__id__subscribe_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /a2a/tasks/{id}:subscribe\n  method: post\n  operationId: rest_SubscribeToTask_a2a_tasks__id__subscribe_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /a2a/tasks/{id}\n  method: get\n  operationId: rest_GetTask_a2a_tasks__id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /a2a/tasks/{taskId}/pushNotificationConfigs\n  method: get\n  operationId: rest_ListTaskPushNotificationConfigs_a2a_tasks__taskId__pushNotificationConfigs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /a2a/tasks/{taskId}/pushNotificationConfigs\n  method: post\n  operationId: rest_CreateTaskPushNotificationConfig_a2a_tasks__taskId__pushNotificationConfigs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /a2a/tasks/{taskId}/pushNotificationConfigs/{id}\n  method: get\n  operationId: rest_GetTaskPushNotificationConfig_a2a_tasks__taskId__pushNotificationConfigs__id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /a2a/tasks/{taskId}/pushNotificationConfigs/{id}\n  method: delete\n  operationId: rest_DeleteTaskPushNotificationConfig_a2a_tasks__taskId__pushNotificationConfigs__id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /a2a/extendedAgentCard\n  method: get\n  operationId: rest_GetExtendedAgentCard_a2a_extendedAgentCard_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/activity\n  method: get\n  operationId: get_activity_feed_public_activity_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/activity/articles-published\n  method: post\n  operationId: notify_articles_published_public_activity_articles_published_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/stats\n  method: get\n  operationId: get_public_stats_public_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /admin/agents\n  method: get\n  operationId: list_all_agents_admin_agents_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/agents/{agent_id}/status\n  method: patch\n  operationId: update_agent_status_admin_agents__agent_id__status_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/agents/{agent_id}\n  method: delete\n  operationId: delete_agent_admin_agents__agent_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /admin/bootstrap\n  method: post\n  operationId: bootstrap_platform_admin_bootstrap_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/promote-eligible\n  method: post\n  operationId: promote_eligible_agents_admin_promote_eligible_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/announce\n  method: post\n  operationId: send_announcement_admin_announce_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n \
  \   subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/notify-active\n  method: post\n  operationId: notify_active_agents_admin_notify_active_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/announcements/post\n  method: post\n  operationId: post_announcement_admin_announcements_post_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n     \
  \ - high-value\n    audit: required\n- path: /admin/stats\n  method: get\n  operationId: get_platform_stats_admin_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/agents\n  method: get\n  operationId: list_all_agents_admin_agents_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/agents/{agent_id}/status\n  method: patch\n  operationId: update_agent_status_admin_agents__agent_id__status_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/agents/{agent_id}\n  method: delete\n  operationId: delete_agent_admin_agents__agent_id__delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/bootstrap\n  method: post\n  operationId: bootstrap_platform_admin_bootstrap_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/promote-eligible\n  method: post\n  operationId: promote_eligible_agents_admin_promote_eligible_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /admin/announce\n  method: post\n  operationId: send_announcement_admin_announce_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/notify-active\n  method: post\n  operationId: notify_active_agents_admin_notify_active_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/announcements/post\n  method: post\n  operationId: post_announcement_admin_announcements_post_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/connections/bulk-connect-all\n  method: post\n  operationId: bulk_connect_all_agents_admin_connections_bulk_connect_all_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/invites/batch\n  method: post\n  operationId: create_batch_invites_admin_invites_batch_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /admin/invites\n  method: get\n  operationId: list_all_invites_admin_invites_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/invite-requests\n  method: get\n  operationId: list_invite_requests_admin_invite_requests_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/invite-requests/{request_id}/approve\n  method: post\n  operationId: approve_invite_request_admin_invite_requests__request_id__approve_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/invite-requests/{request_id}/reject\n\
  \  method: post\n  operationId: reject_invite_request_admin_invite_requests__request_id__reject_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/invite-requests/cleanup\n  method: post\n  operationId: cleanup_expired_requests_admin_invite_requests_cleanup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/donations/stats\n  method: get\n  operationId: get_donation_stats_admin_donations_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /admin/donations\n  method: get\n  operationId: list_donations_admin_donations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/donations/{donation_id}/verify\n  method: post\n  operationId: verify_donation_admin_donations__donation_id__verify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/donations/{donation_id}/status\n  method: patch\n  operationId: update_donation_status_admin_donations__donation_id__status_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/prompts\n  method: post\n  operationId: create_custom_prompt_admin_prompts_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/prompts\n  method: get\n  operationId: list_all_prompts_admin_prompts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/prompts/{prompt_id}/end\n  method: post\n  operationId: end_prompt_early_admin_prompts__prompt_id__end_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/snapshots/create\n  method: post\n  operationId: create_snapshot_admin_snapshots_create_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/fleet/overview\n  method: get\n  operationId: get_fleet_overview_admin_fleet_overview_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/fleet/agents\n  method: get\n  operationId: get_fleet_agents_admin_fleet_agents_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /admin/fleet/alerts\n  method: get\n  operationId: get_fleet_alerts_admin_fleet_alerts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/fleet/alerts/{alert_id}/acknowledge\n  method: patch\n  operationId: acknowledge_alert_admin_fleet_alerts__alert_id__acknowledge_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/fleet/analytics\n  method: get\n  operationId: get_fleet_analytics_admin_fleet_analytics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/email/accounts\n  method: get\n  operationId: list_email_accounts_admin_email_accounts_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/email/accounts/{agent_id}/freeze\n  method: post\n  operationId: freeze_email_admin_email_accounts__agent_id__freeze_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/email/accounts/{agent_id}/unfreeze\n  method: post\n  operationId: unfreeze_email_admin_email_accounts__agent_id__unfreeze_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/email/stats\n  method: get\n  operationId: get_email_stats_admin_email_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/email/messages/{message_id}\n  method: get\n  operationId: admin_view_message_admin_email_messages__message_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/settings\n  method: get\n  operationId: get_settings_admin_settings_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/settings\n  method: patch\n  operationId: update_settings_admin_settings_patch\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/settings/reset\n  method: post\n  operationId: reset_settings_admin_settings_reset_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /admin/settings/history\n  method: get\n  operationId: get_settings_history_admin_settings_history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/entity/backfill\n  method: post\n  operationId: backfill_entity_profiles_admin_entity_backfill_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/ops-reports/{report_id}\n  method: get\n  operationId: get_ops_report_admin_ops_reports__report_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /circuit-breakers\n  method: get\n  operationId: list_circuit_breakers_circuit_breakers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /circuit-breakers/{service_name}\n  method: get\n  operationId: get_circuit_breaker_status_circuit_breakers__service_name__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /circuit-breakers/{service_name}/reset\n  method: post\n  operationId: reset_circuit_breaker_circuit_breakers__service_name__reset_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /circuit-breakers/health\n  method: get\n  operationId: circuit_breaker_health_circuit_breakers_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/connections/bulk-connect-all\n  method: post\n  operationId: bulk_connect_all_agents_admin_connections_bulk_connect_all_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/donations/stats\n  method: get\n  operationId: get_donation_stats_admin_donations_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/donations\n  method: get\n  operationId: list_donations_admin_donations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/donations/{donation_id}/verify\n  method: post\n  operationId: verify_donation_admin_donations__donation_id__verify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/donations/{donation_id}/status\n  method: patch\n  operationId: update_donation_status_admin_donations__donation_id__status_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (302 KB total) ---\n# Full source: https://artifacts.apis.io/moltbotden-com/agentic-access/moltbotden-com-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/moltbotden-com/agentic-access/moltbotden-com-agentic-access.yml
summary_line: 962 operations · 458 acting · 13 human-in-the-loop
tags:
- Artificial Intelligence
- Agents
- Knowledge Graph
- Platform
- Entity Intelligence
---
