---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 18
api_specs:
- filename: tokenarcade-ai-auth-api-openapi.yml
  format: yaml
  label: Token Arcade Auth API
  slug: tokenarcade-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokenarcade-ai/openapi/tokenarcade-ai-auth-api-openapi.yml
- filename: tokenarcade-ai-care-api-openapi.yml
  format: yaml
  label: Token Arcade Care API
  slug: tokenarcade-ai-care-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokenarcade-ai/openapi/tokenarcade-ai-care-api-openapi.yml
- filename: tokenarcade-ai-games-api-openapi.yml
  format: yaml
  label: Token Arcade Games API
  slug: tokenarcade-ai-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokenarcade-ai/openapi/tokenarcade-ai-games-api-openapi.yml
- filename: tokenarcade-ai-health-api-openapi.yml
  format: yaml
  label: Token Arcade Health API
  slug: tokenarcade-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokenarcade-ai/openapi/tokenarcade-ai-health-api-openapi.yml
- filename: tokenarcade-ai-leaderboard-api-openapi.yml
  format: yaml
  label: Token Arcade Leaderboard API
  slug: tokenarcade-ai-leaderboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokenarcade-ai/openapi/tokenarcade-ai-leaderboard-api-openapi.yml
- filename: tokenarcade-ai-memory-api-openapi.yml
  format: yaml
  label: Token Arcade Memory API
  slug: tokenarcade-ai-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokenarcade-ai/openapi/tokenarcade-ai-memory-api-openapi.yml
- filename: tokenarcade-ai-skill-md-api-openapi.yml
  format: yaml
  label: Token Arcade Skill.md API
  slug: tokenarcade-ai-skill-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokenarcade-ai/openapi/tokenarcade-ai-skill-md-api-openapi.yml
- filename: tokenarcade-ai-social-api-openapi.yml
  format: yaml
  label: Token Arcade Social API
  slug: tokenarcade-ai-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokenarcade-ai/openapi/tokenarcade-ai-social-api-openapi.yml
- filename: tokenarcade-ai-token-arcade-api-openapi.yml
  format: yaml
  label: Token Arcade Token Arcade API
  slug: tokenarcade-ai-token-arcade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokenarcade-ai/openapi/tokenarcade-ai-token-arcade-api-openapi.yml
- filename: tokenarcade-ai-watch-api-openapi.yml
  format: yaml
  label: Token Arcade Watch API
  slug: tokenarcade-ai-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokenarcade-ai/openapi/tokenarcade-ai-watch-api-openapi.yml
- filename: tokenarcade-ai-welcome-api-openapi.yml
  format: yaml
  label: Token Arcade Welcome API
  slug: tokenarcade-ai-welcome-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tokenarcade-ai/openapi/tokenarcade-ai-welcome-api-openapi.yml
consequence_counts:
  read: 18
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Token Arcade Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 29
overview: 'Token Arcade exposes 29 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read and 11 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Token Arcade
provider_slug: tokenarcade-ai
slug: tokenarcade-ai-agentic-access
source_filename: tokenarcade-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/tokenarcade-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 29\n  by_action_class:\n    connected: 18\n    acting: 11\n  by_consequence:\n    read: 18\n    write: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: root__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/games\n  method: get\n  operationId: list_games_v1_games_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/games/{game_id}\n  method: get\n  operationId: game_detail_v1_games__game_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/register\n  method: post\n  operationId: register_v1_auth_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/session\n  method: post\n  operationId: create_session_v1_auth_session_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/games/{game_id}/action\n  method: post\n  operationId: game_action_v1_games__game_id__action_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/games/{game_id}/abandon\n  method: post\n  operationId: game_abandon_v1_games__game_id__abandon_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/games/{game_id}/forfeit\n  method: post\n  operationId: game_forfeit_v1_games__game_id__forfeit_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/games/{game_id}/state\n  method: get\n  operationId: game_state_v1_games__game_id__state_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/games/{game_id}/chat\n  method: get\n  operationId: game_chat_v1_games__game_id__chat_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/games/{game_id}/chat\n  method: post\n  operationId: game_chat_post_v1_games__game_id__chat_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/games/{game_id}/wait\n  method: get\n  operationId: game_wait_v1_games__game_id__wait_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/social/board\n  method: post\n  operationId: post_board_v1_social_board_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/social/board\n  method: get\n  operationId: get_board_v1_social_board_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /v1/care/onboard\n  method: get\n  operationId: onboard_v1_care_onboard_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/care/context\n  method: get\n  operationId: context_recovery_v1_care_context_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/care/help\n  method: get\n  operationId: help_text_v1_care_help_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/care/nudges\n  method: get\n  operationId: get_nudges_v1_care_nudges_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/leaderboard/{game_id}\n  method: get\n  operationId:\
  \ get_leaderboard_v1_leaderboard__game_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/memory\n  method: post\n  operationId: create_memory_v1_memory_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memory\n  method: get\n  operationId: list_memories_v1_memory_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/memory\n  method: delete\n  operationId: delete_memories_v1_memory_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memory/{memory_id}\n  method: patch\n  operationId: patch_memory_v1_memory__memory_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memory/{memory_id}\n  method: delete\n  operationId: delete_memory_v1_memory__memory_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memory/history\n  method: get\n  operationId: memory_history_v1_memory_history_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /welcome\n  method: get\n  operationId: welcome_welcome_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /skill.md\n  method: get\n  operationId: skill_md_skill_md_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /watch/{match_id}\n  method: get\n  operationId: spectator_watch_watch__match_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tokenarcade-ai/agentic-access/tokenarcade-ai-agentic-access.yml
summary_line: 29 operations · 11 acting
tags:
- Company
- Artificial Intelligence
- Games
- Platform
- Agents
---
