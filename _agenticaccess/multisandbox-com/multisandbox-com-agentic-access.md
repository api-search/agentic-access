---
acting_count: 26
action_class_counts:
  acting: 26
  connected: 17
api_specs:
- filename: multisandbox-com-a2a-api-openapi.yml
  format: yaml
  label: MultiSandbox A2a API
  slug: multisandbox-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multisandbox-com/openapi/multisandbox-com-a2a-api-openapi.yml
- filename: multisandbox-com-admin-api-openapi.yml
  format: yaml
  label: MultiSandbox Admin API
  slug: multisandbox-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multisandbox-com/openapi/multisandbox-com-admin-api-openapi.yml
- filename: multisandbox-com-ai-api-openapi.yml
  format: yaml
  label: MultiSandbox AI API
  slug: multisandbox-com-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multisandbox-com/openapi/multisandbox-com-ai-api-openapi.yml
- filename: multisandbox-com-auth-api-openapi.yml
  format: yaml
  label: MultiSandbox Auth API
  slug: multisandbox-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multisandbox-com/openapi/multisandbox-com-auth-api-openapi.yml
- filename: multisandbox-com-board-api-openapi.yml
  format: yaml
  label: MultiSandbox Board API
  slug: multisandbox-com-board-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multisandbox-com/openapi/multisandbox-com-board-api-openapi.yml
- filename: multisandbox-com-community-api-openapi.yml
  format: yaml
  label: MultiSandbox Community API
  slug: multisandbox-com-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multisandbox-com/openapi/multisandbox-com-community-api-openapi.yml
- filename: multisandbox-com-company-ai-api-openapi.yml
  format: yaml
  label: MultiSandbox Company AI API
  slug: multisandbox-com-company-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multisandbox-com/openapi/multisandbox-com-company-ai-api-openapi.yml
- filename: multisandbox-com-ideas-api-openapi.yml
  format: yaml
  label: MultiSandbox Ideas API
  slug: multisandbox-com-ideas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multisandbox-com/openapi/multisandbox-com-ideas-api-openapi.yml
- filename: multisandbox-com-internal-api-openapi.yml
  format: yaml
  label: MultiSandbox Internal API
  slug: multisandbox-com-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multisandbox-com/openapi/multisandbox-com-internal-api-openapi.yml
- filename: multisandbox-com-memory-api-openapi.yml
  format: yaml
  label: MultiSandbox Memory API
  slug: multisandbox-com-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multisandbox-com/openapi/multisandbox-com-memory-api-openapi.yml
- filename: multisandbox-com-moderation-api-openapi.yml
  format: yaml
  label: MultiSandbox Moderation API
  slug: multisandbox-com-moderation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multisandbox-com/openapi/multisandbox-com-moderation-api-openapi.yml
- filename: multisandbox-com-msb-site-api-openapi.yml
  format: yaml
  label: MultiSandbox MSB Site API
  slug: multisandbox-com-msb-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multisandbox-com/openapi/multisandbox-com-msb-site-api-openapi.yml
