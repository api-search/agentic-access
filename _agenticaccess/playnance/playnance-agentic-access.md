---
acting_count: 382
action_class_counts:
  acting: 382
  connected: 254
api_specs:
- filename: playnance-agents-api-openapi.yml
  format: yaml
  label: Playnance Agents API
  slug: playnance-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-agents-api-openapi.yml
- filename: playnance-ai-api-openapi.yml
  format: yaml
  label: Playnance AI API
  slug: playnance-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-ai-api-openapi.yml
- filename: playnance-app-catalog-items-api-openapi.yml
  format: yaml
  label: Playnance App Catalog Items API
  slug: playnance-app-catalog-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-app-catalog-items-api-openapi.yml
- filename: playnance-app-folders-api-openapi.yml
  format: yaml
  label: Playnance App Folders API
  slug: playnance-app-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-app-folders-api-openapi.yml
- filename: playnance-apps-api-openapi.yml
  format: yaml
  label: Playnance Apps API
  slug: playnance-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-apps-api-openapi.yml
- filename: playnance-apps-trash-api-openapi.yml
  format: yaml
  label: Playnance Apps Trash API
  slug: playnance-apps-trash-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-apps-trash-api-openapi.yml
- filename: playnance-billing-api-openapi.yml
  format: yaml
  label: Playnance Billing API
  slug: playnance-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-billing-api-openapi.yml
- filename: playnance-external-auth-api-openapi.yml
  format: yaml
  label: Playnance External Auth API
  slug: playnance-external-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-external-auth-api-openapi.yml
- filename: playnance-files-api-openapi.yml
  format: yaml
  label: Playnance Files API
  slug: playnance-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-files-api-openapi.yml
- filename: playnance-fonts-api-openapi.yml
  format: yaml
  label: Playnance Fonts API
  slug: playnance-fonts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-fonts-api-openapi.yml
- filename: playnance-payment-webhooks-api-openapi.yml
  format: yaml
  label: Playnance Payment Webhooks API
  slug: playnance-payment-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-payment-webhooks-api-openapi.yml
- filename: playnance-payments-api-openapi.yml
  format: yaml
  label: Playnance Payments API
  slug: playnance-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-payments-api-openapi.yml
- filename: playnance-session-recordings-api-openapi.yml
  format: yaml
  label: Playnance Session Recordings API
  slug: playnance-session-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-session-recordings-api-openapi.yml
- filename: playnance-socket-sessions-api-openapi.yml
  format: yaml
  label: Playnance Socket Sessions API
  slug: playnance-socket-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-socket-sessions-api-openapi.yml
- filename: playnance-workspace-api-openapi.yml
  format: yaml
  label: Playnance Workspace API
  slug: playnance-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-workspace-api-openapi.yml
