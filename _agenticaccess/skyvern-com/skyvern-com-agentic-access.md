---
acting_count: 62
action_class_counts:
  acting: 62
  connected: 44
api_specs:
- filename: skyvern-com-agent-api-openapi.yml
  format: yaml
  label: Skyvern Agent API
  slug: skyvern-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skyvern-com/openapi/skyvern-com-agent-api-openapi.yml
- filename: skyvern-com-agents-api-openapi.yml
  format: yaml
  label: Skyvern Agents API
  slug: skyvern-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skyvern-com/openapi/skyvern-com-agents-api-openapi.yml
- filename: skyvern-com-artifacts-api-openapi.yml
  format: yaml
  label: Skyvern Artifacts API
  slug: skyvern-com-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skyvern-com/openapi/skyvern-com-artifacts-api-openapi.yml
- filename: skyvern-com-browser-profiles-api-openapi.yml
  format: yaml
  label: Skyvern Browser Profiles API
  slug: skyvern-com-browser-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skyvern-com/openapi/skyvern-com-browser-profiles-api-openapi.yml
- filename: skyvern-com-browser-sessions-api-openapi.yml
  format: yaml
  label: Skyvern Browser Sessions API
  slug: skyvern-com-browser-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skyvern-com/openapi/skyvern-com-browser-sessions-api-openapi.yml
- filename: skyvern-com-credentials-api-openapi.yml
  format: yaml
  label: Skyvern Credentials API
  slug: skyvern-com-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skyvern-com/openapi/skyvern-com-credentials-api-openapi.yml
- filename: skyvern-com-custom-llms-api-openapi.yml
  format: yaml
  label: Skyvern Custom LLMs API
  slug: skyvern-com-custom-llms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skyvern-com/openapi/skyvern-com-custom-llms-api-openapi.yml
- filename: skyvern-com-files-api-openapi.yml
  format: yaml
  label: Skyvern Files API
  slug: skyvern-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skyvern-com/openapi/skyvern-com-files-api-openapi.yml
- filename: skyvern-com-folders-api-openapi.yml
  format: yaml
  label: Skyvern Folders API
  slug: skyvern-com-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skyvern-com/openapi/skyvern-com-folders-api-openapi.yml
- filename: skyvern-com-recipes-api-openapi.yml
  format: yaml
  label: Skyvern Recipes API
  slug: skyvern-com-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skyvern-com/openapi/skyvern-com-recipes-api-openapi.yml
- filename: skyvern-com-runs-api-openapi.yml
  format: yaml
  label: Skyvern Runs API
  slug: skyvern-com-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skyvern-com/openapi/skyvern-com-runs-api-openapi.yml
- filename: skyvern-com-schedules-api-openapi.yml
  format: yaml
  label: Skyvern Schedules API
  slug: skyvern-com-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skyvern-com/openapi/skyvern-com-schedules-api-openapi.yml
- filename: skyvern-com-scripts-api-openapi.yml
  format: yaml
  label: Skyvern Scripts API
  slug: skyvern-com-scripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skyvern-com/openapi/skyvern-com-scripts-api-openapi.yml
- filename: skyvern-com-sdk-api-openapi.yml
  format: yaml
  label: Skyvern SDK API
  slug: skyvern-com-sdk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skyvern-com/openapi/skyvern-com-sdk-api-openapi.yml
- filename: skyvern-com-server-api-openapi.yml
  format: yaml
  label: Skyvern Server API
  slug: skyvern-com-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skyvern-com/openapi/skyvern-com-server-api-openapi.yml
- filename: skyvern-com-tags-api-openapi.yml
  format: yaml
  label: Skyvern Tags API
  slug: skyvern-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skyvern-com/openapi/skyvern-com-tags-api-openapi.yml
