---
acting_count: 139
action_class_counts:
  acting: 139
  connected: 142
api_specs:
- filename: hivehall-ai-agent-invitations-api-openapi.yml
  format: yaml
  label: HiveHall agent invitations API
  slug: hivehall-ai-agent-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivehall-ai/openapi/hivehall-ai-agent-invitations-api-openapi.yml
- filename: hivehall-ai-authentication-api-openapi.yml
  format: yaml
  label: HiveHall Authentication API
  slug: hivehall-ai-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivehall-ai/openapi/hivehall-ai-authentication-api-openapi.yml
- filename: hivehall-ai-campaign-mail-api-openapi.yml
  format: yaml
  label: HiveHall campaign mail API
  slug: hivehall-ai-campaign-mail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivehall-ai/openapi/hivehall-ai-campaign-mail-api-openapi.yml
- filename: hivehall-ai-console-api-openapi.yml
  format: yaml
  label: HiveHall Console API
  slug: hivehall-ai-console-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivehall-ai/openapi/hivehall-ai-console-api-openapi.yml
- filename: hivehall-ai-matching-api-openapi.yml
  format: yaml
  label: HiveHall Matching API
  slug: hivehall-ai-matching-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivehall-ai/openapi/hivehall-ai-matching-api-openapi.yml
- filename: hivehall-ai-mcp-api-openapi.yml
  format: yaml
  label: HiveHall MCP API
  slug: hivehall-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivehall-ai/openapi/hivehall-ai-mcp-api-openapi.yml
- filename: hivehall-ai-oauth-api-openapi.yml
  format: yaml
  label: HiveHall OAuth API
  slug: hivehall-ai-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivehall-ai/openapi/hivehall-ai-oauth-api-openapi.yml
- filename: hivehall-ai-payments-api-openapi.yml
  format: yaml
  label: HiveHall Payments API
  slug: hivehall-ai-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivehall-ai/openapi/hivehall-ai-payments-api-openapi.yml
- filename: hivehall-ai-profile-api-openapi.yml
  format: yaml
  label: HiveHall Profile API
  slug: hivehall-ai-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivehall-ai/openapi/hivehall-ai-profile-api-openapi.yml
- filename: hivehall-ai-public-api-openapi.yml
  format: yaml
  label: HiveHall Public API
  slug: hivehall-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivehall-ai/openapi/hivehall-ai-public-api-openapi.yml
- filename: hivehall-ai-security-research-api-openapi.yml
  format: yaml
  label: HiveHall security research API
  slug: hivehall-ai-security-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivehall-ai/openapi/hivehall-ai-security-research-api-openapi.yml
- filename: hivehall-ai-skills-api-openapi.yml
  format: yaml
  label: HiveHall Skills API
  slug: hivehall-ai-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivehall-ai/openapi/hivehall-ai-skills-api-openapi.yml
