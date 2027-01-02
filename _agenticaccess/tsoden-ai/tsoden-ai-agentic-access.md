---
acting_count: 101
action_class_counts:
  acting: 101
  connected: 117
api_specs:
- filename: tsoden-ai-aeo-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau AEO API
  slug: tsoden-ai-aeo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-aeo-api-openapi.yml
- filename: tsoden-ai-analytics-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau Analytics API
  slug: tsoden-ai-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-analytics-api-openapi.yml
- filename: tsoden-ai-aso-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau ASO API
  slug: tsoden-ai-aso-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-aso-api-openapi.yml
- filename: tsoden-ai-clients-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau Clients API
  slug: tsoden-ai-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-clients-api-openapi.yml
- filename: tsoden-ai-competitors-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau Competitors API
  slug: tsoden-ai-competitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-competitors-api-openapi.yml
- filename: tsoden-ai-health-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau Health API
  slug: tsoden-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-health-api-openapi.yml
- filename: tsoden-ai-indexing-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau Indexing API
  slug: tsoden-ai-indexing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-indexing-api-openapi.yml
- filename: tsoden-ai-jobs-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau Jobs API
  slug: tsoden-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-jobs-api-openapi.yml
- filename: tsoden-ai-keywords-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau Keywords API
  slug: tsoden-ai-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-keywords-api-openapi.yml
- filename: tsoden-ai-learning-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau Learning API
  slug: tsoden-ai-learning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-learning-api-openapi.yml
- filename: tsoden-ai-mcp-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau MCP API
  slug: tsoden-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-mcp-api-openapi.yml
- filename: tsoden-ai-messaging-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau Messaging API
  slug: tsoden-ai-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-messaging-api-openapi.yml
- filename: tsoden-ai-publicsearchapi-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau Public Search API
  slug: tsoden-ai-publicsearchapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-publicsearchapi-api-openapi.yml
- filename: tsoden-ai-serp-surface-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau SERP Surface API
  slug: tsoden-ai-serp-surface-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-serp-surface-api-openapi.yml
- filename: tsoden-ai-strategy-assistant-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau Strategy Assistant API
  slug: tsoden-ai-strategy-assistant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-strategy-assistant-api-openapi.yml
- filename: tsoden-ai-utility-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau Utility API
  slug: tsoden-ai-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-utility-api-openapi.yml
- filename: tsoden-ai-analytics-reports-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau Analytics Reports API
  slug: tsoden-ai-analytics-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-analytics-reports-api-openapi.yml
- filename: tsoden-ai-api-keys-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau API Keys API
  slug: tsoden-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-api-keys-api-openapi.yml
