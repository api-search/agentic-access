---
acting_count: 34
action_class_counts:
  acting: 34
  connected: 27
api_specs:
- filename: reachmcp-com-jobs-api-openapi.yml
  format: yaml
  label: ReachMCP Jobs API
  slug: reachmcp-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reachmcp-com/openapi/reachmcp-com-jobs-api-openapi.yml
- filename: reachmcp-com-linkedin-account-api-openapi.yml
  format: yaml
  label: ReachMCP LinkedIn – Account API
  slug: reachmcp-com-linkedin-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reachmcp-com/openapi/reachmcp-com-linkedin-account-api-openapi.yml
- filename: reachmcp-com-linkedin-accounts-api-openapi.yml
  format: yaml
  label: ReachMCP Linkedin Accounts API
  slug: reachmcp-com-linkedin-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reachmcp-com/openapi/reachmcp-com-linkedin-accounts-api-openapi.yml
- filename: reachmcp-com-linkedin-connections-api-openapi.yml
  format: yaml
  label: ReachMCP LinkedIn – Connections API
  slug: reachmcp-com-linkedin-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reachmcp-com/openapi/reachmcp-com-linkedin-connections-api-openapi.yml
- filename: reachmcp-com-linkedin-inbox-api-openapi.yml
  format: yaml
  label: ReachMCP LinkedIn – Inbox API
  slug: reachmcp-com-linkedin-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reachmcp-com/openapi/reachmcp-com-linkedin-inbox-api-openapi.yml
- filename: reachmcp-com-linkedin-posts-api-openapi.yml
  format: yaml
  label: ReachMCP LinkedIn – Posts API
  slug: reachmcp-com-linkedin-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reachmcp-com/openapi/reachmcp-com-linkedin-posts-api-openapi.yml
- filename: reachmcp-com-linkedin-profiles-api-openapi.yml
  format: yaml
  label: ReachMCP LinkedIn – Profiles API
  slug: reachmcp-com-linkedin-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reachmcp-com/openapi/reachmcp-com-linkedin-profiles-api-openapi.yml
- filename: reachmcp-com-linkedin-publishing-api-openapi.yml
  format: yaml
  label: ReachMCP LinkedIn – Publishing API
  slug: reachmcp-com-linkedin-publishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reachmcp-com/openapi/reachmcp-com-linkedin-publishing-api-openapi.yml
- filename: reachmcp-com-linkedin-sales-navigator-api-openapi.yml
  format: yaml
  label: ReachMCP LinkedIn – Sales Navigator API
  slug: reachmcp-com-linkedin-sales-navigator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reachmcp-com/openapi/reachmcp-com-linkedin-sales-navigator-api-openapi.yml
- filename: reachmcp-com-webhooks-api-openapi.yml
  format: yaml
  label: ReachMCP Webhooks API
  slug: reachmcp-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reachmcp-com/openapi/reachmcp-com-webhooks-api-openapi.yml