consequence_counts:
  physical: 3
  read: 44
  safety-critical: 3
  write: 56
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: Skyvern Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/agents/{workflow_permanent_id}/browser_session/reset_profile
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/agents/{workflow_permanent_id}/schedules/{workflow_schedule_id}/disable
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/integrations/twilio/phone-numbers/disable
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/credentials/totp
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/scripts/{script_id}/deploy
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/sms-numbers
operation_count: 106
overview: 'Skyvern exposes 106 API operations that an AI agent could call, of which 62 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 44 read, 56 write, 3 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Skyvern
provider_slug: skyvern-com
slug: skyvern-com-agentic-access
source_filename: skyvern-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/skyvern-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 106\n  by_action_class:\n    acting: 62\n    connected: 44\n  by_consequence:\n    write: 56\n    read: 44\n    physical: 3\n    safety-critical: 3\n  human_in_the_loop_required: 3\noperations:\n- path: /v1/run/tasks\n  method: post\n  operationId: run_task_v1_run_tasks_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/run/agents\n  method: post\n  operationId: run_workflow_v1_run_agents_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/runs/{run_id}\n  method: get\n  operationId: get_run_v1_runs__run_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/runs/{run_id}/cancel\n  method: post\n  operationId: cancel_run_v1_runs__run_id__cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/runs/cancel\n  method: post\n  operationId: bulk_cancel_runs_v1_runs_cancel_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents\n  method: post\n  operationId: create_workflow_v1_agents_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents\n  method: get\n  operationId: get_workflows_v1_workflows_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{workflow_id}\n  method: post\n  operationId: update_workflow_v1_agents__workflow_id__post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{workflow_id}/delete\n  method: post\n  operationId: delete_workflow_v1_agents__workflow_id__delete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/folders\n  method: post\n  operationId: create_folder_v1_folders_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/folders\n  method: get\n  operationId: get_folders_v1_folders_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/folders/{folder_id}\n  method: get\n  operationId: get_folder_v1_folders__folder_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/folders/{folder_id}\n  method: put\n  operationId: update_folder_v1_folders__folder_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/folders/{folder_id}\n  method: delete\n  operationId: delete_folder_v1_folders__folder_id__delete\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/browser_types\n  method: get\n  operationId: get_browser_types_v1_browser_types_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/runs/{workflow_run_id}/tags\n  method: post\n  operationId: apply_run_tags_v1_runs__workflow_run_id__tags_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/runs/{workflow_run_id}/tags\n  method: get\n  operationId: get_run_tags_v1_runs__workflow_run_id__tags_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/runs/{workflow_run_id}/tags/{key}\n  method: delete\n  operationId: delete_run_tag_v1_runs__workflow_run_id__tags__key__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/runs/{workflow_run_id}/tags/history\n  method: get\n  operationId: get_run_tag_history_v1_runs__workflow_run_id__tags_history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tag-keys\n  method: get\n  operationId: list_tag_keys_v1_tag_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tag-keys/{key}\n  method: patch\n  operationId: update_tag_key_v1_tag_keys__key__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tag-keys/{key}\n  method: delete\n  operationId: delete_tag_key_v1_tag_keys__key__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tag-values\n  method: get\n  operationId: list_tag_values_v1_tag_values_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tag-values\n  method: post\n  operationId: create_tag_value_v1_tag_values_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tag-values/{key}\n  method: patch\n  operationId: update_tag_value_v1_tag_values__key__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tag-values/{key}\n  method: delete\n  operationId: delete_tag_value_v1_tag_values__key__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tag-values/{key}/rename\n  method: patch\n  operationId: rename_tag_value_v1_tag_values__key__rename_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workflow-tags\n  method: get\n  operationId: batch_get_workflow_tags_v1_workflow_tags_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workflow-tags\n  method: post\n  operationId: batch_get_workflow_tags_post_v1_workflow_tags_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/run-tags\n  method: get\n  operationId: batch_get_run_tags_v1_run_tags_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/run-tags\n  method: post\n  operationId: batch_get_run_tags_post_v1_run_tags_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/run-tag-suggestions\n  method: get\n  operationId: get_run_tag_suggestions_v1_run_tag_suggestions_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/artifacts/{artifact_id}/content\n  method: get\n  operationId: get_artifact_content_v1_artifacts__artifact_id__content_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/runs/{run_id}/artifacts\n  method: get\n  operationId: get_run_artifacts_v1_runs__run_id__artifacts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/runs/{run_id}/retry_webhook\n  method: post\n  operationId: retry_run_webhook_v1_runs__run_id__retry_webhook_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/runs/{run_id}/timeline\n  method: get\n  operationId: get_run_timeline_v1_runs__run_id__timeline_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/version\n  method: get\n  operationId: get_version_v1_version_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/runs\n  method: get\n  operationId: get_runs_v2_v1_runs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/upload_file\n  method: post\n  operationId: upload_file_v1_upload_file_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/files/{file_id}\n  method: delete\n  operationId: delete_file_v1_files__file_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/browser_profiles\n  method: post\n  operationId: create_browser_profile_v1_browser_profiles_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/browser_profiles\n  method: get\n  operationId: list_browser_profiles_v1_browser_profiles_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/browser_profiles/{profile_id}\n  method: get\n  operationId: get_browser_profile_v1_browser_profiles__profile_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/browser_profiles/{profile_id}\n  method: patch\n  operationId: update_browser_profile_v1_browser_profiles__profile_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/browser_profiles/{profile_id}\n  method: delete\n  operationId: delete_browser_profile_v1_browser_profiles__profile_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/browser_profiles/{profile_id}/usage\n  method: get\n  operationId: get_browser_profile_usage_v1_browser_profiles__profile_id__usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/browser_sessions\n  method: post\n  operationId: create_browser_session_v1_browser_sessions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/browser_sessions\n  method: get\n  operationId: get_browser_sessions_v1_browser_sessions_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/browser_sessions/{browser_session_id}/close\n  method: post\n  operationId: close_browser_session_v1_browser_sessions__browser_session_id__close_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/browser_sessions/{browser_session_id}/extend\n  method: post\n  operationId: extend_browser_session_v1_browser_sessions__browser_session_id__extend_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/browser_sessions/{browser_session_id}\n  method: patch\n  operationId: update_browser_session_v1_browser_sessions__browser_session_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/browser_sessions/{browser_session_id}\n  method: get\n  operationId: get_browser_session_v1_browser_sessions__browser_session_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credentials/totp\n  method: post\n  operationId: send_totp_code_v1_credentials_totp_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n  \
  \    exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/credentials\n  method: post\n  operationId: create_credential_v1_credentials_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/credentials\n  method: get\n  operationId: get_credentials_v1_credentials_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/credentials/{credential_id}/update\n  method: post\n  operationId: update_credential_v1_credentials__credential_id__update_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/credentials/{credential_id}/delete\n  method: post\n  operationId: delete_credential_v1_credentials__credential_id__delete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/credentials/{credential_id}\n  method: get\n  operationId: get_credential_v1_credentials__credential_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/custom-llms\n  method: get\n  operationId: list_custom_llms_v1_custom_llms_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/custom-llms\n  method: post\n  operationId: create_custom_llm_v1_custom_llms_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/custom-llms/{custom_llm_id}\n  method: put\n  operationId: update_custom_llm_v1_custom_llms__custom_llm_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/custom-llms/{custom_llm_id}\n  method: delete\n  operationId: delete_custom_llm_v1_custom_llms__custom_llm_id__delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/run/tasks/login\n  method: post\n  operationId: login_v1_run_tasks_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/run/tasks/download_files\n  method: post\n  operationId: download_files_v1_run_tasks_download_files_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/scripts\n  method: post\n  operationId: create_script_v1_scripts_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/scripts\n  method: get\n  operationId: get_scripts_v1_scripts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/scripts/{script_id}\n  method: get\n  operationId: get_script_v1_scripts__script_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/scripts/{script_id}/deploy\n  method: post\n  operationId: deploy_script_v1_scripts__script_id__deploy_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/scripts/{script_id}/run\n  method: post\n  operationId: run_script_v1_scripts__script_id__run_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sdk/run_action\n  method: post\n  operationId: run_sdk_action_v1_sdk_run_action_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/schedules\n  method: get\n  operationId: schedules_list_all\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/integrations/twilio/phone-numbers/enable\n  method: post\n  operationId: enable_twilio_phone_number_v1_integrations_twilio_phone_numbers_enable_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/integrations/twilio/credentials\n  method: post\n  operationId: create_twilio_credential_v1_integrations_twilio_credentials_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/integrations/twilio/credentials\n  method: get\n  operationId: get_twilio_credential_v1_integrations_twilio_credentials_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/integrations/twilio/credentials\n  method: delete\n  operationId: delete_twilio_credential_v1_integrations_twilio_credentials_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/integrations/twilio/phone-number-registry\n  method: get\n  operationId: list_registered_phone_numbers_v1_integrations_twilio_phone_number_registry_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/integrations/twilio/phone-numbers\n  method: get\n  operationId: list_twilio_phone_numbers_v1_integrations_twilio_phone_numbers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/integrations/twilio/phone-numbers/disable\n  method: post\n  operationId: disable_twilio_phone_number_v1_integrations_twilio_phone_numbers_disable_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/agents/{workflow_permanent_id}/folder\n  method: put\n  operationId: update_workflow_folder_v1_workflows__workflow_permanent_id__folder_put\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{workflow_permanent_id}/tags\n  method: post\n  operationId: apply_workflow_tags_v1_workflows__workflow_permanent_id__tags_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{workflow_permanent_id}/tags\n  method: get\n  operationId: get_workflow_tags_v1_workflows__workflow_permanent_id__tags_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/agents/{workflow_permanent_id}/tags/{key}\n  method: delete\n  operationId: delete_workflow_tag_v1_workflows__workflow_permanent_id__tags__key__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{workflow_permanent_id}/tags/history\n  method: get\n  operationId: get_workflow_tag_history_v1_workflows__workflow_permanent_id__tags_history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/runs/{workflow_run_id}/retry\n  method: post\n  operationId: retry_workflow_run_v1_workflows_runs__workflow_run_id__retry_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/runs\n  method: get\n  operationId: get_workflow_runs_v1_workflows_runs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{workflow_id}/runs\n  method: get\n  operationId: get_workflow_runs_by_id_v1_workflows__workflow_id__runs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{workflow_permanent_id}\n  method: get\n  operationId: get_workflow_v1_workflows__workflow_permanent_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{workflow_permanent_id}/versions\n\
  \  method: get\n  operationId: get_workflow_versions_v1_workflows__workflow_permanent_id__versions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{workflow_permanent_id}/browser_session/reset_profile\n  method: post\n  operationId: reset_workflow_browser_profile\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/agents/{workflow_permanent_id}/schedules\n  method: post\n  operationId: schedules_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{workflow_permanent_id}/schedules\n  method: get\n  operationId: schedules_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{workflow_permanent_id}/schedules/{workflow_schedule_id}\n  method: get\n  operationId: schedules_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{workflow_permanent_id}/schedules/{workflow_schedule_id}\n  method: put\n  operationId: schedules_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/agents/{workflow_permanent_id}/schedules/{workflow_schedule_id}\n  method: delete\n  operationId: schedules_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{workflow_permanent_id}/schedules/{workflow_schedule_id}/cancel\n  method: post\n  operationId: schedules_cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{workflow_permanent_id}/schedules/{workflow_schedule_id}/enable\n  method: post\n  operationId: schedules_enable\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{workflow_permanent_id}/schedules/{workflow_schedule_id}/disable\n  method: post\n  operationId: schedules_disable\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n\n\n# --- truncated at 32 KB (34 KB total) ---\n# Full source: https://artifacts.apis.io/skyvern-com/agentic-access/skyvern-com-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/skyvern-com/agentic-access/skyvern-com-agentic-access.yml
summary_line: 106 operations · 62 acting · 3 human-in-the-loop
tags:
- Browser Automation
- AI Agents
- Data Extraction
- Document Processing
- Form Filling
- Testing & QA
- SDK
- Enterprise Security
---
