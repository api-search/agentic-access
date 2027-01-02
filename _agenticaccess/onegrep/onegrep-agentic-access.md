---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 43
api_specs:
- filename: onegrep-account-api-openapi.yml
  format: yaml
  label: OneGrep Account API
  slug: onegrep-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-account-api-openapi.yml
- filename: onegrep-ai-txt-api-openapi.yml
  format: yaml
  label: OneGrep Ai.txt API
  slug: onegrep-ai-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-ai-txt-api-openapi.yml
- filename: onegrep-audit-api-openapi.yml
  format: yaml
  label: OneGrep Audit API
  slug: onegrep-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-audit-api-openapi.yml
- filename: onegrep-flags-api-openapi.yml
  format: yaml
  label: OneGrep Flags API
  slug: onegrep-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-flags-api-openapi.yml
- filename: onegrep-health-api-openapi.yml
  format: yaml
  label: OneGrep Health API
  slug: onegrep-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-health-api-openapi.yml
- filename: onegrep-integrations-api-openapi.yml
  format: yaml
  label: OneGrep Integrations API
  slug: onegrep-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-integrations-api-openapi.yml
- filename: onegrep-policies-api-openapi.yml
  format: yaml
  label: OneGrep Policies API
  slug: onegrep-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-policies-api-openapi.yml
- filename: onegrep-providers-api-openapi.yml
  format: yaml
  label: OneGrep Providers API
  slug: onegrep-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-providers-api-openapi.yml
- filename: onegrep-sdk-api-openapi.yml
  format: yaml
  label: OneGrep SDK API
  slug: onegrep-sdk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-sdk-api-openapi.yml
- filename: onegrep-search-api-openapi.yml
  format: yaml
  label: OneGrep Search API
  slug: onegrep-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-search-api-openapi.yml
- filename: onegrep-secrets-api-openapi.yml
  format: yaml
  label: OneGrep Secrets API
  slug: onegrep-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-secrets-api-openapi.yml
- filename: onegrep-servers-api-openapi.yml
  format: yaml
  label: OneGrep Servers API
  slug: onegrep-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-servers-api-openapi.yml
- filename: onegrep-strategy-api-openapi.yml
  format: yaml
  label: OneGrep Strategy API
  slug: onegrep-strategy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-strategy-api-openapi.yml
- filename: onegrep-toolprints-api-openapi.yml
  format: yaml
  label: OneGrep Toolprints API
  slug: onegrep-toolprints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-toolprints-api-openapi.yml
- filename: onegrep-tools-api-openapi.yml
  format: yaml
  label: OneGrep Tools API
  slug: onegrep-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-tools-api-openapi.yml
