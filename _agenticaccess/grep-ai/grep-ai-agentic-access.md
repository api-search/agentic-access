---
acting_count: 80
action_class_counts:
  acting: 80
  connected: 74
api_specs:
- filename: grep-ai-agent-to-agent-api-openapi.yml
  format: yaml
  label: Grep AI Agent To Agent API
  slug: grep-ai-agent-to-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grep-ai/openapi/grep-ai-agent-to-agent-api-openapi.yml
- filename: grep-ai-agentrun-observations-api-openapi.yml
  format: yaml
  label: Grep AI AgentRun observations API
  slug: grep-ai-agentrun-observations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grep-ai/openapi/grep-ai-agentrun-observations-api-openapi.yml
- filename: grep-ai-agentrun-onboarding-api-openapi.yml
  format: yaml
  label: Grep AI AgentRun onboarding API
  slug: grep-ai-agentrun-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grep-ai/openapi/grep-ai-agentrun-onboarding-api-openapi.yml
- filename: grep-ai-agents-api-openapi.yml
  format: yaml
  label: Grep AI Agents API
  slug: grep-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grep-ai/openapi/grep-ai-agents-api-openapi.yml
- filename: grep-ai-api-keys-api-openapi.yml
  format: yaml
  label: Grep AI API Keys API
  slug: grep-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grep-ai/openapi/grep-ai-api-keys-api-openapi.yml
- filename: grep-ai-attachments-api-openapi.yml
  format: yaml
  label: Grep AI Attachments API
  slug: grep-ai-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grep-ai/openapi/grep-ai-attachments-api-openapi.yml
- filename: grep-ai-batch-schedules-api-openapi.yml
  format: yaml
  label: Grep AI Batch schedules API
  slug: grep-ai-batch-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grep-ai/openapi/grep-ai-batch-schedules-api-openapi.yml
- filename: grep-ai-batches-api-openapi.yml
  format: yaml
  label: Grep AI Batches API
  slug: grep-ai-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grep-ai/openapi/grep-ai-batches-api-openapi.yml
- filename: grep-ai-billing-api-openapi.yml
  format: yaml
  label: Grep AI Billing API
  slug: grep-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grep-ai/openapi/grep-ai-billing-api-openapi.yml
- filename: grep-ai-campaigns-api-openapi.yml
  format: yaml
  label: Grep AI Campaigns API
  slug: grep-ai-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grep-ai/openapi/grep-ai-campaigns-api-openapi.yml
- filename: grep-ai-runs-api-openapi.yml
  format: yaml
  label: Grep AI Runs API
  slug: grep-ai-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grep-ai/openapi/grep-ai-runs-api-openapi.yml
