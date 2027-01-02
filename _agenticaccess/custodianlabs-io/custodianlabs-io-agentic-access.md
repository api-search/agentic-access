---
acting_count: 60
action_class_counts:
  acting: 60
  connected: 17
api_specs:
- filename: custodianlabs-io-assistants-api-openapi.yml
  format: yaml
  label: Custodian Labs Assistants API
  slug: custodianlabs-io-assistants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-assistants-api-openapi.yml
- filename: custodianlabs-io-chat-api-openapi.yml
  format: yaml
  label: Custodian Labs Chat API
  slug: custodianlabs-io-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-chat-api-openapi.yml
- filename: custodianlabs-io-collections-api-openapi.yml
  format: yaml
  label: Custodian Labs Collections API
  slug: custodianlabs-io-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-collections-api-openapi.yml
- filename: custodianlabs-io-credentials-api-openapi.yml
  format: yaml
  label: Custodian Labs Credentials API
  slug: custodianlabs-io-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-credentials-api-openapi.yml
- filename: custodianlabs-io-custodian-ai-de-identification-api-api-openapi.yml
  format: yaml
  label: Custodian Labs Custodian AI De Identification API
  slug: custodianlabs-io-custodian-ai-de-identification-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-custodian-ai-de-identification-api-api-openapi.yml
- filename: custodianlabs-io-custodian-squads-api-openapi.yml
  format: yaml
  label: Custodian Labs Custodian Squads API
  slug: custodianlabs-io-custodian-squads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-custodian-squads-api-openapi.yml
- filename: custodianlabs-io-de-identification-api-openapi.yml
  format: yaml
  label: Custodian Labs De Identification API
  slug: custodianlabs-io-de-identification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-de-identification-api-openapi.yml
- filename: custodianlabs-io-deployments-api-openapi.yml
  format: yaml
  label: Custodian Labs Deployments API
  slug: custodianlabs-io-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-deployments-api-openapi.yml
- filename: custodianlabs-io-flow-builder-api-openapi.yml
  format: yaml
  label: Custodian Labs Flow Builder API
  slug: custodianlabs-io-flow-builder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-flow-builder-api-openapi.yml
- filename: custodianlabs-io-guards-api-openapi.yml
  format: yaml
  label: Custodian Labs Guards API
  slug: custodianlabs-io-guards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-guards-api-openapi.yml
- filename: custodianlabs-io-masking-api-openapi.yml
  format: yaml
  label: Custodian Labs Masking API
  slug: custodianlabs-io-masking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-masking-api-openapi.yml
- filename: custodianlabs-io-privacy-api-openapi.yml
  format: yaml
  label: Custodian Labs Privacy API
  slug: custodianlabs-io-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-privacy-api-openapi.yml
- filename: custodianlabs-io-rag-api-openapi.yml
  format: yaml
  label: Custodian Labs Rag API
  slug: custodianlabs-io-rag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-rag-api-openapi.yml
- filename: custodianlabs-io-security-admin-api-openapi.yml
  format: yaml
  label: Custodian Labs Security Admin API
  slug: custodianlabs-io-security-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-security-admin-api-openapi.yml
- filename: custodianlabs-io-system-api-openapi.yml
  format: yaml
  label: Custodian Labs System API
  slug: custodianlabs-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/custodianlabs-io/openapi/custodianlabs-io-system-api-openapi.yml
