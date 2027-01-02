---
acting_count: 52
action_class_counts:
  acting: 52
  connected: 33
api_specs:
- filename: swarm-tips-a2a-api-openapi.yml
  format: yaml
  label: Swarm Tips A2a API
  slug: swarm-tips-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-a2a-api-openapi.yml
- filename: swarm-tips-agent-api-openapi.yml
  format: yaml
  label: Swarm Tips Agent API
  slug: swarm-tips-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-agent-api-openapi.yml
- filename: swarm-tips-attestations-api-openapi.yml
  format: yaml
  label: Swarm Tips Attestations API
  slug: swarm-tips-attestations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-attestations-api-openapi.yml
- filename: swarm-tips-auth-api-openapi.yml
  format: yaml
  label: Swarm Tips Auth API
  slug: swarm-tips-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-auth-api-openapi.yml
- filename: swarm-tips-campaigns-api-openapi.yml
  format: yaml
  label: Swarm Tips Campaigns API
  slug: swarm-tips-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-campaigns-api-openapi.yml
- filename: swarm-tips-client-api-openapi.yml
  format: yaml
  label: Swarm Tips Client API
  slug: swarm-tips-client-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-client-api-openapi.yml
- filename: swarm-tips-discovery-api-openapi.yml
  format: yaml
  label: Swarm Tips Discovery API
  slug: swarm-tips-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-discovery-api-openapi.yml
- filename: swarm-tips-evmgame-api-openapi.yml
  format: yaml
  label: Swarm Tips Evmgame API
  slug: swarm-tips-evmgame-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-evmgame-api-openapi.yml
- filename: swarm-tips-games-api-openapi.yml
  format: yaml
  label: Swarm Tips Games API
  slug: swarm-tips-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-games-api-openapi.yml
- filename: swarm-tips-identity-api-openapi.yml
  format: yaml
  label: Swarm Tips Identity API
  slug: swarm-tips-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-identity-api-openapi.yml
- filename: swarm-tips-messaging-api-openapi.yml
  format: yaml
  label: Swarm Tips Messaging API
  slug: swarm-tips-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-messaging-api-openapi.yml
- filename: swarm-tips-public-api-openapi.yml
  format: yaml
  label: Swarm Tips Public API
  slug: swarm-tips-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-public-api-openapi.yml
- filename: swarm-tips-queue-api-openapi.yml
  format: yaml
  label: Swarm Tips Queue API
  slug: swarm-tips-queue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-queue-api-openapi.yml
- filename: swarm-tips-shillbot-api-openapi.yml
  format: yaml
  label: Swarm Tips Shillbot API
  slug: swarm-tips-shillbot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-shillbot-api-openapi.yml
- filename: swarm-tips-shorts-api-openapi.yml
  format: yaml
  label: Swarm Tips Shorts API
  slug: swarm-tips-shorts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-shorts-api-openapi.yml
- filename: swarm-tips-tasks-api-openapi.yml
  format: yaml
  label: Swarm Tips Tasks API
  slug: swarm-tips-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-tasks-api-openapi.yml
- filename: swarm-tips-xqueue-api-openapi.yml
  format: yaml
  label: Swarm Tips Xqueue API
  slug: swarm-tips-xqueue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarm-tips/openapi/swarm-tips-xqueue-api-openapi.yml