consequence_counts:
  read: 74
  safety-critical: 16
  write: 64
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 16
kind: agentic-access
layout: agentic-access
method: generated
name: Grep AI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v2/agents/{agent_id}/share
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v2/control/connected-sessions/{session_id}/messages
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v2/control/connectors
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v2/control/connectors/{connector_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v2/control/connectors/{connector_id}/agents/{harness}/capture-setup
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v2/control/connectors/{connector_id}/agents/{harness}/deploy
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v2/control/connectors/{connector_id}/agents/{harness}/runs
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v2/control/connectors/{connector_id}/agents/{harness}/tool-plan
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v2/control/connectors/{connector_id}/commands/poll
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v2/control/connectors/{connector_id}/commands/{command_id}/complete
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v2/control/connectors/{connector_id}/events
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v2/control/connectors/{connector_id}/heartbeat
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v2/control/connectors/{connector_id}/rotate-credential
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /api/v2/control/connectors/{connector_id}/selections
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v2/experts/{expert_id}/share
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v2/keys/{key_id}
operation_count: 154
overview: 'Grep AI exposes 154 API operations that an AI agent could call, of which 80 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 74 read, 64 write, and 16 safety-critical.


  16 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Grep AI
provider_slug: grep-ai
slug: grep-ai-agentic-access
source_filename: grep-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/grep-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 154\n  by_action_class:\n    acting: 80\n    connected: 74\n  by_consequence:\n    write: 64\n    read: 74\n    safety-critical: 16\n  human_in_the_loop_required: 16\noperations:\n- path: /api/v2/a2a\n  method: post\n  operationId: a2a_jsonrpc_api_v2_a2a_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - research:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/agentrun/onboarding\n  method: get\n\
  \  operationId: get_agentrun_onboarding_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - research:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/agentrun/onboarding/plans\n  method: post\n  operationId: prepare_agentrun_plan_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - research:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/agentrun/onboarding/plans/{plan_id}\n  method: get\n  operationId: get_agentrun_plan_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - research:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/agentrun/onboarding/plans/{plan_id}/confirm\n  method: post\n  operationId:\
  \ confirm_agentrun_plan_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - research:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/agents\n  method: get\n  operationId: list_agents_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - research:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/agents\n  method: post\n  operationId: create_agent_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - experts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/agents/apply\n\
  \  method: post\n  operationId: apply_agent_manifest_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - experts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/agents/build\n  method: post\n  operationId: start_agent_build_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - experts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/agents/build/{run_id}\n  method: get\n  operationId: get_agent_build_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - experts:read\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v2/agents/custom\n  method: get\n  operationId: list_custom_agents_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - experts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/agents/extract\n  method: post\n  operationId: extract_agent_config_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - experts:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/agents/generate-workflow\n  method: post\n  operationId: generate_agent_workflow_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - experts:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/agents/validate\n  method: post\n  operationId: validate_agent_config_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    scope:\n    - experts:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/agents/{agent_id}\n  method: delete\n  operationId: delete_agent_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - experts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/agents/{agent_id}\n  method: get\n  operationId: get_agent_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - experts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/agents/{agent_id}\n  method: patch\n  operationId: update_agent_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - experts:write\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/agents/{agent_id}/campaigns\n  method: post\n  operationId: run_agent_campaign_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - research:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/agents/{agent_id}/context-files\n  method: get\n  operationId: list_agent_context_files_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - experts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/agents/{agent_id}/context-files\n  method: post\n  operationId: upload_agent_context_file_v2\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    scope:\n    - experts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/agents/{agent_id}/context-files/import\n  method: post\n  operationId: import_agent_context_file_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - experts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/agents/{agent_id}/context-files/{name}\n  method: delete\n  operationId: delete_agent_context_file_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - experts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/agents/{agent_id}/context-files/{name}\n  method: get\n  operationId: get_agent_context_file_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - experts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/agents/{agent_id}/plan-preview\n  method: post\n  operationId: preview_agent_plan_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - experts:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/agents/{agent_id}/share\n  method: delete\n  operationId: unshare_agent_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - experts:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required:\
  \ true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v2/agents/{agent_id}/share\n  method: get\n  operationId: list_agent_shares_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - experts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/agents/{agent_id}/share\n  method: post\n  operationId: share_agent_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - experts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/agents/{agent_id}/versions\n  method: get\n  operationId: list_agent_versions_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - experts:read\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/agents/{agent_id}/versions/{version_num}\n  method: get\n  operationId: get_agent_version_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - experts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/agents/{agent_id}/versions/{version_num}/restore\n  method: post\n  operationId: restore_agent_version_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - experts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/agents/{agent_id}/visibility\n  method: post\n  operationId: set_agent_visibility_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - experts:write\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/attachments\n  method: post\n  operationId: create_research_attachment_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - research:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/attachments/import\n  method: post\n  operationId: import_research_attachment_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - research:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/v2/attachments/uploads\n  method: post\n  operationId: begin_attachment_upload_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - research:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/attachments/{attachment_id}\n  method: delete\n  operationId: delete_research_attachment_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - research:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/attachments/{attachment_id}\n  method: get\n  operationId: get_research_attachment_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    scope:\n    - research:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/attachments/{attachment_id}/content\n  method: put\n  operationId: upload_attachment_content_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - research:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/batch-schedules/{schedule_id}\n  method: delete\n  operationId: delete_batch_schedule_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - research:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/batch-schedules/{schedule_id}\n  method:\
  \ get\n  operationId: get_batch_schedule_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - research:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/batch-schedules/{schedule_id}\n  method: patch\n  operationId: patch_batch_schedule_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - research:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/batch-schedules/{schedule_id}/pause\n  method: post\n  operationId: pause_batch_schedule_endpoint_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - research:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/batch-schedules/{schedule_id}/resume\n  method: post\n  operationId: resume_batch_schedule_endpoint_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - research:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/batch-schedules/{schedule_id}/run-now\n  method: post\n  operationId: run_batch_schedule_now_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - research:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/batches\n  method: get\n  operationId: list_batches_v2\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - research:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/batches\n  method: post\n  operationId: create_batch_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - research:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/batches/estimate\n  method: get\n  operationId: estimate_batch_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - research:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/batches/{batch_id}\n  method: get\n  operationId: get_batch_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - research:read\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/batches/{batch_id}/cancel\n  method: post\n  operationId: cancel_batch_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - research:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/batches/{batch_id}/results\n  method: get\n  operationId: get_batch_results_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - research:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/batches/{batch_id}/retry-failed\n  method: post\n  operationId: retry_batch_failed_rows_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - research:write\n    audience: null\n    token:\n   \
  \   max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/batches/{batch_id}/rows/{row_number}/retry\n  method: post\n  operationId: retry_batch_row_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - research:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/billing/transactions\n  method: get\n  operationId: get_billing_transactions_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - billing:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/billing/usage\n  method: get\n  operationId: get_billing_usage_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    scope:\n    - billing:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/campaigns\n  method: get\n  operationId: list_campaigns_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - research:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/campaigns\n  method: post\n  operationId: create_campaign_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - research:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/campaigns/validate\n  method: post\n  operationId: validate_campaign_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - research:write\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v2/campaigns/{campaign_id}\n  method: get\n  operationId: get_campaign_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - research:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/campaigns/{campaign_id}\n  method: patch\n  operationId: update_campaign_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - research:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/campaigns/{campaign_id}/approve\n  method: post\n  operationId: approve_campaign_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - research:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/campaigns/{campaign_id}/artifacts/{deliverable_key}\n  method: get\n  operationId: download_campaign_artifact_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - research:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/campaigns/{campaign_id}/browser-sessions\n  method: get\n  operationId: get_campaign_browser_sessions_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - research:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/campaigns/{campaign_id}/cancel\n  method: post\n  operationId: cancel_campaign_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - research:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n  \
  \    human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/campaigns/{campaign_id}/portfolio\n  method: get\n  operationId: get_campaign_portfolio_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - research:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/campaigns/{campaign_id}/retry\n  method: post\n  operationId: retry_campaign_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - research:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/control/connected-sessions\n  method: get\n  operationId: sessions_api_v2_control_connected_sessions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    scope:\n    - research:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/control/connected-sessions/summary\n  method: get\n  operationId: summary_api_v2_control_connected_sessions_summary_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - research:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/control/connected-sessions/{session_id}\n  method: get\n  operationId: connected_session_api_v2_control_connected_sessions__session_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - research:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/control/connected-sessions/{session_id}/messages\n  method: post\n  operationId: connected_session_reply_api_v2_control_connected_sessions__session_id__messages_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ safety-critical\n    subject: required\n    scope:\n    - research:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v2/control/connector-commands/{command_id}\n  method: get\n  operationId: connector_command_status_api_v2_control_connector_commands__command_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - research:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/control/connectors\n  method: get\n  operationId: listing_api_v2_control_connectors_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - research:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/control/connectors\n  method: post\n  operationId: register_api_v2_control_connectors_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - research:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v2/control/connectors/capabilities\n  method: get\n  operationId: capabilities_api_v2_control_connectors_capabilities_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - research:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/control/connectors/{connector_id}\n  method: delete\n  operationId: revoke_api_v2_control_connectors__connector_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - research:write\n    audience: null\n    token:\n      max-ttl: 120\n     \
  \ exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v2/control/connectors/{connector_id}/agents/{harness}/capture-setup\n  method: post\n  operationId: capture_connected_agent_setup_api_v2_control_connectors__connector_id__agents__harness__capture_setup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - research:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v2/control/connectors/{connector_id}/agents/{harness}/deploy\n  method: post\n  operationId: deploy_connected_agent_route_api_v2_control_connectors__connector_id__agents__harness__deploy_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n\
  \    subject: required\n    scope:\n    - research:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v2/control/connectors/{connector_id}/agents/{harness}/runs\n  method: post\n  operationId: start_connected_agent_run_api_v2_control_connectors__connector_id__agents__harness__runs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - research:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v2/control/connectors/{connector_id}/agents/{harness}/tool-plan\n  method: post\n  operationId: plan_connected_agent_tools_route_api_v2_control_connectors__connector_id__agents__harness__tool_plan_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - research:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v2/control/connectors/{connector_id}/commands/poll\n  method: post\n  operationId: poll_connector_commands_api_v2_control_connectors__connector_id__commands_poll_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - research:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v2/control/connectors/{connector_id}/commands/{command_id}/complete\n  method: post\n  operationId: complete_connector_command_api_v2_control_connectors__connector_id__commands__command_id__complete_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - research:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v2/control/connectors/{connector_id}/events\n  method: post\n  operationId: events_api_v2_control_connectors__connector_id__events_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - research:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v2/control/connectors/{connector_id}/heartbeat\n  method: post\n  operationId: heartbeat_api_v2_control_connectors__connector_id__heartbeat_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - research:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v2/control/connectors/{connector_id}/rotate-credential\n  method: post\n  operationId: rotate_api_v2_control_connectors__connector_id__rotate_credential_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - research:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v2/control/connectors/{connector_id}/selections\n  method: patch\n  operationId: selections_api_v2_control_connectors__connector_id__selections_patch\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - research:write\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v2/control/identity\n  method: get\n  operationId: identity_api_v2_control_identity_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - research:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/experts\n  method: get\n  operationId: list_experts_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - research:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/experts\n  method: post\n  operationId: create_expert_v2\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    scope:\n    - experts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/experts/apply\n  method: post\n  operationId: apply_expert_manifest_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - experts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/experts/build\n  method: post\n  operationId: start_expert_build_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - experts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n \
  \     - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/experts/build/{job_id}\n  method: get\n  operationId: get_expert_build_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - experts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/experts/custom\n  method: get\n  operationId: list_custom_experts_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - experts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/experts/extract\n  method: post\n  operationId: extract_expert_config_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - experts:write\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (51 KB total) ---\n# Full source: https://artifacts.apis.io/grep-ai/agentic-access/grep-ai-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/grep-ai/agentic-access/grep-ai-agentic-access.yml
summary_line: 154 operations · 80 acting · 16 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- AI Agents
- Automation
- Compliance
- Due Diligence
- MCP
- Y Combinator
---