consequence_counts:
  physical: 7
  read: 117
  safety-critical: 2
  write: 92
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: TsoDen AI Bureau Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/ai-chat/sessions/{sid}/share
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/jobs/{job_id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/ai-chat/sessions/{session_id}/send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/support-chat/{token}/send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /api/v1/clients/{client_id}/aeo/locales/{locale_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/clients/{client_id}/content-drafts/{draft_id}/publish
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /api/v1/clients/{client_id}/content-drafts/{draft_id}/schedule
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/clients/{client_id}/content-drafts/{draft_id}/schedule
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/clients/{client_id}/publishing/send
operation_count: 218
overview: 'TsoDen AI Bureau exposes 218 API operations that an AI agent could call, of which 101 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 117 read, 92 write, 7 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TsoDen AI Bureau
provider_slug: tsoden-ai
slug: tsoden-ai-agentic-access
source_filename: tsoden-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/tsoden-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 218\n  by_action_class:\n    connected: 117\n    acting: 101\n  by_consequence:\n    read: 117\n    write: 92\n    physical: 7\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /api/ai-chat/actions/clients\n  method: get\n  operationId: get_ai_chat_action_clients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ai-chat/analytics-report/{report_id}\n  method: get\n  operationId: get_ai_chat_chat_analytics_report\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ai-chat/execute\n  method: post\n  operationId: post_ai_chat_execute_action\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ai-chat/kw-task/{task_id}\n  method: get\n  operationId: get_ai_chat_kw_task_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ai-chat/kw-tasks/recent/{client_id}\n  method: get\n  operationId: get_ai_chat_kw_tasks_recent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ai-chat/memory\n  method: get\n  operationId:\
  \ get_ai_chat_list_memory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ai-chat/memory\n  method: post\n  operationId: post_ai_chat_add_memory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ai-chat/memory/{mid}\n  method: delete\n  operationId: delete_ai_chat_delete_memory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ai-chat/memory/{mid}/active\n  method: post\n  operationId: post_ai_chat_toggle_memory\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ai-chat/sessions\n  method: get\n  operationId: listAiChatSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ai-chat/sessions\n  method: post\n  operationId: createAiChatSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ai-chat/sessions/{session_id}\n  method: delete\n  operationId: deleteAiChatSession\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ai-chat/sessions/{session_id}\n  method: get\n  operationId: getAiChatSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ai-chat/sessions/{session_id}/send\n  method: post\n  operationId: sendAiChatMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ai-chat/sessions/{sid}/followup\n  method: post\n  operationId: post_ai_chat_followup_message\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ai-chat/sessions/{sid}/pin\n  method: post\n  operationId: post_ai_chat_pin_session\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ai-chat/sessions/{sid}/rename\n  method: post\n  operationId: renameAiChatSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/ai-chat/sessions/{sid}/scope\n  method: post\n  operationId: updateAiChatScope\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ai-chat/sessions/{sid}/share\n  method: delete\n  operationId: delete_ai_chat_revoke_share\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/ai-chat/sessions/{sid}/share\n  method: post\n  operationId: post_ai_chat_create_share\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ai-chat/sessions/{sid}/system-message\n  method: post\n  operationId: post_ai_chat_add_system_message\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ai-chat/share/{token}\n  method: get\n  operationId: get_ai_chat_public_chat_api\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ai-chat/templates\n  method: get\n  operationId: get_ai_chat_list_templates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ai-chat/templates\n  method: post\n  operationId: post_ai_chat_add_template\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ai-chat/templates/{tid}\n  method: delete\n  operationId: delete_ai_chat_delete_template\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ai-chat/transcribe\n  method: post\n  operationId: post_ai_chat_transcribe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/audit-deep/{lead_id}\n  method: get\n  operationId: get_main_api_audit_deep\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/audit-lead\n  method: post\n  operationId: post_main_api_audit_lead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/audit-lite\n  method: post\n  operationId: post_main_api_audit_lite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/audit-marketing\n  method: post\n  operationId: post_main_api_audit_marketing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/browser-collector/claim\n  method: post\n  operationId: post_clients_claim_browser_task\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/browser-collector/pair\n  method: post\n  operationId: post_clients_pair_browser_runner\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/browser-collector/tasks/{task_id}/{action}\n  method: post\n  operationId: post_clients_update_browser_task\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/clients/{client_id}/recommendations/refresh\n  method: post\n  operationId: refreshRecommendations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/clients/{client_id}/recommendations/{rec_type}\n  method: get\n  operationId: getRecommendations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/clients/{client_id}/recommendations/{rec_type}/generate\n  method: post\n  operationId: generateRecommendations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/clients/{client_id}/report/snapshots\n  method: get\n  operationId: listReportSnapshots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/clients/{client_id}/report/snapshots/save\n  method: post\n\
  \  operationId: saveReportSnapshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/clients/{client_id}/report/snapshots/{snap_id}/delete\n  method: post\n  operationId: deleteReportSnapshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/docs\n  method: get\n  operationId: swaggerUi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/examples\n  method: get\n  operationId: get_main_api_examples\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/messages/unread-count\n  method: get\n  operationId: getUnreadCount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/messages/{conv_id}/poll\n  method: get\n  operationId: pollMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/messages/{msg_id}/translate\n  method: get\n  operationId: translateMessage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi.json\n  method: get\n  operationId: downloadOpenApiJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/recent-activity\n  method: get\n  operationId: recentActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/search\n  method: get\n  operationId: globalSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/support-chat/start\n  method: post\n  operationId: post_support_ai_start_conversation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/support-chat/{token}\n  method: get\n  operationId: get_support_ai_conversation_state\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/support-chat/{token}/escalate\n  method: post\n  operationId: post_support_ai_escalate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/support-chat/{token}/feedback\n  method: post\n  operationId: post_support_ai_message_feedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/support-chat/{token}/send\n  method: post\n  operationId: post_support_ai_send_message\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/active-jobs\n  method: get\n  operationId: get_api_v1_api_active_jobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/analytics-reports\n  method: get\n  operationId: listAnalyticsReports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/analytics-reports/{report_id}\n  method: get\n  operationId: getAnalyticsReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v1/api-keys\n  method: get\n  operationId: listApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/api-keys\n  method: post\n  operationId: createApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/api-keys/{key_id}\n  method: delete\n  operationId: deleteApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/clients\n  method: get\n  operationId: listClients\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/clients/create\n  method: post\n  operationId: createClient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/clients/{client_id}\n  method: delete\n  operationId: deleteClient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/clients/{client_id}\n  method: get\n  operationId: getClient\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/clients/{client_id}\n  method: patch\n  operationId: updateClient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/clients/{client_id}\n  method: put\n  operationId: replaceClient\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/clients/{client_id}/ad-observations\n  method: post\n  operationId: post_api_v1_api_client_ad_observation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n \
  \   audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/clients/{client_id}/ad-share-of-voice\n  method: get\n  operationId: get_api_v1_api_client_ad_share_of_voice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/clients/{client_id}/aeo/benchmark\n  method: get\n  operationId: get_clients_client_aio_benchmark\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/clients/{client_id}/aeo/check-status\n  method: get\n  operationId: getAeoCheckStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/clients/{client_id}/aeo/checks\n\
  \  method: get\n  operationId: listAeoChecks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/clients/{client_id}/aeo/checks/{check_id}/live-log\n  method: get\n  operationId: get_clients_aeo_check_live_log\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/clients/{client_id}/aeo/checks/{check_id}/status\n  method: get\n  operationId: get_clients_aeo_check_status_single\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/clients/{client_id}/aeo/gaps/brief\n  method: post\n  operationId: post_clients_aeo_gap_content_brief\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/clients/{client_id}/aeo/history\n  method: get\n  operationId: getAeoHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/clients/{client_id}/aeo/locales\n  method: get\n  operationId: get_clients_aeo_locales_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/clients/{client_id}/aeo/locales\n  method: post\n  operationId: post_clients_aeo_locale_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/v1/clients/{client_id}/aeo/locales/{locale_id}\n  method: delete\n  operationId: delete_clients_aeo_locale_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/clients/{client_id}/aeo/locales/{locale_id}\n  method: patch\n  operationId: patch_clients_aeo_locale_update\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/clients/{client_id}/aeo/maximize\n  method: post\n  operationId: aeoMaximize\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/clients/{client_id}/aeo/mention-explorer\n  method: get\n  operationId: getAeoMentionExplorer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/clients/{client_id}/aeo/prompt-performance\n  method: get\n  operationId: getAeoPromptPerformance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/clients/{client_id}/aeo/prompts\n  method: get\n  operationId: listAeoPrompts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/clients/{client_id}/aeo/prompts\n  method: post\n  operationId: createAeoPrompt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/clients/{client_id}/aeo/prompts/generate-ai\n  method: post\n  operationId: generateAeoPrompts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/clients/{client_id}/aeo/query-recommendations\n  method: get\n  operationId: get_clients_aeo_query_recommendations_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/clients/{client_id}/aeo/query-recommendations\n  method: post\n  operationId: generateAeoQueryRecommendations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/clients/{client_id}/aeo/query-recommendations/bulk-apply\n  method: post\n  operationId: post_clients_aeo_recommendations_bulk_apply\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/clients/{client_id}/aeo/query-recommendations/export.csv\n  method: get\n  operationId: get_clients_aeo_query_recommendations_export\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/clients/{client_id}/aeo/query-recommendations/{rec_id}/add\n  method: post\n  operationId: addAeoRecommendationKeyword\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/clients/{client_id}/aeo/recommendation-effectiveness\n  method: get\n  operationId: get_clients_client_recommendation_effectiveness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/clients/{client_id}/aeo/response\n  method: get\n  operationId: aeoResponseText\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/clients/{client_id}/aeo/results\n  method: get\n  operationId: getAeoResults2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/clients/{client_id}/aeo/run-check\n  method: post\n  operationId: runAeoCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/clients/{client_id}/aeo/screenshots/export-pdf\n  method: post\n  operationId: exportAeoScreenshotsPdf\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/clients/{client_id}/aeo/screenshots/generate\n  method: post\n  operationId: generateAeoScreenshots\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/clients/{client_id}/aeo/screenshots/list\n  method: get\n  operationId: listAeoScreenshots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/clients/{client_id}/aeo/surfaces\n  method: get\n  operationId: get_clients_client_ai_surfaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1/clients/{client_id}/aeo/visibility\n  method: get\n  operationId: get_clients_api_client_aeo_visibility\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/clients/{client_id}/agent/cycle\n  method: get\n  operationId: get_clients_client_agent_cycle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/clients/{client_id}/aso/actions/full-refresh\n  method: post\n  operationId: runAsoFullRefresh\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/clients/{client_id}/aso/actions/keywords\n  method: post\n  operationId: runAsoKeywordGeneration\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/clients/{client_id}/aso/actions/listing-audit\n  method: post\n  operationId: runAsoListingAudit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/clients/{client_id}/aso/actions/rankings\n  method: post\n  operationId: runAsoRankings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /api/v1/clients/{client_id}/aso/actions/reviews\n  method: post\n  operationId: runAsoReviewsFetch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/clients/{client_id}/aso/apps\n  method: get\n  operationId: listAsoApps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/clients/{client_id}/aso/apps\n  method: post\n  operationId: createAsoApp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (63 KB total) ---\n# Full source: https://artifacts.apis.io/tsoden-ai/agentic-access/tsoden-ai-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/tsoden-ai/agentic-access/tsoden-ai-agentic-access.yml
summary_line: 218 operations · 101 acting · 2 human-in-the-loop
tags:
- Company
- SEO
- Answer Engine Optimization
- Rank Tracking
- AI Visibility
- MCP
- Analytics
- Marketing
---