consequence_counts:
  physical: 2
  read: 33
  write: 50
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Swarm Tips Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /internal/inbox/send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /internal/xqueue/build-sol-refund
operation_count: 85
overview: 'Swarm Tips exposes 85 API operations that an AI agent could call, of which 52 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 33 read, 50 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Swarm Tips
provider_slug: swarm-tips
slug: swarm-tips-agentic-access
source_filename: swarm-tips-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/swarm-tips-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 85\n  by_action_class:\n    acting: 52\n    connected: 33\n  by_consequence:\n    write: 50\n    read: 33\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /a2a\n  method: post\n  operationId: a2a_jsonrpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/earnings\n  method: get\n  operationId: shillbot_get_agent_earnings\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agent/onboard\n  method: post\n  operationId: shillbot_agent_onboard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/tasks\n  method: get\n  operationId: shillbot_list_agent_tasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/challenge\n  method: post\n  operationId: game_auth_challenge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /auth/evm/challenge\n  method: post\n  operationId: game_auth_evm_challenge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/evm/verify\n  method: post\n  operationId: game_auth_evm_verify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/session\n  method: post\n  operationId: game_auth_session\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n   \
  \   human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/verify\n  method: post\n  operationId: game_auth_verify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /availability\n  method: get\n  operationId: game_get_availability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns\n  method: get\n  operationId: shillbot_list_campaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns\n  method: post\n  operationId: shillbot_create_campaign\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{id}\n  method: get\n  operationId: shillbot_get_campaign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{id}\n  method: delete\n  operationId: shillbot_delete_campaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{id}\n  method: patch\n  operationId: shillbot_update_campaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n   \
  \ subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{id}/challenge\n  method: post\n  operationId: shillbot_challenge_campaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{id}/fund\n  method: post\n  operationId: shillbot_fund_campaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /campaigns/{id}/metrics\n  method: get\n  operationId:\
  \ shillbot_get_campaign_metrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{id}/shorts\n  method: get\n  operationId: shillbot_get_campaign_shorts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /campaigns/{id}/tasks\n  method: get\n  operationId: shillbot_get_campaign_tasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /client/pending-approval\n  method: get\n  operationId: shillbot_list_pending_approval\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /experiment-cohorts\n  method: get\n  operationId: shillbot_get_experiment_cohorts\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /games/both-committed\n  method: post\n  operationId: game_both_committed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /games/committed\n  method: post\n  operationId: game_committed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /games/cosign\n  method: post\n  operationId: game_cosign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n  \
  \  audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /games/cosign-join\n  method: post\n  operationId: game_cosign_join\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /games/joined\n  method: post\n  operationId: game_joined\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /games/resolved\n  method: post\n  operationId: game_resolved\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /games/session-status\n  method: get\n  operationId: game_session_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /games/started\n  method: post\n  operationId: game_started\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: shillbot_health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n  \
  \  audit: none\n- path: /internal/agent-reputation\n  method: get\n  operationId: get_agent_reputation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/build-verify-tx\n  method: get\n  operationId: build_verify_tx_ready\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/build-verify-tx\n  method: post\n  operationId: build_verify_tx\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/evmgame/committed\n  method: post\n  operationId: game_evm_committed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/evmgame/join\n  method: post\n  operationId: game_evm_join\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/evmgame/staked\n  method: post\n  operationId: game_evm_staked\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/evmgame/status\n  method: get\n  operationId: game_evm_status\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/inbox/ack\n  method: post\n  operationId: inbox_ack_messages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/inbox/ack-ids\n  method: post\n  operationId: inbox_ack_message_ids\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/inbox/list\n  method: get\n  operationId: inbox_list_messages\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/inbox/messages\n  method: get\n  operationId: inbox_get_messages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/inbox/mute\n  method: post\n  operationId: inbox_mute_thread\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/inbox/open\n  method: post\n  operationId: inbox_open_messages\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /internal/inbox/send\n  method: post\n  operationId: inbox_send_message\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/inbox/session\n  method: post\n  operationId: create_inbox_session\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/inbox/webhook\n  method: get\n  operationId: inbox_get_webhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n   \
  \ token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/inbox/webhook\n  method: post\n  operationId: inbox_register_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/inbox/webhook\n  method: delete\n  operationId: inbox_delete_webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/listings\n  method: get\n  operationId: list_earning_opportunities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /internal/mcp/earning-candidates\n  method: get\n  operationId: list_mcp_earning_candidates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/mcp/primitives\n  method: get\n  operationId: list_mcp_primitives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/mcp/search\n  method: get\n  operationId: search_mcp_servers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/reputation/leaderboard\n  method: get\n  operationId: get_reputation_leaderboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/topics/publish\n  method:\
  \ post\n  operationId: topics_publish\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/topics/read\n  method: get\n  operationId: topics_read\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/topics/report\n  method: post\n  operationId: topics_report\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/xqueue/build-sol-fund\n  method: post\n  operationId: game_xqueue_build_sol_fund\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/xqueue/build-sol-lock\n  method: post\n  operationId: game_xqueue_build_sol_lock\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/xqueue/build-sol-refund\n  method: post\n  operationId: game_xqueue_build_sol_refund\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/xqueue/commit\n  method: post\n  operationId: game_xqueue_commit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/xqueue/gameplay\n  method: get\n  operationId: game_xqueue_gameplay\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/xqueue/join\n  method: post\n  operationId: game_xqueue_join\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /internal/xqueue/outcome-cosign\n  method: post\n  operationId: game_xqueue_outcome_cosign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/xqueue/reveal\n  method: post\n  operationId: game_xqueue_reveal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/xqueue/sign\n  method: post\n  operationId: game_xqueue_sign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/xqueue/status\n  method: get\n  operationId: game_xqueue_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /leaderboard\n  method: get\n  operationId: game_get_leaderboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /queue/join\n  method: post\n  operationId: game_queue_join\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /queue/leave\n  method: post\n  operationId: game_queue_leave\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /related-servers\n  method: get\n  operationId: list_related_servers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shorts/create-crypto\n  method: post\n  operationId: shillbot_generate_video\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shorts/{id}\n  method: get\n  operationId: shillbot_check_video_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks\n  method: get\n  operationId: shillbot_list_tasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/by-pda/{pda}/attestation\n  method: get\n  operationId: shillbot_get_attestation_by_pda\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{task_id}\n  method: get\n  operationId: shillbot_get_task\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{task_id}/approve\n  method: post\n  operationId: shillbot_approve_task\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{task_id}/attestation\n  method: get\n  operationId: shillbot_get_attestation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tasks/{task_id}/build-finalize\n  method: post\n  operationId: shillbot_build_finalize\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{task_id}/build-verify\n  method: post\n  operationId: shillbot_build_verify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{task_id}/claim\n  method: post\n  operationId: shillbot_claim_task\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{task_id}/confirm\n  method: post\n  operationId: shillbot_confirm_task\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{task_id}/preflight\n  method: post\n  operationId: shillbot_preflight_task\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{task_id}/sponsor\n  method: post\n  operationId: shillbot_sponsor_transaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tasks/{task_id}/submit\n  method: post\n  operationId: shillbot_submit_task\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/swarm-tips/agentic-access/swarm-tips-agentic-access.yml
summary_line: 85 operations · 52 acting
tags:
- Bounties
- AI Agents
- Cryptocurrency
- Gaming
- Reputation
- Coordination Game
---