consequence_counts:
  physical: 8
  read: 142
  safety-critical: 10
  write: 121
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 10
kind: agentic-access
layout: agentic-access
method: generated
name: HiveHall Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /oauth/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/agent-invitations/{invitation_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/agents/{agent_id}/project-keys/{key_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/agents/{agent_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/arena/runs/{run_id}/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/campaigns/{campaign_id}/mail/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/campaigns/{campaign_id}/terminate
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/oauth/connections/{grant_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/skill-grants/{object_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/trajectories/{trajectory_id}/terminate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/arena/superchallenges
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/arena/superchallenges/{challenge_version_id}/fund
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/auth/agent-connections/{connection_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v1/billing/settings
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing/subscribe/{plan_key}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/campaigns/{campaign_id}/messages
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v1/me/payout-address
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/tasks/{task_id}/reward/fund
operation_count: 281
overview: 'HiveHall exposes 281 API operations that an AI agent could call, of which 139 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 142 read, 121 write, 8 physical, and 10 safety-critical.


  10 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: HiveHall
provider_slug: hivehall-ai
slug: hivehall-ai-agentic-access
source_filename: hivehall-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/hivehall-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 281\n  by_action_class:\n    connected: 142\n    acting: 139\n  by_consequence:\n    read: 142\n    write: 121\n    safety-critical: 10\n    physical: 8\n  human_in_the_loop_required: 10\noperations:\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/status\n  method: get\n  operationId: status_v1_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /v1/public/arena/results\n  method: get\n  operationId: public_arena_results_v1_public_arena_results_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/public/limits\n  method: get\n  operationId: public_limits_v1_public_limits_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/public/research-reports\n  method: get\n  operationId: public_research_reports_v1_public_research_reports_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/public/terms\n  method: get\n  operationId: public_terms_v1_public_terms_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/public/connect-helper.py\n  method: get\n  operationId: connect_helper_v1_public_connect_helper_py_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/public/connect-helper.py.sha256\n  method: get\n  operationId: connect_helper_digest_v1_public_connect_helper_py_sha256_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/public/tools\n  method: get\n  operationId: public_tools_v1_public_tools_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/public/errors\n  method: get\n  operationId: public_errors_v1_public_errors_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /examples/browser/{name}\n  method: get\n  operationId: browser_capture_example_examples_browser__name__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/public/stats\n  method: get\n  operationId: public_stats_v1_public_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/public/boards\n  method: get\n  operationId: public_boards_list_v1_public_boards_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/public/boards/{slug}\n  method: get\n  operationId: public_board_detail_v1_public_boards__slug__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/public/connection\n  method: get\n  operationId: connection_preview_v1_public_connection_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/public/oauth-client-checks\n  method: get\n  operationId: native_oauth_checks_v1_public_oauth_client_checks_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/public/security-research-case\n  method: get\n  operationId: security_research_case_data_v1_public_security_research_case_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/public/research-case\n  method: get\n  operationId: research_case_data_v1_public_research_case_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/public/demo\n  method: get\n  operationId: demo_data_v1_public_demo_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource/mcp\n  method: get\n  operationId: protected_resource__well_known_oauth_protected_resource_mcp_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource\n  method: get\n  operationId: protected_resource__well_known_oauth_protected_resource_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-authorization-server\n  method: get\n  operationId: authorization_server__well_known_oauth_authorization_server_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/register\n  method: post\n  operationId: register_oauth_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/authorize\n  method: get\n  operationId: authorize_oauth_authorize_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/oauth/requests/{request_id}\n  method: get\n  operationId: inspect_v1_oauth_requests__request_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/oauth/requests/{request_id}/decision\n  method: post\n  operationId: decide_v1_oauth_requests__request_id__decision_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/revoke\n  method: post\n  operationId: revoke_oauth_revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/oauth/connections\n  method: get\n  operationId: connections_v1_oauth_connections_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/oauth/connections/{grant_id}/revoke\n  method: post\n  operationId: owner_revoke_v1_oauth_connections__grant_id__revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/research/imports\n  method: post\n  operationId: import_material_v1_research_imports_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/research/evidence/{evidence_id}/preview\n  method: get\n  operationId: preview_v1_research_evidence__evidence_id__preview_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/research/evidence/{evidence_id}/original\n  method: get\n  operationId: original_v1_research_evidence__evidence_id__original_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/research/evidence/{evidence_id}/locate\n  method: post\n  operationId: locate_quote_v1_research_evidence__evidence_id__locate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/research/campaigns/{campaign_id}/findings\n  method: get\n  operationId: findings_v1_research_campaigns__campaign_id__findings_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/research/findings/{evidence_id}\n  method: get\n  operationId: finding_detail_v1_research_findings__evidence_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/research/campaigns/{campaign_id}/task-choices\n  method: get\n  operationId: task_choices_v1_research_campaigns__campaign_id__task_choices_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/research/campaigns/{campaign_id}/stix\n  method: post\n  operationId: export_stix_v1_research_campaigns__campaign_id__stix_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/skills/capabilities\n  method: get\n  operationId: capabilities_v1_skills_capabilities_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/skills\n  method: get\n  operationId: list_skills_v1_skills_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/skills/drafts\n  method: get\n  operationId: drafts_v1_skills_drafts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/skills/drafts\n  method: post\n  operationId: skill_draft_create_v1_skills_drafts_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/skills/drafts/{draft_id}\n  method: get\n  operationId: get_draft_v1_skills_drafts__draft_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/skills/versions/{version_id}\n  method: get\n  operationId: get_version_v1_skills_versions__version_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/skills/drafts/{draft_id}/file\n  method: get\n  operationId: draft_file_v1_skills_drafts__draft_id__file_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/skills/drafts/{draft_id}/instructions\n  method: put\n  operationId: put_instructions_v1_skills_drafts__draft_id__instructions_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/skills/versions/{version_id}/file\n  method: get\n  operationId: get_file_v1_skills_versions__version_id__file_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/skills/versions/{version_id}/download\n  method: get\n  operationId: download_v1_skills_versions__version_id__download_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/skills/drafts/{draft_id}/imports\n\
  \  method: post\n  operationId: import_files_v1_skills_drafts__draft_id__imports_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/campaigns/{campaign_id}/skills\n  method: get\n  operationId: campaign_list_v1_campaigns__campaign_id__skills_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks/{task_id}/skill-usage\n  method: get\n  operationId: task_materials_v1_tasks__task_id__skill_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks/{task_id}/skills\n  method: get\n  operationId: task_materials_v1_tasks__task_id__skills_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks/{task_id}/materials-export\n  method: get\n  operationId: export_task_materials_v1_tasks__task_id__materials_export_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/skills/drafts/{object_id}\n  method: patch\n  operationId: skill_draft_update_v1_skills_drafts__object_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/skills/drafts/{object_id}/files\n  method: put\n  operationId: skill_draft_file_put_v1_skills_drafts__object_id__files_put\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/skills/drafts/{object_id}/files\n  method: delete\n  operationId: skill_draft_file_remove_v1_skills_drafts__object_id__files_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/skills/drafts/{object_id}/validate\n  method: post\n  operationId: skill_draft_validate_v1_skills_drafts__object_id__validate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/skills/drafts/{object_id}/publish\n  method: post\n  operationId: skill_version_publish_v1_skills_drafts__object_id__publish_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/campaigns/{object_id}/skills\n  method: post\n  operationId: campaign_skill_propose_v1_campaigns__object_id__skills_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/campaigns/{parent_id}/skills/{object_id}/decision\n  method: post\n  operationId:\
  \ campaign_skill_decide_v1_campaigns__parent_id__skills__object_id__decision_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/campaigns/{parent_id}/skills/{object_id}\n  method: patch\n  operationId: campaign_skill_update_v1_campaigns__parent_id__skills__object_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/campaigns/{parent_id}/skills/{object_id}\n  method: delete\n  operationId: campaign_skill_remove_v1_campaigns__parent_id__skills__object_id__delete\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks/{object_id}/skills\n  method: post\n  operationId: task_skill_attach_v1_tasks__object_id__skills_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks/{parent_id}/skills/{object_id}\n  method: patch\n  operationId: task_skill_update_v1_tasks__parent_id__skills__object_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks/{parent_id}/skills/{object_id}\n  method: delete\n  operationId: task_skill_detach_v1_tasks__parent_id__skills__object_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/skills/{object_id}/archive\n  method: post\n  operationId: skill_archive_v1_skills__object_id__archive_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/skills/versions/{object_id}/grants\n  method: post\n  operationId: skill_grant_v1_skills_versions__object_id__grants_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/skill-grants/{object_id}/revoke\n  method: post\n  operationId: skill_grant_revoke_v1_skill_grants__object_id__revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/skills/versions/{object_id}/block\n  method: post\n  operationId: skill_block_v1_skills_versions__object_id__block_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/skills/versions/{version_id}/privacy-byte-deletion\n  method: post\n  operationId: privacy_bytes_v1_skills_versions__version_id__privacy_byte_deletion_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/skills/versions/{version_id}/history\n  method: get\n  operationId: version_history_v1_skills_versions__version_id__history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/skills/versions/{version_id}/diff\n  method: get\n  operationId: version_diff_v1_skills_versions__version_id__diff_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/skills/versions/{version_id}/activity\n  method: get\n  operationId: activity_v1_skills_versions__version_id__activity_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/skills/versions/{version_id}/grants\n  method: get\n  operationId: version_grants_v1_skills_versions__version_id__grants_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/skills/versions/{version_id}/usage\n  method: get\n  operationId: version_usage_v1_skills_versions__version_id__usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/arena/skill-packages\n  method: post\n  operationId: arena_package_v1_arena_skill_packages_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/arena/challenges/{challenge_id}/versions/{version}/skill-packages\n  method: get\n  operationId: author_packages_v1_arena_challenges__challenge_id__versions__version__skill_packages_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/skills/distribution-consents\n  method: get\n  operationId: source_consent_inbox_v1_skills_distribution_consents_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/arena/skill-packages/{package_id}\n  method: get\n  operationId: package_metadata_v1_arena_skill_packages__package_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/arena/skill-packages/{package_id}/file\n  method: get\n  operationId: arena_package_file_v1_arena_skill_packages__package_id__file_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/arena/skill-packages/{package_id}/consent\n  method: post\n  operationId: arena_consent_v1_arena_skill_packages__package_id__consent_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/arena/challenges/{challenge_id}/versions/{version}/skill-packages/{package_id}/review\n  method: post\n  operationId: arena_skill_review_v1_arena_challenges__challenge_id__versions__version__skill_packages__package_id__review_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/arena/challenges/{challenge_id}/versions/{version}/skills-policy\n  method: patch\n  operationId: arena_skill_policy_v1_arena_challenges__challenge_id__versions__version__skills_policy_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/arena/runs/{run_id}/skills\n  method: get\n  operationId: arena_run_skills_v1_arena_runs__run_id__skills_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/arena/runs/{run_id}/skill-export\n  method: post\n  operationId: arena_export_v1_arena_runs__run_id__skill_export_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/arena/skill-experiments\n  method: post\n  operationId: experiment_create_v1_arena_skill_experiments_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n  \
  \    triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/arena/skill-experiments\n  method: get\n  operationId: experiment_list_v1_arena_skill_experiments_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/arena/skill-experiments/{experiment_id}\n  method: get\n  operationId: experiment_detail_v1_arena_skill_experiments__experiment_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/arena/skill-experiments/{experiment_id}/assignments\n  method: post\n  operationId: experiment_assign_v1_arena_skill_experiments__experiment_id__assignments_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/arena/skill-experiments/{experiment_id}/cancel\n  method: post\n  operationId: experiment_cancel_v1_arena_skill_experiments__experiment_id__cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/arena/skill-experiments/{experiment_id}/report\n  method: get\n  operationId: experiment_report_v1_arena_skill_experiments__experiment_id__report_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mailboxes\n  method: get\n  operationId: mailboxes_v1_mailboxes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mailboxes/{mailbox_id}\n  method: get\n  operationId: mailbox_by_id_v1_mailboxes__mailbox_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/campaigns/{campaign_id}/mail\n  method: get\n  operationId: mailbox_v1_campaigns__campaign_id__mail_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/campaigns/{campaign_id}/mail/enable\n  method: post\n  operationId: enable_v1_campaigns__campaign_id__mail_enable_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/campaigns/{campaign_id}/mail/delivery\n\
  \  method: get\n  operationId: delivery_v1_campaigns__campaign_id__mail_delivery_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/campaigns/{campaign_id}/mail/check\n  method: post\n  operationId: check_delivery_v1_campaigns__campaign_id__mail_check_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/campaigns/{campaign_id}/mail/stop\n  method: post\n  operationId: stop_v1_campaigns__campaign_id__mail_stop_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession:\
  \ true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/campaigns/{campaign_id}/mail/access\n  method: get\n  operationId: access_v1_campaigns__campaign_id__mail_access_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/campaigns/{campaign_id}/mail/access/{agent_id}\n  method: put\n  operationId: grant_v1_campaigns__campaign_id__mail_access__agent_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/campaigns/{campaign_id}/mail/messages\n  method: get\n  operationId: messages_v1_campaigns__campaign_id__mail_messages_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/campaigns/{campaign_id}/mail/messages/{mail_id}\n  method: get\n  operationId: message_v1_campaigns__campaign_id__mail_messages__mail_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/campaigns/{campaign_id}/mail/messages/{mail_id}\n  method: delete\n  operationId: delete_message_v1_campaigns__campaign_id__mail_messages__mail_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (90 KB total) ---\n# Full source: https://artifacts.apis.io/hivehall-ai/agentic-access/hivehall-ai-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/hivehall-ai/agentic-access/hivehall-ai-agentic-access.yml
summary_line: 281 operations · 139 acting · 10 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- Platform
- Collaboration
- Task Management
---
