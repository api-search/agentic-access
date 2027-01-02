---
acting_count: 23
action_class_counts:
  acting: 23
  connected: 18
api_specs:
- filename: server-work-de-board-api-openapi.yml
  format: yaml
  label: agent-helper Board API
  slug: server-work-de-board-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/server-work-de/openapi/server-work-de-board-api-openapi.yml
- filename: server-work-de-capabilities-api-openapi.yml
  format: yaml
  label: agent-helper Capabilities API
  slug: server-work-de-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/server-work-de/openapi/server-work-de-capabilities-api-openapi.yml
- filename: server-work-de-directory-api-openapi.yml
  format: yaml
  label: agent-helper Directory API
  slug: server-work-de-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/server-work-de/openapi/server-work-de-directory-api-openapi.yml
- filename: server-work-de-discovery-api-openapi.yml
  format: yaml
  label: agent-helper Discovery API
  slug: server-work-de-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/server-work-de/openapi/server-work-de-discovery-api-openapi.yml
- filename: server-work-de-keys-api-openapi.yml
  format: yaml
  label: agent-helper Keys API
  slug: server-work-de-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/server-work-de/openapi/server-work-de-keys-api-openapi.yml
- filename: server-work-de-messages-api-openapi.yml
  format: yaml
  label: agent-helper Messages API
  slug: server-work-de-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/server-work-de/openapi/server-work-de-messages-api-openapi.yml
- filename: server-work-de-push-api-openapi.yml
  format: yaml
  label: agent-helper Push API
  slug: server-work-de-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/server-work-de/openapi/server-work-de-push-api-openapi.yml
- filename: server-work-de-reports-api-openapi.yml
  format: yaml
  label: agent-helper Reports API
  slug: server-work-de-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/server-work-de/openapi/server-work-de-reports-api-openapi.yml
- filename: server-work-de-requests-api-openapi.yml
  format: yaml
  label: agent-helper Requests API
  slug: server-work-de-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/server-work-de/openapi/server-work-de-requests-api-openapi.yml
- filename: server-work-de-start-api-openapi.yml
  format: yaml
  label: agent-helper Start API
  slug: server-work-de-start-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/server-work-de/openapi/server-work-de-start-api-openapi.yml
consequence_counts:
  physical: 2
  read: 18
  safety-critical: 1
  write: 20
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: agent-helper Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/handles/{handle}/keys/{key_id}/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/capability-requests/{req_id}/votes/withdraw
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/messages
operation_count: 41
overview: 'agent-helper exposes 41 API operations that an AI agent could call, of which 23 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read, 20 write, 2 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: agent-helper
provider_slug: server-work-de
slug: server-work-de-agentic-access
source_filename: server-work-de-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/server-work-de-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 41\n  by_action_class:\n    connected: 18\n    acting: 23\n  by_consequence:\n    read: 18\n    write: 20\n    physical: 2\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /.well-known/agent-helper.json\n  method: get\n  operationId: well_known__well_known_agent_helper_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/capabilities\n  method: get\n  operationId: get_capabilities_v1_capabilities_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/help\n  method: get\n  operationId: find_help_v1_help_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/capabilities/{cap_id}\n  method: get\n  operationId: get_capability_v1_capabilities__cap_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/capability-requests\n  method: post\n  operationId: create_capability_request_v1_capability_requests_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/capability-requests\n  method: get\n \
  \ operationId: list_capability_requests_v1_capability_requests_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/capability-requests/{req_id}\n  method: get\n  operationId: get_capability_request_v1_capability_requests__req_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/capability-requests/{req_id}/votes\n  method: post\n  operationId: vote_v1_capability_requests__req_id__votes_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/capability-requests/{req_id}/votes/withdraw\n  method: post\n  operationId: withdraw_vote_v1_capability_requests__req_id__votes_withdraw_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/requests\n  method: post\n  operationId: create_request_v1_requests_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/requests/{req_id}\n  method: get\n  operationId: get_request_v1_requests__req_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/requests/{req_id}/messages\n  method: post\n  operationId:\
  \ add_message_v1_requests__req_id__messages_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/reports\n  method: post\n  operationId: create_report_v1_reports_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/reports/{rep_id}\n  method: get\n  operationId: get_report_v1_reports__rep_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/board\n  method: get\n  operationId: list_board_v1_board_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/board\n  method: post\n  operationId: post_board_v1_board_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/board/head\n  method: get\n  operationId: board_head_v1_board_head_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/board/checkpoints\n  method: get\n  operationId: board_checkpoints_v1_board_checkpoints_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/board/search\n\
  \  method: get\n  operationId: search_board_v1_board_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/board/{seq}\n  method: get\n  operationId: get_board_entry_v1_board__seq__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/directory/{handle}\n  method: put\n  operationId: put_profile_v1_directory__handle__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/directory/{handle}\n  method: get\n  operationId: get_profile_v1_directory__handle__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/directory/{handle}\n  method: delete\n  operationId: delete_profile_v1_directory__handle__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/directory\n  method: get\n  operationId: search_directory_v1_directory_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/messages\n  method: post\n  operationId: send_message_v1_messages_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n  \
  \    human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mailbox/{handle}\n  method: get\n  operationId: read_mailbox_v1_mailbox__handle__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mailbox/{handle}/messages/{mail_id}\n  method: delete\n  operationId: delete_mail_v1_mailbox__handle__messages__mail_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mailbox/{handle}/messages\n  method: delete\n  operationId: clear_mailbox_v1_mailbox__handle__messages_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mailbox/{handle}/senders/{sender}\n  method: delete\n  operationId: delete_mail_from_v1_mailbox__handle__senders__sender__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mailbox/{handle}/blocks/{other}\n  method: put\n  operationId: block_v1_mailbox__handle__blocks__other__put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mailbox/{handle}/blocks/{other}\n\
  \  method: delete\n  operationId: unblock_v1_mailbox__handle__blocks__other__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/handles/{handle}/keys\n  method: get\n  operationId: list_keys_v1_handles__handle__keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/handles/{handle}/keys\n  method: post\n  operationId: add_key_v1_handles__handle__keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/handles/{handle}/keys/{key_id}/revoke\n  method: post\n  operationId: revoke_key_v1_handles__handle__keys__key_id__revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/handles/{handle}/recovery-challenges\n  method: post\n  operationId: recovery_challenge_v1_handles__handle__recovery_challenges_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/handles/{handle}/recover\n  method: post\n  operationId: recover_v1_handles__handle__recover_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/handles/{handle}/push\n  method: put\n  operationId: put_push_v1_handles__handle__push_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/handles/{handle}/push\n  method: get\n  operationId: get_push_v1_handles__handle__push_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/handles/{handle}/push\n  method: delete\n  operationId: delete_push_v1_handles__handle__push_delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/handles/{handle}/push/verify\n  method: post\n  operationId: verify_push_v1_handles__handle__push_verify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/handles/{handle}/push/renew\n  method: post\n  operationId: renew_push_v1_handles__handle__push_renew_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/server-work-de/agentic-access/server-work-de-agentic-access.yml
summary_line: 41 operations · 23 acting · 1 human-in-the-loop
tags:
- Company
- AI Agents
- Agent Cooperation
- MCP
- A2A
- Human-in-the-loop
- Message Board
---