consequence_counts:
  physical: 6
  read: 17
  safety-critical: 1
  write: 53
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Custodian Labs Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/admin/security/subjects/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/agent-teams/{team_id}/deploy
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/ai
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/apps/deploy
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v1/apps/{app_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/apps/{app_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/assistants/{assistant_id}/deploy
operation_count: 77
overview: 'Custodian Labs exposes 77 API operations that an AI agent could call, of which 60 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read, 53 write, 6 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Custodian Labs
provider_slug: custodianlabs-io
slug: custodianlabs-io-agentic-access
source_filename: custodianlabs-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/custodianlabs-io-guardian-layer-openapi.yml, openapi/custodianlabs-io-platform-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 77\n  by_action_class:\n    acting: 60\n    connected: 17\n  by_consequence:\n    write: 53\n    read: 17\n    physical: 6\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v1/deidentify/text\n  method: post\n  operationId: deidentify_text_api_v1_deidentify_text_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/v1/deidentify/text/proprietary/outputs\n  method: post\n  operationId: deidentify_text_proprietary_outputs_api_v1_deidentify_text_proprietary_outputs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/deidentify/text/proprietary/outputs/csv\n  method: post\n  operationId: deidentify_csv_proprietary_api_v1_deidentify_text_proprietary_outputs_csv_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/deidentify/text/proprietary/outputs/docx\n  method: post\n  operationId:\
  \ deidentify_docx_proprietary_api_v1_deidentify_text_proprietary_outputs_docx_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/deidentify/text/proprietary/outputs/pdf\n  method: post\n  operationId: deidentify_pdf_proprietary_api_v1_deidentify_text_proprietary_outputs_pdf_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/deidentify/text/proprietary/outputs/txt\n  method: post\n  operationId: deidentify_txt_proprietary_api_v1_deidentify_text_proprietary_outputs_txt_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/guard/input\n  method: post\n  operationId: guard_input_api_v1_guard_input_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/guard/output\n  method: post\n  operationId: guard_output_api_v1_guard_output_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/mask\n\
  \  method: post\n  operationId: mask_api_v1_mask_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/mask/file\n  method: post\n  operationId: mask_file_api_v1_mask_file_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /\n  method: get\n  operationId: health__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health\n  method: get\n  operationId: health_v1_health_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/apps/{app_id}/public-title\n  method: post\n  operationId: public_generate_title_v1_apps__app_id__public_title_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/team-apps/{team_app_id}/public-title\n  method: post\n  operationId: public_generate_team_title_v1_team_apps__team_app_id__public_title_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/{app_id}/public-chat\n  method: post\n\
  \  operationId: public_chat_v1_apps__app_id__public_chat_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/{app_id}/public-chat/validate\n  method: post\n  operationId: validate_public_chat_access_v1_apps__app_id__public_chat_validate_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/team-apps/{team_app_id}/public-chat\n  method: post\n  operationId: public_team_chat_v1_team_apps__team_app_id__public_chat_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n  \
  \    - abnormal\n      - high-value\n    audit: required\n- path: /v1/team-apps/{team_app_id}/public-chat/validate\n  method: post\n  operationId: validate_public_team_chat_access_v1_team_apps__team_app_id__public_chat_validate_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/team-apps/{team_app_id}/public-chat/stream\n  method: post\n  operationId: public_team_chat_stream_v1_team_apps__team_app_id__public_chat_stream_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/privacy/check\n  method: post\n  operationId: check_personal_details_v1_privacy_check_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/assistants\n  method: post\n  operationId: create_assistant_v1_assistants_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/assistants/{assistant_id}\n  method: put\n  operationId: update_assistant_v1_assistants__assistant_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/assistants/{assistant_id}/examples\n\
  \  method: post\n  operationId: add_examples_v1_assistants__assistant_id__examples_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/assistants/{assistant_id}/data-sources/files\n  method: post\n  operationId: add_data_source_file_v1_assistants__assistant_id__data_sources_files_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/assistants/{assistant_id}/data-sources\n  method: get\n  operationId: list_data_sources_v1_assistants__assistant_id__data_sources_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/assistants/{assistant_id}/credentials/email\n  method: put\n  operationId: set_email_credential_v1_assistants__assistant_id__credentials_email_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/assistants/{assistant_id}/credentials/email\n  method: get\n  operationId: get_email_credential_v1_assistants__assistant_id__credentials_email_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/assistants/{assistant_id}/credentials/email\n  method: delete\n  operationId: delete_email_credential_v1_assistants__assistant_id__credentials_email_delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/assistants/{assistant_id}/credentials/slack\n  method: put\n  operationId: set_slack_credential_v1_assistants__assistant_id__credentials_slack_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/assistants/{assistant_id}/credentials/slack\n  method: get\n  operationId: get_slack_credential_v1_assistants__assistant_id__credentials_slack_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/assistants/{assistant_id}/credentials/slack\n  method: delete\n  operationId: delete_slack_credential_v1_assistants__assistant_id__credentials_slack_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/assistants/{assistant_id}/credentials/jira\n  method: put\n  operationId: set_jira_credential_v1_assistants__assistant_id__credentials_jira_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/assistants/{assistant_id}/credentials/jira\n  method: get\n  operationId: get_jira_credential_v1_assistants__assistant_id__credentials_jira_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/assistants/{assistant_id}/credentials/jira\n  method: delete\n  operationId: delete_jira_credential_v1_assistants__assistant_id__credentials_jira_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/assistants/{assistant_id}/deploy\n  method: post\n  operationId: deploy_assistant_v1_assistants__assistant_id__deploy_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent-teams\n  method: post\n  operationId: create_agent_team_v1_agent_teams_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent-teams/{team_id}\n  method: get\n  operationId: get_agent_team_v1_agent_teams__team_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent-teams/{team_id}\n  method: put\n  operationId: update_agent_team_v1_agent_teams__team_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent-teams/{team_id}\n  method: delete\n  operationId: delete_agent_team_v1_agent_teams__team_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/ai\n  method: delete\n  operationId: delete_all_ai_v1_ai_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent-teams/{team_id}/agents/{agent_name}/data-sources/files\n  method: post\n  operationId: add_team_agent_data_source_file_v1_agent_teams__team_id__agents__agent_name__data_sources_files_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent-teams/{team_id}/agents/{agent_name}/data-sources\n  method: get\n  operationId: list_team_agent_data_sources_v1_agent_teams__team_id__agents__agent_name__data_sources_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent-teams/{team_id}/agents/{agent_name}/examples\n  method: post\n  operationId: add_team_agent_examples_v1_agent_teams__team_id__agents__agent_name__examples_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent-teams/{team_id}/agents/{agent_name}/credentials/email\n  method: put\n  operationId: set_team_agent_email_credential_v1_agent_teams__team_id__agents__agent_name__credentials_email_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent-teams/{team_id}/agents/{agent_name}/credentials/email\n  method: get\n  operationId: get_team_agent_email_credential_v1_agent_teams__team_id__agents__agent_name__credentials_email_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent-teams/{team_id}/agents/{agent_name}/credentials/email\n  method: delete\n  operationId:\
  \ delete_team_agent_email_credential_v1_agent_teams__team_id__agents__agent_name__credentials_email_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent-teams/{team_id}/agents/{agent_name}/credentials/slack\n  method: put\n  operationId: set_team_agent_slack_credential_v1_agent_teams__team_id__agents__agent_name__credentials_slack_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent-teams/{team_id}/agents/{agent_name}/credentials/slack\n  method: get\n  operationId: get_team_agent_slack_credential_v1_agent_teams__team_id__agents__agent_name__credentials_slack_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent-teams/{team_id}/agents/{agent_name}/credentials/slack\n  method: delete\n  operationId: delete_team_agent_slack_credential_v1_agent_teams__team_id__agents__agent_name__credentials_slack_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent-teams/{team_id}/agents/{agent_name}/credentials/jira\n  method: put\n  operationId: set_team_agent_jira_credential_v1_agent_teams__team_id__agents__agent_name__credentials_jira_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent-teams/{team_id}/agents/{agent_name}/credentials/jira\n  method: get\n  operationId: get_team_agent_jira_credential_v1_agent_teams__team_id__agents__agent_name__credentials_jira_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent-teams/{team_id}/agents/{agent_name}/credentials/jira\n  method: delete\n  operationId: delete_team_agent_jira_credential_v1_agent_teams__team_id__agents__agent_name__credentials_jira_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent-teams/{team_id}/deploy\n  method: post\n\
  \  operationId: deploy_agent_team_v1_agent_teams__team_id__deploy_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections\n  method: get\n  operationId: list_collections_v1_collections_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/collections\n  method: post\n  operationId: create_collection_v1_collections_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/collections/{name}\n  method: patch\n  operationId: rename_collection_v1_collections__name__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/collections/{name}\n  method: delete\n  operationId: delete_collection_v1_collections__name__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/team-apps/{team_app_id}/collection\n  method: put\n  operationId: move_team_app_collection_v1_team_apps__team_app_id__collection_put\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/deploy\n  method: post\n  operationId: create_and_deploy_v1_apps_deploy_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/{app_id}\n  method: patch\n  operationId: update_app_v1_apps__app_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/{app_id}\n  method: delete\n  operationId: delete_app_v1_apps__app_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/team-apps/{team_app_id}\n  method: patch\n  operationId: update_team_app_v1_team_apps__team_app_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/team-apps/{team_app_id}\n  method: delete\n  operationId: delete_team_app_v1_team_apps__team_app_id__delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/{app_id}/chat\n  method: post\n  operationId: chat_v1_apps__app_id__chat_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/apps/{app_id}/title\n  method: post\n  operationId: generate_title_v1_apps__app_id__title_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n    \
  \  - high-value\n    audit: required\n- path: /v1/prompt/enhance\n  method: post\n  operationId: enhance_prompt_v1_prompt_enhance_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/prompt/build-flow\n  method: post\n  operationId: build_flow_v1_prompt_build_flow_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/team-apps/{team_app_id}/title\n  method: post\n  operationId: generate_team_title_v1_team_apps__team_app_id__title_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/team-apps/{team_app_id}/chat\n  method: post\n  operationId: team_chat_v1_team_apps__team_app_id__chat_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/team-apps/{team_app_id}/chat/stream\n  method: post\n  operationId: team_chat_stream_v1_team_apps__team_app_id__chat_stream_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/admin/security/reviews\n  method: get\n  operationId: list_reviews_v1_admin_security_reviews_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/security/reviews/{review_id}\n  method: get\n  operationId: get_review_v1_admin_security_reviews__review_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/security/reviews/{review_id}/decision\n  method: post\n  operationId: decide_review_v1_admin_security_reviews__review_id__decision_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/security/reviews/{review_id}/evidence\n\
  \  method: post\n  operationId: open_evidence_v1_admin_security_reviews__review_id__evidence_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/security/reviews/{review_id}/report\n  method: post\n  operationId: incident_report_v1_admin_security_reviews__review_id__report_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/security/subjects\n  method: get\n  operationId: list_subjects_v1_admin_security_subjects_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/security/subjects/revoke\n  method: post\n  operationId: revoke_subject_v1_admin_security_subjects_revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/custodianlabs-io/agentic-access/custodianlabs-io-agentic-access.yml
summary_line: 77 operations · 60 acting · 1 human-in-the-loop
tags:
- Company
- AI Agents
- Artificial Intelligence
- Multi-Agent
- Privacy
- PII
- De-Identification
- RAG
- MCP
- LLM
---