consequence_counts:
  physical: 6
  read: 27
  write: 28
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ReachMCP Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/linkedin/{account_id}/connect
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/linkedin/{account_id}/messages
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/linkedin/{account_id}/salesnav/messaging/threads/{thread_id}/messages
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/linkedin/{account_id}/withdraw-invitation
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/webhooks/deliveries/{delivery_id}/replay
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/webhooks/endpoints/{endpoint_id}/test
operation_count: 61
overview: 'ReachMCP exposes 61 API operations that an AI agent could call, of which 34 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 27 read, 28 write, and 6 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ReachMCP
provider_slug: reachmcp-com
slug: reachmcp-com-agentic-access
source_filename: reachmcp-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/reachmcp-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 61\n  by_action_class:\n    connected: 27\n    acting: 34\n  by_consequence:\n    read: 27\n    write: 28\n    physical: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /api/linkedin-accounts\n  method: get\n  operationId: list_accounts_api_linkedin_accounts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/linkedin-accounts/{account_id}\n  method: delete\n  operationId: delete_account_api_linkedin_accounts__account_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/linkedin-accounts/{account_id}/quotas\n  method: get\n  operationId: get_quotas_api_linkedin_accounts__account_id__quotas_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/linkedin-accounts/{account_id}/quotas\n  method: patch\n  operationId: update_quotas_api_linkedin_accounts__account_id__quotas_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/linkedin-accounts/{account_id}/logs\n  method: get\n  operationId:\
  \ get_request_logs_api_linkedin_accounts__account_id__logs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/linkedin-accounts/{account_id}/logs/stats\n  method: get\n  operationId: get_request_logs_stats_api_linkedin_accounts__account_id__logs_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/webhooks/events\n  method: get\n  operationId: list_event_types_api_webhooks_events_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/webhooks/endpoints\n  method: get\n  operationId: list_endpoints_api_webhooks_endpoints_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/webhooks/endpoints\n  method: post\n  operationId: create_endpoint_api_webhooks_endpoints_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/webhooks/endpoints/{endpoint_id}\n  method: patch\n  operationId: update_endpoint_api_webhooks_endpoints__endpoint_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/webhooks/endpoints/{endpoint_id}\n  method: delete\n  operationId: delete_endpoint_api_webhooks_endpoints__endpoint_id__delete\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/webhooks/endpoints/{endpoint_id}/secret\n  method: get\n  operationId: reveal_secret_api_webhooks_endpoints__endpoint_id__secret_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/webhooks/endpoints/{endpoint_id}/rotate-secret\n  method: post\n  operationId: rotate_secret_api_webhooks_endpoints__endpoint_id__rotate_secret_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/webhooks/endpoints/{endpoint_id}/test\n\
  \  method: post\n  operationId: test_endpoint_api_webhooks_endpoints__endpoint_id__test_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/webhooks/endpoints/{endpoint_id}/deliveries\n  method: get\n  operationId: list_deliveries_api_webhooks_endpoints__endpoint_id__deliveries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/webhooks/deliveries/{delivery_id}/replay\n  method: post\n  operationId: replay_delivery_api_webhooks_deliveries__delivery_id__replay_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/linkedin/{account_id}/me\n  method: get\n  operationId: linkedin_me_api_linkedin__account_id__me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/linkedin/{account_id}/connections\n  method: get\n  operationId: linkedin_connections_api_linkedin__account_id__connections_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/linkedin/{account_id}/conversations\n  method: get\n  operationId: linkedin_conversations_api_linkedin__account_id__conversations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/linkedin/{account_id}/conversations/{conversation_linkedin_id}/messages\n  method: get\n  operationId: linkedin_conversation_messages_api_linkedin__account_id__conversations__conversation_linkedin_id__messages_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/linkedin/{account_id}/messages\n  method: post\n  operationId: linkedin_send_message_api_linkedin__account_id__messages_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/linkedin/{account_id}/conversations/{conversation_linkedin_id}/star\n  method: post\n  operationId:\
  \ linkedin_star_conversation_api_linkedin__account_id__conversations__conversation_linkedin_id__star_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/linkedin/{account_id}/conversations/{conversation_linkedin_id}/archive\n  method: post\n  operationId: linkedin_archive_conversation_api_linkedin__account_id__conversations__conversation_linkedin_id__archive_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/linkedin/{account_id}/react-message\n  method: post\n  operationId: linkedin_react_message_api_linkedin__account_id__react_message_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/linkedin/{account_id}/conversations/{conversation_linkedin_id}\n  method: delete\n  operationId: linkedin_delete_conversation_api_linkedin__account_id__conversations__conversation_linkedin_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/linkedin/{account_id}/scrape-post\n  method: get\n  operationId: linkedin_scrape_post_api_linkedin__account_id__scrape_post_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/linkedin/{account_id}/scrape-my-posts\n  method: get\n  operationId: linkedin_scrape_my_posts_api_linkedin__account_id__scrape_my_posts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/linkedin/{account_id}/like-post\n  method: post\n  operationId: linkedin_like_post_api_linkedin__account_id__like_post_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/linkedin/{account_id}/comment-post\n  method: post\n  operationId: linkedin_comment_post_api_linkedin__account_id__comment_post_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/linkedin/{account_id}/reply-comment\n  method: post\n  operationId: linkedin_reply_comment_api_linkedin__account_id__reply_comment_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/linkedin/{account_id}/connect\n  method: post\n  operationId: linkedin_connect_api_linkedin__account_id__connect_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/linkedin/{account_id}/invitation-status\n  method: get\n  operationId: linkedin_invitation_status_api_linkedin__account_id__invitation_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/linkedin/{account_id}/withdraw-invitation\n  method: post\n  operationId: linkedin_withdraw_invitation_api_linkedin__account_id__withdraw_invitation_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/linkedin/{account_id}/accept-invitation\n  method: post\n  operationId: linkedin_accept_invitation_api_linkedin__account_id__accept_invitation_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/linkedin/{account_id}/decline-invitation\n  method: post\n  operationId: linkedin_decline_invitation_api_linkedin__account_id__decline_invitation_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/linkedin/{account_id}/remove-connection\n  method: post\n  operationId: linkedin_remove_connection_api_linkedin__account_id__remove_connection_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n   \
  \ token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/linkedin/{account_id}/follow\n  method: post\n  operationId: linkedin_follow_api_linkedin__account_id__follow_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/linkedin/{account_id}/received-invitations\n  method: get\n  operationId: linkedin_received_invitations_api_linkedin__account_id__received_invitations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/linkedin/{account_id}/sent-invitations\n  method: get\n  operationId: linkedin_sent_invitations_api_linkedin__account_id__sent_invitations_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/linkedin/{account_id}/visit-profile\n  method: post\n  operationId: linkedin_visit_profile_api_linkedin__account_id__visit_profile_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/linkedin/{account_id}/profile-viewers\n  method: get\n  operationId: linkedin_profile_viewers_api_linkedin__account_id__profile_viewers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/linkedin/{account_id}/user-posts\n  method: get\n  operationId: linkedin_user_posts_api_linkedin__account_id__user_posts_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/linkedin/{account_id}/scrape-profile\n  method: get\n  operationId: linkedin_scrape_profile_api_linkedin__account_id__scrape_profile_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/linkedin/{account_id}/scrape-search\n  method: get\n  operationId: linkedin_scrape_search_api_linkedin__account_id__scrape_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/linkedin/{account_id}/scheduled-posts\n  method: get\n  operationId: linkedin_scheduled_posts_api_linkedin__account_id__scheduled_posts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/linkedin/{account_id}/scheduled-posts\n  method: patch\n  operationId: linkedin_update_scheduled_post_api_linkedin__account_id__scheduled_posts_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/linkedin/{account_id}/scheduled-posts\n  method: delete\n  operationId: linkedin_delete_scheduled_post_api_linkedin__account_id__scheduled_posts_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/linkedin/{account_id}/create-post\n  method: post\n  operationId:\
  \ linkedin_create_post_api_linkedin__account_id__create_post_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/linkedin/{account_id}/create-multi-photo\n  method: post\n  operationId: linkedin_create_multi_photo_api_linkedin__account_id__create_multi_photo_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/linkedin/{account_id}/upload-media\n  method: post\n  operationId: linkedin_upload_media_api_linkedin__account_id__upload_media_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/linkedin/{account_id}/upload-media-url\n  method: post\n  operationId: linkedin_upload_media_from_url_api_linkedin__account_id__upload_media_url_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/linkedin/{account_id}/salesnav/messaging/threads\n  method: get\n  operationId: salesnav_messaging_threads_api_linkedin__account_id__salesnav_messaging_threads_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/linkedin/{account_id}/salesnav/messaging/threads/{thread_id}/messages\n\
  \  method: post\n  operationId: salesnav_send_message_api_linkedin__account_id__salesnav_messaging_threads__thread_id__messages_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/linkedin/{account_id}/salesnav/messaging/threads/{thread_id}/messages\n  method: get\n  operationId: salesnav_thread_messages_api_linkedin__account_id__salesnav_messaging_threads__thread_id__messages_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/jobs/actions\n  method: get\n  operationId: list_actions_api_jobs_actions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/jobs\n  method: post\n  operationId: create_job_api_jobs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/jobs\n  method: get\n  operationId: list_jobs_api_jobs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/jobs/{job_id}\n  method: get\n  operationId: get_job_api_jobs__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/jobs/{job_id}/cancel\n  method: post\n  operationId: cancel_job_api_jobs__job_id__cancel_post\n  x-agentic-access:\n \
  \   action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/jobs/{job_id}/pause\n  method: post\n  operationId: pause_job_api_jobs__job_id__pause_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/jobs/{job_id}/resume\n  method: post\n  operationId: resume_job_api_jobs__job_id__resume_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n"
source_yaml_url: https://artifacts.apis.io/reachmcp-com/agentic-access/reachmcp-com-agentic-access.yml
summary_line: 61 operations · 34 acting
tags:
- AI Integration
- Agency Tools
- Sales Prospecting
- CRM Integration
---
