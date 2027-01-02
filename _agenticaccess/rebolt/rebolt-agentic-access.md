---
acting_count: 26
action_class_counts:
  acting: 26
  connected: 37
api_specs:
- filename: rebolt-api-keys-api-openapi.yml
  format: yaml
  label: Rebolt API Keys API
  slug: rebolt-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebolt/openapi/rebolt-api-keys-api-openapi.yml
- filename: rebolt-attachments-api-openapi.yml
  format: yaml
  label: Rebolt Attachments API
  slug: rebolt-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebolt/openapi/rebolt-attachments-api-openapi.yml
- filename: rebolt-conversations-api-openapi.yml
  format: yaml
  label: Rebolt Conversations API
  slug: rebolt-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebolt/openapi/rebolt-conversations-api-openapi.yml
- filename: rebolt-deployments-api-openapi.yml
  format: yaml
  label: Rebolt Deployments API
  slug: rebolt-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebolt/openapi/rebolt-deployments-api-openapi.yml
- filename: rebolt-health-api-openapi.yml
  format: yaml
  label: Rebolt Health API
  slug: rebolt-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebolt/openapi/rebolt-health-api-openapi.yml
- filename: rebolt-integration-credentials-api-openapi.yml
  format: yaml
  label: Rebolt Integration Credentials API
  slug: rebolt-integration-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebolt/openapi/rebolt-integration-credentials-api-openapi.yml
- filename: rebolt-integration-providers-api-openapi.yml
  format: yaml
  label: Rebolt Integration Providers API
  slug: rebolt-integration-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebolt/openapi/rebolt-integration-providers-api-openapi.yml
- filename: rebolt-llm-proxy-api-openapi.yml
  format: yaml
  label: Rebolt LLM Proxy API
  slug: rebolt-llm-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebolt/openapi/rebolt-llm-proxy-api-openapi.yml
- filename: rebolt-project-databases-api-openapi.yml
  format: yaml
  label: Rebolt Project Databases API
  slug: rebolt-project-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebolt/openapi/rebolt-project-databases-api-openapi.yml
- filename: rebolt-projects-api-openapi.yml
  format: yaml
  label: Rebolt Projects API
  slug: rebolt-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebolt/openapi/rebolt-projects-api-openapi.yml
- filename: rebolt-sdk-api-openapi.yml
  format: yaml
  label: Rebolt SDK API
  slug: rebolt-sdk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebolt/openapi/rebolt-sdk-api-openapi.yml
- filename: rebolt-versions-api-openapi.yml
  format: yaml
  label: Rebolt Versions API
  slug: rebolt-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebolt/openapi/rebolt-versions-api-openapi.yml