consequence_counts:
  read: 43
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: OneGrep Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 64
overview: 'OneGrep exposes 64 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 43 read and 21 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: OneGrep
provider_slug: onegrep
slug: onegrep-agentic-access
source_filename: onegrep-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/onegrep-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 64\n  by_action_class:\n    connected: 43\n    acting: 21\n  by_consequence:\n    read: 43\n    write: 21\n  human_in_the_loop_required: 0\noperations:\n- path: /ai.txt\n  method: get\n  operationId: get_ai_documentation_ai_txt_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/account/\n  method: delete\n  operationId: delete_account_api_v1_account__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/account/\n  method: get\n  operationId: get_account_information_api_v1_account__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/account/\n  method: post\n  operationId: create_account_api_v1_account__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/account/api-key\n  method: get\n  operationId: get_api_key_api_v1_account_api_key_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v1/account/auth/status\n  method: get\n  operationId: get_auth_status_api_v1_account_auth_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/account/invitation-code\n  method: post\n  operationId: create_account_by_invitation_api_v1_account_invitation_code_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/account/service-token\n  method: get\n  operationId: get_service_token_api_v1_account_service_token_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/account/service-token\n  method: post\n \
  \ operationId: rotate_service_token_api_v1_account_service_token_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/audit/\n  method: get\n  operationId: get_audit_logs_api_v1_audit__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/flags/\n  method: get\n  operationId: get_all_flags_api_v1_flags__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/integrations/\n  method: get\n  operationId: list_integrations_api_v1_integrations__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/integrations/{integration_name}/tools\n  method: get\n  operationId: get_integration_tools_api_v1_integrations__integration_name__tools_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/integrations/{integration_name}/tools/custom/tags\n  method: post\n  operationId: upsert_multiple_tool_custom_tags_api_v1_integrations__integration_name__tools_custom_tags_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/integrations/{integration_name}/tools/{tool_name}\n  method: get\n  operationId: get_tool_details_api_v1_integrations__integration_name__tools__tool_name__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/integrations/{integration_name}/tools/{tool_name}/custom/tags\n  method: delete\n  operationId: delete_tool_custom_tags_api_v1_integrations__integration_name__tools__tool_name__custom_tags_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/integrations/{integration_name}/tools/{tool_name}/custom/tags\n  method: post\n  operationId: upsert_tool_custom_tags_api_v1_integrations__integration_name__tools__tool_name__custom_tags_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/policies/\n  method: get\n  operationId: get_all_policies_api_v1_policies__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/policies/\n  method: post\n  operationId: create_policy_api_v1_policies__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/policies/approvals\n  method: get\n  operationId: get_approval_requests_api_v1_policies_approvals_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1/policies/resources/check\n  method: get\n  operationId: check_resource_access_get_api_v1_policies_resources_check_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/policies/resources/check\n  method: post\n  operationId: check_resource_access_api_v1_policies_resources_check_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/policies/resources/{resource_name}/approval\n  method: get\n  operationId: check_resource_for_approval_api_v1_policies_resources__resource_name__approval_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v1/policies/{policy_id}\n  method: get\n  operationId: get_policy_api_v1_policies__policy_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/policies/{policy_id}\n  method: put\n  operationId: update_policy_api_v1_policies__policy_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/policies/{policy_id}/{audit_id}/status\n  method: post\n  operationId: check_policy_status_api_v1_policies__policy_id___audit_id__status_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/providers/\n  method: get\n  operationId: list_providers_api_v1_providers__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/providers/{provider_id}\n  method: get\n  operationId: get_provider_api_v1_providers__provider_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/providers/{provider_id}/servers\n  method: get\n  operationId: get_servers_api_v1_providers__provider_id__servers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/providers/{provider_id}/sync\n  method: post\n  operationId: sync_provider_api_v1_providers__provider_id__sync_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sdk/initialize\n  method: get\n  operationId: initialize_api_v1_sdk_initialize_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sdk/service-token\n  method: get\n  operationId: get_service_token_api_v1_sdk_service_token_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search/reindex\n  method: post\n  operationId: reindex_api_v1_search_reindex_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n   \
  \ token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/search/reindex/toolprints\n  method: post\n  operationId: reindex_toolprints_api_v1_search_reindex_toolprints_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/search/reindex/tools\n  method: post\n  operationId: reindex_tools_api_v1_search_reindex_tools_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/search/toolprints\n\
  \  method: post\n  operationId: search_toolprints_api_v1_search_toolprints_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search/toolprints/recommendation\n  method: post\n  operationId: get_toolprint_recommendation_api_v1_search_toolprints_recommendation_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search/tools\n  method: post\n  operationId: search_tools_api_v1_search_tools_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/secrets/\n  method: get\n  operationId: get_secrets_api_v1_secrets__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v1/secrets/{secret_name}\n  method: get\n  operationId: get_secret_api_v1_secrets__secret_name__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/secrets/{secret_name}\n  method: put\n  operationId: upsert_secret_api_v1_secrets__secret_name__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/servers/\n  method: get\n  operationId: list_servers_api_v1_servers__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/servers/{server_id}\n  method: get\n  operationId: get_server_api_v1_servers__server_id__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/servers/{server_id}/client\n  method: get\n  operationId: get_server_client_api_v1_servers__server_id__client_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/servers/{server_id}/properties\n  method: get\n  operationId: get_server_properties_api_v1_servers__server_id__properties_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/servers/{server_id}/properties/{key}\n  method: patch\n  operationId: patch_server_properties_api_v1_servers__server_id__properties__key__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/strategy/\n  method: post\n  operationId: get_strategy_api_v1_strategy__post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/strategy/fake\n  method: post\n  operationId: create_fake_recipes_api_v1_strategy_fake_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/toolprints/\n  method: post\n  operationId: create_toolprint_api_v1_toolprints__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/toolprints/.well-known/ai.txt\n  method: get\n  operationId: get_toolprint_instructions_api_v1_toolprints__well_known_ai_txt_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/toolprints/.well-known/schema\n  method: get\n  operationId: get_toolprint_schema_api_v1_toolprints__well_known_schema_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/toolprints/.well-known/template\n  method: get\n  operationId: get_toolprint_template_api_v1_toolprints__well_known_template_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/toolprints/json\n  method: post\n  operationId: create_toolprint_json_api_v1_toolprints_json_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/toolprints/validate\n  method: post\n  operationId: validate_toolprint_api_v1_toolprints_validate_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/toolprints/validate/json\n  method: post\n  operationId: validate_toolprint_json_api_v1_toolprints_validate_json_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/toolprints/validate/yaml\n\
  \  method: post\n  operationId: validate_toolprint_yaml_api_v1_toolprints_validate_yaml_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/toolprints/yaml\n  method: post\n  operationId: create_toolprint_yaml_api_v1_toolprints_yaml_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/toolprints/{toolprint_id}\n  method: get\n  operationId: get_toolprint_api_v1_toolprints__toolprint_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/\n  method: get\n  operationId: list_tools_api_v1_tools__get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/resources/batch\n  method: post\n  operationId: get_tool_resources_batch_api_v1_tools_resources_batch_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/{tool_id}\n  method: get\n  operationId: get_tool_api_v1_tools__tool_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/{tool_id}/properties\n  method: get\n  operationId: get_tool_properties_api_v1_tools__tool_id__properties_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/{tool_id}/resource\n  method: get\n  operationId: get_tool_resource_api_v1_tools__tool_id__resource_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/onegrep/agentic-access/onegrep-agentic-access.yml
summary_line: 64 operations · 21 acting
tags:
- Company
- AI Agents
- MCP
- Tool Selection
- Developer Tools
- DevOps
- SDK
- Semantic Search
---