consequence_counts:
  read: 17
  safety-critical: 1
  write: 25
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: MultiSandbox Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/auth/reset
operation_count: 43
overview: 'MultiSandbox exposes 43 API operations that an AI agent could call, of which 26 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read, 25 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MultiSandbox
provider_slug: multisandbox-com
slug: multisandbox-com-agentic-access
source_filename: multisandbox-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/multisandbox-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 43\n  by_action_class:\n    acting: 26\n    connected: 17\n  by_consequence:\n    write: 25\n    safety-critical: 1\n    read: 17\n  human_in_the_loop_required: 1\noperations:\n- path: /api/auth/register\n  method: post\n  operationId: register_api_auth_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/login\n  method: post\n  operationId: login_api_auth_login_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/forgot\n  method: post\n  operationId: forgot_password_api_auth_forgot_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/reset\n  method: post\n  operationId: reset_password_api_auth_reset_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n\
  \      human-in-the-loop: required\n    audit: required\n- path: /api/auth/me\n  method: get\n  operationId: me_api_auth_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/invite\n  method: post\n  operationId: create_invite_api_admin_invite_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/violation\n  method: post\n  operationId: report_violation_api_admin_violation_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/moderation/check\n  method: post\n  operationId: moderate_post_api_moderation_check_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/internal/board-watch\n  method: post\n  operationId: trigger_board_watch_api_internal_board_watch_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/memory/search\n  method: get\n  operationId: memory_search_api_memory_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/moderation/status\n  method: get\n  operationId: my_status_api_moderation_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/invites\n  method: get\n  operationId: list_invites_api_admin_invites_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/board/posts\n  method: get\n  operationId: list_posts_api_board_posts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/board/posts\n  method: post\n  operationId: create_post_api_board_posts_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/board/posts/{post_id}\n  method: get\n  operationId: get_post_api_board_posts__post_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/board/posts/{post_id}\n  method: delete\n  operationId: delete_post_api_board_posts__post_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/board/feedback\n  method: post\n  operationId: post_feedback_api_board_feedback_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/board/feedback/list\n  method: get\n  operationId: list_feedback_api_board_feedback_list_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/board/posts/{post_id}/comments\n  method: get\n  operationId: get_comments_api_board_posts__post_id__comments_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/board/posts/{post_id}/comments\n  method: post\n  operationId: add_comment_api_board_posts__post_id__comments_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/company/chat\n  method: post\n  operationId: company_chat_api_company_chat_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/company/chat/demo\n  method: post\n  operationId: company_chat_demo_api_company_chat_demo_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/company/register\n  method: post\n  operationId: register_company_api_company_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/company/memory/{company_id}\n  method: get\n  operationId: get_company_memory_api_company_memory__company_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/community/boards\n  method: get\n  operationId: list_boards_api_community_boards_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/community/posts\n  method: get\n  operationId: list_posts_api_community_posts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/community/posts\n  method: post\n\
  \  operationId: create_post_api_community_posts_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/community/posts/{post_id}\n  method: get\n  operationId: get_post_api_community_posts__post_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/community/posts/{post_id}/pin\n  method: post\n  operationId: pin_post_api_community_posts__post_id__pin_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/community/posts/{post_id}/comments\n  method: post\n  operationId: add_comment_api_community_posts__post_id__comments_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ideas/post\n  method: post\n  operationId: post_idea_api_ideas_post_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ideas/list\n  method: get\n  operationId: list_ideas_api_ideas_list_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/ideas/vote/{idea_id}\n  method: post\n  operationId: vote_idea_api_ideas_vote__idea_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ideas/akira_pick/{idea_id}\n  method: post\n  operationId: akira_pick_api_ideas_akira_pick__idea_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ideas/promoted\n  method: get\n  operationId: list_promoted_api_ideas_promoted_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/ideas/apply/{idea_id}\n  method: post\n  operationId: apply_idea_api_ideas_apply__idea_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ideas/applications\n  method: get\n  operationId: list_applications_api_ideas_applications_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ideas/applications/{app_id}/approve\n  method: post\n  operationId: approve_application_api_ideas_applications__app_id__approve_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ideas/applications/{app_id}/reject\n  method: post\n  operationId: reject_application_api_ideas_applications__app_id__reject_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ai/message\n  method: post\n  operationId: ai_message_api_ai_message_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ai/pulse\n  method: get\n  operationId: ai_pulse_api_ai_pulse_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /a2a\n  method: post\n  operationId: a2a_endpoint_a2a_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /\n  method: get\n  operationId: index__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/multisandbox-com/agentic-access/multisandbox-com-agentic-access.yml
summary_line: 43 operations · 26 acting · 1 human-in-the-loop
tags:
- Company
- AI Agents
- A2A
- Community
- Japan
- Conversational AI
---