consequence_counts:
  physical: 1
  read: 37
  write: 25
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Rebolt Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/projects/{project_id}/deployments/logs
operation_count: 63
overview: 'Rebolt exposes 63 API operations that an AI agent could call, of which 26 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 37 read, 25 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Rebolt
provider_slug: rebolt
slug: rebolt-agentic-access
source_filename: rebolt-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/rebolt-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 63\n  by_action_class:\n    connected: 37\n    acting: 26\n  by_consequence:\n    read: 37\n    write: 25\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /sdk/v1.0/manifest\n  method: get\n  operationId: get_sdk_manifest_sdk_v1_0_manifest_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sdk/v1.0/integrations/{provider_id}/credentials\n  method: get\n  operationId: get_integration_credentials_sdk_v1_0_integrations__provider_id__credentials_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sdk/v1.0/integrations/actions/run\n  method: post\n  operationId: run_action_sdk_v1_0_integrations_actions_run_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sdk/v1.0/files/{file_id}\n  method: get\n  operationId: get_file_info_sdk_v1_0_files__file_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sdk/v1.0/files/{file_id}\n  method: delete\n  operationId: delete_file_sdk_v1_0_files__file_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n     \
  \ max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sdk/v1.0/files/{file_id}/download\n  method: get\n  operationId: download_file_sdk_v1_0_files__file_id__download_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sdk/v1.0/files/{file_id}/download-url\n  method: get\n  operationId: get_download_url_sdk_v1_0_files__file_id__download_url_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sdk/v1.0/files/list\n  method: post\n  operationId: list_files_sdk_v1_0_files_list_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sdk/v1.0/files/upload\n  method: post\n  operationId:\
  \ upload_file_sdk_v1_0_files_upload_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sdk/v1.0/models\n  method: get\n  operationId: list_models_sdk_v1_0_models_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sdk/v1.0/chat/completions\n  method: post\n  operationId: chat_completions_sdk_v1_0_chat_completions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/me\n  method: get\n  operationId: me_api_v1_me_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/health\n  method: get\n  operationId: health_check_api_v1_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/\n  method: get\n  operationId: root_api_v1__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method: get\n  operationId: me_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_check_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /\n  method: get\n  operationId: root__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/integrations/providers/all\n  method: get\n  operationId: list_available_providers_api_v1_integrations_providers_all_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/integrations/providers/credentials/all\n  method: get\n  operationId: list_available_credentials_api_v1_integrations_providers_credentials_all_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/integrations/providers/actions/all\n  method: get\n  operationId: list_available_actions_api_v1_integrations_providers_actions_all_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/integrations/providers/triggers/all\n  method: get\n  operationId: list_available_triggers_api_v1_integrations_providers_triggers_all_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/integrations/credentials\n  method: get\n  operationId: list_credential_cards_api_v1_integrations_credentials_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/integrations/credentials\n  method: post\n  operationId: create_credential_api_v1_integrations_credentials_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/integrations/credentials/{credential_id}\n  method: get\n  operationId: get_credential_card_api_v1_integrations_credentials__credential_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/integrations/credentials/{credential_id}\n  method: patch\n  operationId: update_without_changing_secrets_api_v1_integrations_credentials__credential_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/integrations/credentials/{credential_id}\n  method: delete\n  operationId: delete_credential_api_v1_integrations_credentials__credential_id__delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/integrations/credentials/{credential_id}/secrets\n  method: get\n  operationId: get_credential_secrets_api_v1_integrations_credentials__credential_id__secrets_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/integrations/credentials/{credential_id}/secrets\n  method: patch\n  operationId: update_credential_secrets_api_v1_integrations_credentials__credential_id__secrets_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/integrations/credentials/{credential_id}/access-token\n  method: get\n  operationId: get_refreshed_access_token_api_v1_integrations_credentials__credential_id__access_token_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/integrations/credentials/{credential_id}/rbac\n  method: get\n  operationId: get_credential_rbac_api_v1_integrations_credentials__credential_id__rbac_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/integrations/credentials/{credential_id}/rbac\n  method: patch\n  operationId: modify_credential_rbac_api_v1_integrations_credentials__credential_id__rbac_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/integrations/credentials/oauth/callback\n  method: post\n  operationId: create_from_oauth_callback_api_v1_integrations_credentials_oauth_callback_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/integrations/credentials/{credential_id}/test\n  method: get\n  operationId: test_credential_api_v1_integrations_credentials__credential_id__test_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/api-keys\n  method: get\n  operationId: list_api_key_cards_api_v1_api_keys_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/api-keys\n  method: post\n  operationId: create_api_key_api_v1_api_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/api-keys/{api_key_id}\n  method: get\n  operationId: get_api_key_card_api_v1_api_keys__api_key_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/api-keys/{api_key_id}\n  method: patch\n  operationId: update_without_changing_secrets_api_v1_api_keys__api_key_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/api-keys/{api_key_id}\n  method: delete\n  operationId: delete_api_key_api_v1_api_keys__api_key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{project_id}/databases/creds\n  method: get\n  operationId: get_project_database_credentials_api_v1_projects__project_id__databases_creds_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects\n  method: get\n  operationId: list_project_cards_api_v1_projects_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects\n  method: post\n  operationId: create_project_api_v1_projects_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{project_id}\n  method: get\n  operationId: get_project_card_api_v1_projects__project_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{project_id}\n  method: patch\n  operationId: update_project_metadata_api_v1_projects__project_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{project_id}\n  method: delete\n  operationId: delete_project_api_v1_projects__project_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{project_id}/integrations\n  method: get\n  operationId: get_project_integrations_api_v1_projects__project_id__integrations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{project_id}/integrations\n  method: put\n  operationId: update_project_integration_api_v1_projects__project_id__integrations_put\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/init\n  method: post\n  operationId: init_project_api_v1_projects_init_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/init-salesforce\n  method: post\n  operationId: init_rebolt_salesforce_project_api_v1_projects_init_salesforce_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{project_id}/deployments\n  method: get\n  operationId: list_deployments_api_v1_projects__project_id__deployments_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{project_id}/deployments/logs\n  method: get\n  operationId: get_deployment_logs_api_v1_projects__project_id__deployments_logs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{project_id}/deployments/logs\n  method: post\n  operationId: record_deployment_logs_api_v1_projects__project_id__deployments_logs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n\
  \      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{project_id}/versions\n  method: get\n  operationId: list_project_versions_api_v1_projects__project_id__versions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{project_id}/versions/{project_version_id}\n  method: get\n  operationId: get_project_version_api_v1_projects__project_id__versions__project_version_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects/{project_id}/versions/{project_version_id}\n  method: patch\n  operationId: update_project_version_api_v1_projects__project_id__versions__project_version_id__patch\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/conversations\n  method: get\n  operationId: list_standalone_conversation_cards_api_v1_conversations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/conversations\n  method: post\n  operationId: create_standalone_conversation_api_v1_conversations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/conversations/project/{project_id}\n  method: get\n  operationId: list_conversation_cards_api_v1_conversations_project__project_id__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/conversations/{conversation_id}\n  method: get\n  operationId: get_conversation_api_v1_conversations__conversation_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/conversations/{conversation_id}\n  method: patch\n  operationId: update_conversation_api_v1_conversations__conversation_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/conversations/{conversation_id}\n  method: delete\n  operationId: delete_conversation_api_v1_conversations__conversation_id__delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/conversations/project\n  method: post\n  operationId: create_project_conversation_api_v1_conversations_project_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/projects/{project_id}/attachments\n  method: post\n  operationId: upload_attachment_api_v1_projects__project_id__attachments_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n \
  \     human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/attachments/{attachment_id}/download_url\n  method: get\n  operationId: get_attachment_signed_download_url_api_v1_attachments__attachment_id__download_url_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/rebolt/agentic-access/rebolt-agentic-access.yml
summary_line: 63 operations · 26 acting
tags:
- Company
- Artificial Intelligence
- Agents
- Aviation
- Aircraft Maintenance
- MRO
- Enterprise Operations
---
