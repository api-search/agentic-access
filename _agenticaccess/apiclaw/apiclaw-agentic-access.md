---
acting_count: 652
action_class_counts:
  acting: 652
  connected: 497
api_specs:
- filename: apiclaw-openapi.json
  format: json
  label: APIClaw
  slug: apiclaw
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiclaw/openapi/_original/apiclaw-openapi.json
consequence_counts:
  physical: 10
  read: 497
  safety-critical: 21
  write: 621
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 21
kind: agentic-access
layout: agentic-access
method: generated
name: APIClaw Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /apiclaw/admin/partners/{user_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /auto_router/shadow_eval/{job_id}/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /billing/admin/user/{user_id}/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /billing/admin/user/{user_id}/reset-usage
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /claude-code/plugins/{plugin_name}/disable
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /config_overrides/cyberark
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /config_overrides/cyberark
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /config_overrides/cyberark/test_connection
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /config_overrides/hashicorp_vault
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /config_overrides/hashicorp_vault
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /config_overrides/hashicorp_vault/test_connection
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /email/event_settings/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /global/spend/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /key/{key}/reset_spend
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /lens/workers/{worker_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /roi-calculator/setup/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /team/{team_id}/disable_logging
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /team/{team_id}/member/{user_id}/reset_spend
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/rust_control_plane/logs
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/tool/{tool_name}/overrides
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /a2a/{agent_id}/message/send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /apiclaw/partner/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /billing/admin/payments/{payment_id}/activate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /billing/checkout
operation_count: 1149
overview: 'APIClaw exposes 1149 API operations that an AI agent could call, of which 652 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 497 read, 621 write, 10 physical, and 21 safety-critical.


  21 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: APIClaw
provider_slug: apiclaw
slug: apiclaw-agentic-access
source_filename: apiclaw-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/apiclaw-a2a-api-openapi.yml, openapi/apiclaw-a2a-registration-api-openapi.yml,\n  openapi/apiclaw-access-groups-api-openapi.yml, openapi/apiclaw-adaptive-router-api-openapi.yml,\n  openapi/apiclaw-agent-management-api-openapi.yml, openapi/apiclaw-agent-tracing-api-openapi.yml,\n  openapi/apiclaw-agents-api-openapi.yml, openapi/apiclaw-amazon-transcribe-pass-through-api-openapi.yml,\n  openapi/apiclaw-anthropic-pass-through-api-openapi.yml, openapi/apiclaw-anthropic-passthrough-api-openapi.yml,\n  openapi/apiclaw-anthropic-skills-api-openapi.yml, openapi/apiclaw-apiclaw-admin-overview-api-openapi.yml,\n  openapi/apiclaw-apiclaw-announcements-api-openapi.yml, openapi/apiclaw-apiclaw-billing-api-openapi.yml,\n  openapi/apiclaw-apiclaw-blogs-api-openapi.yml, openapi/apiclaw-apiclaw-maintenance-api-openapi.yml,\n  openapi/apiclaw-apiclaw-partners-api-openapi.yml, openapi/apiclaw-apiclaw-playground-api-openapi.yml,\n  openapi/apiclaw-apiclaw-referrals-api-openapi.yml,\
  \ openapi/apiclaw-apply-guardrail-api-openapi.yml,\n  openapi/apiclaw-assemblyai-eu-pass-through-api-openapi.yml, openapi/apiclaw-assemblyai-pass-through-api-openapi.yml,\n  openapi/apiclaw-assistants-api-openapi.yml, openapi/apiclaw-audio-api-openapi.yml, openapi/apiclaw-audit-logging-api-openapi.yml,\n  openapi/apiclaw-auto-router-api-openapi.yml, openapi/apiclaw-aws-comprehend-medical-pass-through-api-openapi.yml,\n  openapi/apiclaw-azure-ai-pass-through-api-openapi.yml, openapi/apiclaw-azure-ai-speech-pass-through-api-openapi.yml,\n  openapi/apiclaw-azure-pass-through-api-openapi.yml, openapi/apiclaw-batch-api-openapi.yml,\n  openapi/apiclaw-bedrock-pass-through-api-openapi.yml, openapi/apiclaw-beta-a2a-agents-api-openapi.yml,\n  openapi/apiclaw-beta-agents-api-openapi.yml, openapi/apiclaw-beta-anthropic-event-logging-api-openapi.yml,\n  openapi/apiclaw-beta-anthropic-messages-token-counting-api-openapi.yml, openapi/apiclaw-beta-anthropic-v1-messages-api-openapi.yml,\n  openapi/apiclaw-beta-mcp-api-openapi.yml,\
  \ openapi/apiclaw-budget-management-api-openapi.yml,\n  openapi/apiclaw-budget-spend-tracking-api-openapi.yml, openapi/apiclaw-cache-settings-api-openapi.yml,\n  openapi/apiclaw-caching-api-openapi.yml, openapi/apiclaw-chat-completions-api-openapi.yml,\n  openapi/apiclaw-claude-code-marketplace-api-openapi.yml, openapi/apiclaw-cloudzero-api-openapi.yml,\n  openapi/apiclaw-cohere-pass-through-api-openapi.yml, openapi/apiclaw-completions-api-openapi.yml,\n  openapi/apiclaw-compliance-api-openapi.yml, openapi/apiclaw-config-api-openapi.yml, openapi/apiclaw-config-overrides-api-openapi.yml,\n  openapi/apiclaw-containers-api-openapi.yml, openapi/apiclaw-coordination-redis-settings-api-openapi.yml,\n  openapi/apiclaw-cost-optimization-api-openapi.yml, openapi/apiclaw-cost-tracking-api-openapi.yml,\n  openapi/apiclaw-credential-management-api-openapi.yml, openapi/apiclaw-cursor-pass-through-api-openapi.yml,\n  openapi/apiclaw-customer-management-api-openapi.yml, openapi/apiclaw-debug-api-openapi.yml,\n\
  \  openapi/apiclaw-decisions-api-openapi.yml, openapi/apiclaw-email-management-api-openapi.yml,\n  openapi/apiclaw-embeddings-api-openapi.yml, openapi/apiclaw-evals-api-openapi.yml, openapi/apiclaw-experimental-api-openapi.yml,\n  openapi/apiclaw-fal-ai-pass-through-api-openapi.yml, openapi/apiclaw-fallback-management-api-openapi.yml,\n  openapi/apiclaw-files-api-openapi.yml, openapi/apiclaw-fine-tuning-api-openapi.yml, openapi/apiclaw-gemini-agents-api-openapi.yml,\n  openapi/apiclaw-gigachat-pass-through-api-openapi.yml, openapi/apiclaw-google-ai-studio-pass-through-api-openapi.yml,\n  openapi/apiclaw-google-genai-endpoints-api-openapi.yml, openapi/apiclaw-guardrails-api-openapi.yml,\n  openapi/apiclaw-health-api-openapi.yml, openapi/apiclaw-images-api-openapi.yml, openapi/apiclaw-indexes-api-openapi.yml,\n  openapi/apiclaw-interactions-api-openapi.yml, openapi/apiclaw-internal-user-management-api-openapi.yml,\n  openapi/apiclaw-jwt-key-mapping-api-openapi.yml, openapi/apiclaw-jwt-mappings-api-openapi.yml,\n\
  \  openapi/apiclaw-key-management-api-openapi.yml, openapi/apiclaw-langfuse-passthrough-api-openapi.yml,\n  openapi/apiclaw-lens-api-openapi.yml, openapi/apiclaw-litellm-api-api-openapi.yml, openapi/apiclaw-litellm-api-openapi.yml,\n  openapi/apiclaw-llm-passthrough-api-openapi.yml, openapi/apiclaw-llm-utils-api-openapi.yml,\n  openapi/apiclaw-logging-callbacks-api-openapi.yml, openapi/apiclaw-mcp-api-openapi.yml, openapi/apiclaw-mcp-rest-api-openapi.yml,\n  openapi/apiclaw-memory-management-api-openapi.yml, openapi/apiclaw-milvus-pass-through-api-openapi.yml,\n  openapi/apiclaw-mistral-pass-through-api-openapi.yml, openapi/apiclaw-model-insights-api-openapi.yml,\n  openapi/apiclaw-model-management-api-openapi.yml, openapi/apiclaw-moderations-api-openapi.yml,\n  openapi/apiclaw-nvidia-nim-pass-through-api-openapi.yml, openapi/apiclaw-ocr-api-openapi.yml,\n  openapi/apiclaw-openai-pass-through-api-openapi.yml, openapi/apiclaw-openrouter-pass-through-api-openapi.yml,\n  openapi/apiclaw-organization-management-api-openapi.yml,\
  \ openapi/apiclaw-passthrough-api-openapi.yml,\n  openapi/apiclaw-plugins-api-openapi.yml, openapi/apiclaw-policies-api-openapi.yml, openapi/apiclaw-policy-management-api-openapi.yml,\n  openapi/apiclaw-policy-resolve-api-openapi.yml, openapi/apiclaw-project-management-api-openapi.yml,\n  openapi/apiclaw-prompt-management-api-openapi.yml, openapi/apiclaw-prompts-api-openapi.yml,\n  openapi/apiclaw-provider-api-openapi.yml, openapi/apiclaw-providers-api-openapi.yml, openapi/apiclaw-public-api-openapi.yml,\n  openapi/apiclaw-rag-api-openapi.yml, openapi/apiclaw-realtime-api-openapi.yml, openapi/apiclaw-rerank-api-openapi.yml,\n  openapi/apiclaw-responses-api-openapi.yml, openapi/apiclaw-robots-txt-api-openapi.yml, openapi/apiclaw-roi-calculator-api-openapi.yml,\n  openapi/apiclaw-router-settings-api-openapi.yml, openapi/apiclaw-routes-api-openapi.yml, openapi/apiclaw-rust-control-plane-api-openapi.yml,\n  openapi/apiclaw-scim-api-openapi.yml, openapi/apiclaw-scim-v2-enterprise-only-api-openapi.yml,\n\
  \  openapi/apiclaw-search-api-openapi.yml, openapi/apiclaw-search-tools-api-openapi.yml, openapi/apiclaw-settings-api-openapi.yml,\n  openapi/apiclaw-skills-api-openapi.yml, openapi/apiclaw-sso-settings-api-openapi.yml, openapi/apiclaw-tag-management-api-openapi.yml,\n  openapi/apiclaw-team-api-openapi.yml, openapi/apiclaw-team-management-api-openapi.yml, openapi/apiclaw-tinyfish-pass-through-api-openapi.yml,\n  openapi/apiclaw-tools-api-openapi.yml, openapi/apiclaw-toolset-api-openapi.yml, openapi/apiclaw-typesafe-ai-pass-through-api-openapi.yml,\n  openapi/apiclaw-ui-session-api-openapi.yml, openapi/apiclaw-ui-settings-api-openapi.yml, openapi/apiclaw-ui-theme-settings-api-openapi.yml,\n  openapi/apiclaw-usage-ai-api-openapi.yml, openapi/apiclaw-user-agent-analytics-api-openapi.yml,\n  openapi/apiclaw-utils-api-openapi.yml, openapi/apiclaw-vantage-api-openapi.yml, openapi/apiclaw-vector-store-files-api-openapi.yml,\n  openapi/apiclaw-vector-store-management-api-openapi.yml, openapi/apiclaw-vector-stores-api-openapi.yml,\n\
  \  openapi/apiclaw-vertex-ai-pass-through-api-openapi.yml, openapi/apiclaw-videos-api-openapi.yml,\n  openapi/apiclaw-vllm-pass-through-api-openapi.yml, openapi/apiclaw-watsonx-pass-through-api-openapi.yml,\n  openapi/apiclaw-websocket-api-openapi.yml, openapi/apiclaw-well-known-api-openapi.yml, openapi/apiclaw-workflow-management-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 1149\n  by_action_class:\n    acting: 652\n    connected: 497\n  by_consequence:\n    write: 621\n    read: 497\n    physical: 10\n    safety-critical: 21\n  human_in_the_loop_required: 21\noperations:\n- path: /a2a/{agent_id}\n  method: post\n  operationId: invoke_agent_a2a_a2a__agent_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /a2a/{agent_id}/.well-known/agent-card.json\n  method: get\n  operationId: get_agent_card_a2a__agent_id___well_known_agent_card_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /a2a/{agent_id}/.well-known/agent.json\n  method: get\n  operationId: get_agent_card_a2a__agent_id___well_known_agent_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /a2a/{agent_id}/message/send\n  method: post\n  operationId: invoke_agent_a2a_a2a__agent_id__message_send_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n \
  \   audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/a2a/{agent_id}/message/send\n  method: post\n  operationId: invoke_agent_a2a_v1_a2a__agent_id__message_send_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/a2a/discover\n  method: post\n  operationId: discover_agent_card_v1_a2a_discover_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/access_group\n  method: get\n  operationId: list_access_groups_v1_access_group_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/access_group\n  method: post\n  operationId: create_access_group_v1_access_group_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/access_group/{access_group_id}\n  method: delete\n  operationId: delete_access_group_v1_access_group__access_group_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/access_group/{access_group_id}\n  method: get\n  operationId: get_access_group_v1_access_group__access_group_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/access_group/{access_group_id}\n  method: put\n  operationId: update_access_group_v1_access_group__access_group_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/unified_access_group\n  method: get\n  operationId: list_access_groups_v1_unified_access_group_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /v1/unified_access_group\n  method: post\n  operationId: create_access_group_v1_unified_access_group_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/unified_access_group/{access_group_id}\n  method: delete\n  operationId: delete_access_group_v1_unified_access_group__access_group_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/unified_access_group/{access_group_id}\n  method: get\n  operationId: get_access_group_v1_unified_access_group__access_group_id__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/unified_access_group/{access_group_id}\n  method: put\n  operationId: update_access_group_v1_unified_access_group__access_group_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /adaptive_router/state\n  method: get\n  operationId: get_adaptive_router_state_adaptive_router_state_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/daily/activity\n  method: get\n  operationId: get_agent_daily_activity_agent_daily_activity_get\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/traces\n  method: get\n  operationId: list_agent_traces_v1_traces_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/traces/query\n  method: post\n  operationId: query_agent_traces_v1_traces_query_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/traces/query/help\n  method: get\n  operationId: help_agent_trace_queries_v1_traces_query_help_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/traces/{trace_id}\n  method: get\n  operationId: get_agent_trace_v1_traces__trace_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/traces/{trace_id}/spans/{span_id}\n  method: get\n  operationId: get_agent_trace_span_v1_traces__trace_id__spans__span_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/traces/{trace_id}/spans/{span_id}/error\n  method: get\n  operationId: get_agent_trace_span_error_v1_traces__trace_id__spans__span_id__error_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{agent_id}\n  method: delete\n  operationId: delete_agent_v1_agents__agent_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /transcribe/{operation}\n  method: post\n  operationId: transcribe_proxy_route_transcribe__operation__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transcribe\n  method: post\n  operationId: transcribe_sdk_proxy_route_transcribe_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /anthropic/{endpoint}\n  method: get\n  operationId: anthropic_proxy_route_anthropic__endpoint__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /anthropic/{endpoint}\n  method: patch\n  operationId: anthropic_proxy_route_anthropic__endpoint__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /anthropic/{endpoint}\n  method: post\n  operationId: anthropic_proxy_route_anthropic__endpoint__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /anthropic/{endpoint}\n  method: delete\n  operationId: anthropic_proxy_route_anthropic__endpoint__delete\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /anthropic/{endpoint}\n  method: put\n  operationId: anthropic_proxy_route_anthropic__endpoint__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/event_logging/batch\n  method: post\n  operationId: event_logging_batch_api_event_logging_batch_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/messages\n  method: post\n  operationId: anthropic_response_v1_messages_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages/count_tokens\n  method: post\n  operationId: count_tokens_v1_messages_count_tokens_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/skills\n  method: get\n  operationId: list_skills_v1_skills_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/skills\n  method:\
  \ post\n  operationId: create_skill_v1_skills_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/skills/{skill_id}\n  method: delete\n  operationId: delete_skill_v1_skills__skill_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/skills/{skill_id}\n  method: get\n  operationId: get_skill_v1_skills__skill_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apiclaw/admin/overview\n  method: get\n\
  \  operationId: admin_overview_apiclaw_admin_overview_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apiclaw/announcements\n  method: get\n  operationId: list_announcements_apiclaw_announcements_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apiclaw/announcements\n  method: post\n  operationId: create_announcement_apiclaw_announcements_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apiclaw/announcements/{announcement_id}/read\n  method: post\n  operationId: mark_announcement_read_apiclaw_announcements__announcement_id__read_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apiclaw/announcements/{announcement_id}\n  method: delete\n  operationId: delete_announcement_apiclaw_announcements__announcement_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/plans\n  method: get\n  operationId: list_plans_billing_plans_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/me\n  method: get\n  operationId: billing_me_billing_me_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/checkout\n  method: post\n  operationId: billing_checkout_billing_checkout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/webhook\n  method: post\n  operationId: billing_webhook_billing_webhook_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/admin/payments\n  method: get\n  operationId:\
  \ admin_list_payments_billing_admin_payments_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/admin/user/{user_id}\n  method: get\n  operationId: admin_get_user_billing_admin_user__user_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/admin/users/summary\n  method: get\n  operationId: admin_users_billing_summary_billing_admin_users_summary_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/admin/users/by-plan\n  method: get\n  operationId: admin_users_by_plan_billing_admin_users_by_plan_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /billing/admin/user/{user_id}/limit\n  method: post\n  operationId: admin_set_limit_billing_admin_user__user_id__limit_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/admin/user/{user_id}/plan\n  method: post\n  operationId: admin_assign_plan_billing_admin_user__user_id__plan_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/admin/user/{user_id}/block\n  method: post\n  operationId: admin_block_user_billing_admin_user__user_id__block_post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/admin/user/{user_id}/reset\n  method: post\n  operationId: admin_reset_subscription_billing_admin_user__user_id__reset_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /billing/admin/user/{user_id}/reset-usage\n  method: post\n  operationId: admin_reset_usage_billing_admin_user__user_id__reset_usage_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange:\
  \ true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /billing/admin/payments/{payment_id}/activate\n  method: post\n  operationId: admin_activate_payment_billing_admin_payments__payment_id__activate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apiclaw/admin/blogs\n  method: get\n  operationId: list_admin_blog_posts_apiclaw_admin_blogs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apiclaw/admin/blogs\n  method: post\n  operationId: create_blog_post_apiclaw_admin_blogs_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apiclaw/admin/blogs/{post_id}\n  method: get\n  operationId: get_admin_blog_post_apiclaw_admin_blogs__post_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apiclaw/admin/blogs/{post_id}\n  method: put\n  operationId: update_blog_post_apiclaw_admin_blogs__post_id__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apiclaw/admin/blogs/{post_id}\n  method: delete\n  operationId:\
  \ delete_blog_post_apiclaw_admin_blogs__post_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /public/blogs\n  method: get\n  operationId: list_public_blog_posts_public_blogs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apiclaw/maintenance\n  method: get\n  operationId: get_maintenance_apiclaw_maintenance_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apiclaw/maintenance\n  method: patch\n  operationId: update_maintenance_apiclaw_maintenance_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apiclaw/partner/me\n  method: get\n  operationId: partner_me_apiclaw_partner_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apiclaw/partner/checkout\n  method: post\n  operationId: partner_checkout_apiclaw_partner_checkout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apiclaw/admin/partners\n  method: get\n  operationId: admin_list_partners_apiclaw_admin_partners_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apiclaw/admin/partners/activate\n  method: post\n  operationId: admin_activate_partner_apiclaw_admin_partners_activate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apiclaw/admin/partners/{user_id}/revoke\n  method: post\n  operationId: admin_revoke_partner_apiclaw_admin_partners__user_id__revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n\
  \    audit: required\n- path: /apiclaw/playground/key\n  method: get\n  operationId: resolve_playground_key_apiclaw_playground_key_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apiclaw/referrals/me\n  method: get\n  operationId: referrals_me_apiclaw_referrals_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apiclaw/referrals/me/referred\n  method: get\n  operationId: referrals_me_referred_apiclaw_referrals_me_referred_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apiclaw/referrals/me/ledger\n  method: get\n  operationId: referrals_me_ledger_apiclaw_referrals_me_ledger_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apiclaw/admin/referrals/summary\n  method: get\n  operationId: admin_referrals_summary_apiclaw_admin_referrals_summary_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (367 KB total) ---\n# Full source: https://artifacts.apis.io/apiclaw/agentic-access/apiclaw-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/apiclaw/agentic-access/apiclaw-agentic-access.yml
summary_line: 1149 operations · 652 acting · 21 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- LLM
- Software-as-a-Service
- Platform
---