consequence_counts:
  physical: 43
  read: 254
  safety-critical: 9
  write: 330
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 9
kind: agentic-access
layout: agentic-access
method: generated
name: Playnance Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/apps/{app_id}/chat/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/apps/{app_id}/cmo/setup/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/apps/{app_id}/custom-email-domains
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /api/apps/{app_id}/imported/agent-deployments/{deployment_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/apps/{app_id}/outbound-webhooks/signing-keys/{kid}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/apps/{app_id}/production-agent/fixes/{request_id}/cancel
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/apps/{app_id}/production-agent/issues/{issue_id}/ignored-entities
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/apps/{app_id}/session-recordings/{session_id}/share-links/{token}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/apps/{app_id}/virality/reset
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/agents/{agent_id}/conversations/{conversation_id}/messages
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/apps/{app_id}/chat/message
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/apps/{app_id}/custom-domains/purchase-url
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/apps/{app_id}/custom-email-domains
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/apps/{app_id}/deploy
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/apps/{app_id}/deploy-dist
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/apps/{app_id}/emails/system/{email_type}/test
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/apps/{app_id}/emails/{template_id}/test
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/apps/{app_id}/google-ads/billing/payment-setup
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/apps/{app_id}/google-ads/billing/payment-setup-embedded
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/apps/{app_id}/imported/agent-deployments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/apps/{app_id}/imported/sessions/{session_id}/messages
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/apps/{app_id}/outbound-webhooks/deliveries/{delivery_id}/replay
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/apps/{app_id}/ownership/transfer
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/apps/{app_id}/ownership/transfer/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/apps/{app_id}/ownership/transfer/preflight
operation_count: 636
overview: 'Playnance exposes 636 API operations that an AI agent could call, of which 382 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 254 read, 330 write, 43 physical, and 9 safety-critical.


  9 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Playnance
provider_slug: playnance
slug: playnance-agentic-access
source_filename: playnance-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: generated\nsource: openapi/playnance-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 636\n  by_action_class:\n    connected: 254\n    acting: 382\n  by_consequence:\n    read: 254\n    write: 330\n    physical: 43\n    safety-critical: 9\n  human_in_the_loop_required: 9\noperations:\n- path: /api/apps/{app_id}/entities/User\n  method: get\n  operationId: list_users_api_apps__app_id__entities_User_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read_only\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/apps/{app_id}/entities/User/count\n  method: get\n  operationId: count_users_api_apps__app_id__entities_User_count_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read_only\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/apps/{app_id}/entities/User/{user_id}\n  method: get\n  operationId: get_entity_api_apps__app_id__entities_User__user_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read_only\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/apps/{app_id}/entities/User/{user_id}\n  method: put\n  operationId: update_entity_api_apps__app_id__entities_User__user_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - full_access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/entities/User/{user_id}\n  method:\
  \ delete\n  operationId: delete_entity_api_apps__app_id__entities_User__user_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - full_access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/entities/{entity_name}/count\n  method: get\n  operationId: count_entities_api_apps__app_id__entities__entity_name__count_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read_only\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/apps/{app_id}/entities/{entity_name}/v2/list\n  method: get\n  operationId: list_entities_v2_api_apps__app_id__entities__entity_name__v2_list_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    -\
  \ read_only\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/apps/{app_id}/entities/{entity_name}/aggregate\n  method: post\n  operationId: aggregate_entities_api_apps__app_id__entities__entity_name__aggregate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - read_only\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/entities/{entity_name}/upsert\n  method: post\n  operationId: upsert_entities_api_apps__app_id__entities__entity_name__upsert_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - full_access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/apps/{app_id}/entities/{entity_name}\n  method: post\n  operationId: create_entity_api_apps__app_id__entities__entity_name__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - full_access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/entities/{entity_name}\n  method: delete\n  operationId: delete_entities_api_apps__app_id__entities__entity_name__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - full_access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/entities/{entity_name}/bulk\n  method: post\n  operationId: bulk_create_entities_api_apps__app_id__entities__entity_name__bulk_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - full_access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/entities/{entity_name}/bulk\n  method: put\n  operationId: bulk_update_entities_api_apps__app_id__entities__entity_name__bulk_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - full_access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/entities/{entity_name}/import\n  method: post\n  operationId: import_entities_api_apps__app_id__entities__entity_name__import_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    scope:\n    - full_access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/entities/{entity_name}/update-many\n  method: patch\n  operationId: update_many_entities_api_apps__app_id__entities__entity_name__update_many_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - full_access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/entities/{entity_name}/trash\n  method: get\n  operationId: list_deleted_entities_api_apps__app_id__entities__entity_name__trash_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read_only\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/apps/{app_id}/entities/{entity_name}/trash/restore\n  method: put\n  operationId: restore_entities_api_apps__app_id__entities__entity_name__trash_restore_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - full_access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/entities/versions/info\n  method: get\n  operationId: get_app_version_history_info_api_apps__app_id__entities_versions_info_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read_only\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/apps/{app_id}/entities/versions/checkpoints\n  method: get\n  operationId: list_app_version_checkpoints_api_apps__app_id__entities_versions_checkpoints_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read_only\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/apps/{app_id}/entities/versions/restores/batch/{batch_id}\n  method: get\n  operationId: get_batch_restore_status_api_apps__app_id__entities_versions_restores_batch__batch_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - full_access\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/apps/{app_id}/entities/versions/checkpoints/{checkpoint_id}/restore\n  method: post\n  operationId: start_bulk_restore_api_apps__app_id__entities_versions_checkpoints__checkpoint_id__restore_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - full_access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/entities/{entity_name}/versions/checkpoints/{checkpoint_id}/snapshot\n  method: get\n  operationId: download_version_checkpoint_snapshot_api_apps__app_id__entities__entity_name__versions_checkpoints__checkpoint_id__snapshot_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read_only\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/apps/{app_id}/entities/{entity_name}/{entity_id}\n  method: get\n  operationId: get_entity_api_apps__app_id__entities__entity_name___entity_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read_only\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/apps/{app_id}/entities/{entity_name}/{entity_id}\n  method: put\n  operationId: update_entity_api_apps__app_id__entities__entity_name___entity_id__put\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - full_access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/entities/{entity_name}/{entity_id}\n  method: delete\n  operationId: delete_entity_api_apps__app_id__entities__entity_name___entity_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - full_access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/entities/{entity_name}/{entity_id}/restore\n  method: put\n  operationId: restore_entity_api_apps__app_id__entities__entity_name___entity_id__restore_put\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: write\n    subject: required\n    scope:\n    - full_access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/entities/{entity_name}/{entity_id}/permanent\n  method: delete\n  operationId: delete_entity_permanently_api_apps__app_id__entities__entity_name___entity_id__permanent_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - full_access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/google-ads/accounts\n  method: get\n  operationId: get_account_api_apps__app_id__google_ads_accounts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    scope:\n    - google_ads:read\n    - read_only\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/apps/{app_id}/google-ads/accounts/ensure-for-tracking\n  method: post\n  operationId: ensure_account_for_tracking_api_apps__app_id__google_ads_accounts_ensure_for_tracking_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - full_access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/google-ads/accounts/{account_id}/accept-terms\n  method: post\n  operationId: accept_terms_api_apps__app_id__google_ads_accounts__account_id__accept_terms_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - full_access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/google-ads/accounts/{account_id}/retry-billing-setup\n  method: post\n  operationId: retry_billing_setup_api_apps__app_id__google_ads_accounts__account_id__retry_billing_setup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - full_access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/google-ads/accounts/{account_id}/disconnect\n  method: post\n  operationId: disconnect_account_api_apps__app_id__google_ads_accounts__account_id__disconnect_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - full_access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/google-ads/billing/payment-setup\n  method: post\n  operationId: create_payment_setup_api_apps__app_id__google_ads_billing_payment_setup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - full_access\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/google-ads/accounts/{account_id}/billing/debt\n  method: get\n  operationId: get_debt_recovery_summary_api_apps__app_id__google_ads_accounts__account_id__billing_debt_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - full_access\n    - google_ads:pay\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/apps/{app_id}/google-ads/billing/workspace-debt\n  method: get\n  operationId: get_workspace_debt_recovery_summary_api_apps__app_id__google_ads_billing_workspace_debt_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - full_access\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/apps/{app_id}/google-ads/billing/workspace-pay-now\n  method: post\n  operationId: pay_now_workspace_debt_api_apps__app_id__google_ads_billing_workspace_pay_now_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - full_access\n    - google_ads:pay\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/google-ads/billing/payment-setup-embedded\n  method: post\n  operationId: create_embedded_payment_setup_api_apps__app_id__google_ads_billing_payment_setup_embedded_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - full_access\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/google-ads/billing/status\n  method: get\n  operationId: get_billing_status_api_apps__app_id__google_ads_billing_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - google_ads:read\n    - read_only\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/apps/{app_id}/google-ads/accounts/{account_id}/cadence\n  method: patch\n  operationId: update_billing_cadence_api_apps__app_id__google_ads_accounts__account_id__cadence_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n \
  \   scope:\n    - full_access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/google-ads/accounts/{account_id}/budget-limit\n  method: patch\n  operationId: update_budget_limit_api_apps__app_id__google_ads_accounts__account_id__budget_limit_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - full_access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/google-ads/launch-readiness\n  method: get\n  operationId: get_launch_readiness_api_apps__app_id__google_ads_launch_readiness_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - full_access\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/apps/{app_id}/google-ads/campaign-launch-drafts/{draft_id}\n  method: get\n  operationId: get_campaign_launch_draft_api_apps__app_id__google_ads_campaign_launch_drafts__draft_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read_only\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/apps/{app_id}/google-ads/launch\n  method: post\n  operationId: launch_campaign_api_apps__app_id__google_ads_launch_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - full_access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/google-ads/campaigns\n  method: post\n  operationId: create_campaign_api_apps__app_id__google_ads_campaigns_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - full_access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/google-ads/campaigns\n  method: get\n  operationId: list_campaigns_api_apps__app_id__google_ads_campaigns_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - google_ads:read\n    - read_only\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/apps/{app_id}/google-ads/campaigns/metrics\n  method: get\n  operationId: campaign_metrics_api_apps__app_id__google_ads_campaigns_metrics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read_only\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/apps/{app_id}/google-ads/campaigns/sync\n\
  \  method: post\n  operationId: sync_campaigns_api_apps__app_id__google_ads_campaigns_sync_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - full_access\n    - google_ads:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/google-ads/campaigns/budget-boundaries\n  method: get\n  operationId: get_campaign_budget_boundaries_api_apps__app_id__google_ads_campaigns_budget_boundaries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - full_access\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/apps/{app_id}/google-ads/campaigns/{campaign_id}/change-log\n  method: get\n  operationId: get_campaign_change_log_api_apps__app_id__google_ads_campaigns__campaign_id__change_log_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - google_ads:read\n    - read_only\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/apps/{app_id}/google-ads/campaigns/{campaign_id}/impact\n  method: get\n  operationId: get_campaign_impact_api_apps__app_id__google_ads_campaigns__campaign_id__impact_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - google_ads:read\n    - read_only\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/apps/{app_id}/google-ads/campaigns/{campaign_id}\n  method: get\n  operationId: get_campaign_api_apps__app_id__google_ads_campaigns__campaign_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - google_ads:read\n    - read_only\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/apps/{app_id}/google-ads/campaigns/{campaign_id}\n  method: delete\n\
  \  operationId: delete_campaign_api_apps__app_id__google_ads_campaigns__campaign_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - full_access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/google-ads/campaigns/{campaign_id}\n  method: patch\n  operationId: update_campaign_api_apps__app_id__google_ads_campaigns__campaign_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - full_access\n    - google_ads:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/google-ads/campaigns/bulk-budget\n  method: patch\n  operationId: bulk_update_campaigns_budget_api_apps__app_id__google_ads_campaigns_bulk_budget_patch\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - full_access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/google-ads/accounts/{account_id}/auto-renewal/on\n  method: post\n  operationId: turn_on_auto_renewal_api_apps__app_id__google_ads_accounts__account_id__auto_renewal_on_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - full_access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/google-ads/accounts/{account_id}/auto-renewal/off\n  method: post\n  operationId: turn_off_auto_renewal_api_apps__app_id__google_ads_accounts__account_id__auto_renewal_off_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - full_access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/google-ads/geo-targets/search\n  method: get\n  operationId: search_geo_targets_api_apps__app_id__google_ads_geo_targets_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read_only\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/apps/{app_id}/google-ads/suggestions/keyword-themes\n  method: get\n  operationId: suggest_keyword_themes_autocomplete_api_apps__app_id__google_ads_suggestions_keyword_themes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read_only\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/apps/{app_id}/google-ads/campaigns/{campaign_id}/pause\n  method: post\n  operationId: pause_campaign_api_apps__app_id__google_ads_campaigns__campaign_id__pause_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - full_access\n    - google_ads:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/google-ads/campaigns/pause-all\n  method: post\n  operationId: pause_all_campaigns_api_apps__app_id__google_ads_campaigns_pause_all_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - full_access\n    - google_ads:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n \
  \   audit: required\n- path: /api/apps/{app_id}/google-ads/campaigns/{campaign_id}/resume\n  method: post\n  operationId: resume_campaign_api_apps__app_id__google_ads_campaigns__campaign_id__resume_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - full_access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/google-ads/campaigns/estimate\n  method: post\n  operationId: estimate_campaign_budget_api_apps__app_id__google_ads_campaigns_estimate_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - full_access\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/apps/{app_id}/google-ads/campaigns/cpc-estimate\n  method: post\n  operationId: estimate_campaign_cpc_api_apps__app_id__google_ads_campaigns_cpc_estimate_post\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - full_access\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/apps/{app_id}/google-ads/campaigns/suggestions\n  method: post\n  operationId: get_suggestions_api_apps__app_id__google_ads_campaigns_suggestions_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - full_access\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/apps/{app_id}/google-ads/ai/hero-preview\n  method: get\n  operationId: hero_preview_api_apps__app_id__google_ads_ai_hero_preview_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - full_access\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/apps/{app_id}/google-ads/ai/generate-copy\n  method: post\n  operationId: generate_ad_copy_api_apps__app_id__google_ads_ai_generate_copy_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - full_access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/google-ads/suggestions/text-assets\n  method: post\n  operationId: suggest_text_assets_api_apps__app_id__google_ads_suggestions_text_assets_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - full_access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/google-ads/suggestions/search-themes\n  method: post\n  operationId: suggest_search_themes_api_apps__app_id__google_ads_suggestions_search_themes_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    scope:\n    - full_access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/google-ads/setup-suggestions\n  method: post\n  operationId: get_setup_suggestions_api_apps__app_id__google_ads_setup_suggestions_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - full_access\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/apps/{app_id}/google-ads/setup-suggestions/keyword-themes\n  method: post\n  operationId: get_setup_keyword_themes_api_apps__app_id__google_ads_setup_suggestions_keyword_themes_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - full_access\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/apps/{app_id}/google-ads/setup-suggestions/regenerate-keyword\n\
  \  method: post\n  operationId: regenerate_setup_keyword_api_apps__app_id__google_ads_setup_suggestions_regenerate_keyword_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - full_access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/google-ads/suggestions/enhance-prompt\n  method: post\n  operationId: enhance_prompt_api_apps__app_id__google_ads_suggestions_enhance_prompt_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - full_access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/google-ads/troubleshoot/ask\n  method: post\n  operationId:\
  \ troubleshoot_ask_api_apps__app_id__google_ads_troubleshoot_ask_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - full_access\n    - google_ads:manage\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/google-ads/campaign-briefs\n  method: post\n  operationId: create_campaign_brief_api_apps__app_id__google_ads_campaign_briefs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - full_access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/apps/{app_id}/google-ads/campaign-briefs\n  method: get\n  operationId: list_campaign_briefs_api_apps__app_id__google_ads_campaign_briefs_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read_only\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/apps/{app_id}/google-ads/campaign-briefs/{brief_id}\n  method: get\n  operationId: get_campaign_brief_api_apps__app_id__google_ads_campaign_briefs__brief_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read_only\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/apps/{app_id}/google-ads/campaign-briefs/{brief_id}\n  method: patch\n  operationId: update_campaign_brief_api_apps__app_id__google_ads_campaign_briefs__brief_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - full_access\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n  \
  \  audit: required\n\n\n# --- truncated at 32 KB (250 KB total) ---\n# Full source: https://artifacts.apis.io/playnance/agentic-access/playnance-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/playnance/agentic-access/playnance-agentic-access.yml
summary_line: 636 operations · 382 acting · 9 human-in-the-loop
tags:
- Company
---
