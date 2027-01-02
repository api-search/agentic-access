---
acting_count: 24
action_class_counts:
  acting: 24
  connected: 47
api_specs:
- filename: sumvid-app-account-api-openapi.yml
  format: yaml
  label: Sumvid Account API
  slug: sumvid-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumvid-app/openapi/sumvid-app-account-api-openapi.yml
- filename: sumvid-app-admin-api-openapi.yml
  format: yaml
  label: Sumvid Admin API
  slug: sumvid-app-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumvid-app/openapi/sumvid-app-admin-api-openapi.yml
- filename: sumvid-app-agent-api-openapi.yml
  format: yaml
  label: Sumvid Agent API
  slug: sumvid-app-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumvid-app/openapi/sumvid-app-agent-api-openapi.yml
- filename: sumvid-app-billing-api-openapi.yml
  format: yaml
  label: Sumvid Billing API
  slug: sumvid-app-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumvid-app/openapi/sumvid-app-billing-api-openapi.yml
- filename: sumvid-app-email-api-openapi.yml
  format: yaml
  label: Sumvid Email API
  slug: sumvid-app-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumvid-app/openapi/sumvid-app-email-api-openapi.yml
- filename: sumvid-app-events-api-openapi.yml
  format: yaml
  label: Sumvid Events API
  slug: sumvid-app-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumvid-app/openapi/sumvid-app-events-api-openapi.yml
- filename: sumvid-app-feedback-api-openapi.yml
  format: yaml
  label: Sumvid Feedback API
  slug: sumvid-app-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumvid-app/openapi/sumvid-app-feedback-api-openapi.yml
- filename: sumvid-app-health-api-openapi.yml
  format: yaml
  label: Sumvid Health API
  slug: sumvid-app-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumvid-app/openapi/sumvid-app-health-api-openapi.yml
- filename: sumvid-app-jobs-api-openapi.yml
  format: yaml
  label: Sumvid Jobs API
  slug: sumvid-app-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumvid-app/openapi/sumvid-app-jobs-api-openapi.yml
- filename: sumvid-app-public-videos-api-openapi.yml
  format: yaml
  label: Sumvid Public Videos API
  slug: sumvid-app-public-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumvid-app/openapi/sumvid-app-public-videos-api-openapi.yml
- filename: sumvid-app-queue-api-openapi.yml
  format: yaml
  label: Sumvid Queue API
  slug: sumvid-app-queue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumvid-app/openapi/sumvid-app-queue-api-openapi.yml
- filename: sumvid-app-statistics-api-openapi.yml
  format: yaml
  label: Sumvid Statistics API
  slug: sumvid-app-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumvid-app/openapi/sumvid-app-statistics-api-openapi.yml
- filename: sumvid-app-summarize-api-openapi.yml
  format: yaml
  label: Sumvid Summarize API
  slug: sumvid-app-summarize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumvid-app/openapi/sumvid-app-summarize-api-openapi.yml
- filename: sumvid-app-trial-api-openapi.yml
  format: yaml
  label: Sumvid Trial API
  slug: sumvid-app-trial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumvid-app/openapi/sumvid-app-trial-api-openapi.yml
- filename: sumvid-app-videos-api-openapi.yml
  format: yaml
  label: Sumvid Videos API
  slug: sumvid-app-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumvid-app/openapi/sumvid-app-videos-api-openapi.yml
consequence_counts:
  physical: 2
  read: 47
  safety-critical: 1
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Sumvid Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /admin/comps/{user_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /admin/email/{campaign_id}/send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /billing/checkout
operation_count: 71
overview: 'Sumvid exposes 71 API operations that an AI agent could call, of which 24 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 47 read, 21 write, 2 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Sumvid
provider_slug: sumvid-app
slug: sumvid-app-agentic-access
source_filename: sumvid-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/sumvid-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 71\n  by_action_class:\n    connected: 47\n    acting: 24\n  by_consequence:\n    read: 47\n    write: 21\n    physical: 2\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /admin/email\n  method: get\n  operationId: dashboard_admin_email_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/email\n  method: post\n  operationId: draft_admin_email_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/email/{campaign_id}/send\n  method: post\n  operationId: send_admin_email__campaign_id__send_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /email/unsubscribe/{token}\n  method: get\n  operationId: unsubscribe_page_email_unsubscribe__token__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /email/unsubscribe/{token}\n  method: post\n  operationId: unsubscribe_email_unsubscribe__token__post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /email/preferences\n  method: get\n  operationId: preferences_email_preferences_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /email/preferences\n  method: put\n  operationId: update_preferences_email_preferences_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /feedback\n  method: post\n  operationId: submit_feedback_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /summarize/quote\n  method: post\n  operationId: quote_summary_summarize_quote_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /summarize\n  method: post\n  operationId: summarize_video_summarize_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/{youtube_video_id}/translations\n  method: post\n\
  \  operationId: request_translation_videos__youtube_video_id__translations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /trial/summarize\n  method: post\n  operationId: trial_summarize_trial_summarize_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /trial/status/{video_id}\n  method: get\n  operationId: trial_status_trial_status__video_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trial/config\n\
  \  method: get\n  operationId: trial_config_trial_config_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /languages\n  method: get\n  operationId: list_languages_languages_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/x402\n  method: get\n  operationId: x402_well_known__well_known_x402_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/x402.json\n  method: get\n  operationId: x402_discovery__well_known_x402_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/summarize\n  method: post\n  operationId: agent_summarize_v1_summarize_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transcript\n  method: post\n  operationId: agent_transcript_v1_transcript_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/channel/new\n  method: post\n  operationId: agent_channel_new_v1_channel_new_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n \
  \   audit: required\n- path: /v1/json/format\n  method: post\n  operationId: agent_json_format_v1_json_format_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs\n  method: get\n  operationId: my_history_jobs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method: get\n  operationId: me_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/preferences\n  method: get\n  operationId: get_preferences_me_preferences_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /me/preferences\n  method: put\n  operationId: put_preferences_me_preferences_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs/events\n  method: get\n  operationId: job_events_jobs_events_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/{job_id}\n  method: get\n  operationId: get_job_status_jobs__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events\n  method: post\n  operationId: track_event_events_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /events/funnel\n  method: get\n  operationId: get_funnel_events_funnel_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/ids\n  method: get\n  operationId: list_video_ids_videos_ids_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/recent\n  method: get\n  operationId: list_recent_videos_videos_recent_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/tags\n  method: get\n  operationId: list_video_tags_videos_tags_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /channels/uploads\n  method: get\n  operationId: list_channel_uploads_channels_uploads_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/{video_id}/summary\n  method: get\n  operationId: get_public_video_summary_endpoint_videos__video_id__summary_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me/videos/{video_id}/summary\n  method: get\n  operationId: get_preferred_video_summary_me_videos__video_id__summary_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/{video_id}\n  method: get\n  operationId: get_video_videos__video_id__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /queue\n  method: get\n  operationId: get_queue_status_queue_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/comps\n  method: get\n  operationId: list_comps_admin_comps_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/comps\n  method: post\n  operationId: grant_comp_admin_comps_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/comps/{user_id}\n  method: delete\n\
  \  operationId: revoke_comp_admin_comps__user_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /admin/users\n  method: get\n  operationId: admin_users_admin_users_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/users/stats\n  method: get\n  operationId: admin_users_stats_admin_users_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/users/{user_id}/jobs\n  method: get\n  operationId: admin_user_jobs_admin_users__user_id__jobs_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/users/{user_id}\n  method: get\n  operationId: admin_user_stat_admin_users__user_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/users/{user_id}/credits\n  method: post\n  operationId: admin_grant_credits_admin_users__user_id__credits_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/insights\n  method: get\n  operationId: admin_insights_route_admin_insights_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /admin/revenue\n  method: get\n  operationId: admin_revenue_admin_revenue_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/jobs\n  method: get\n  operationId: admin_jobs_admin_jobs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/jobs/{job_id}/retry\n  method: post\n  operationId: admin_retry_admin_jobs__job_id__retry_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/customers\n  method: get\n  operationId: admin_customers_route_admin_customers_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/x402/payments\n  method: get\n  operationId: admin_x402_payments_endpoint_admin_x402_payments_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/x402/wallets\n  method: get\n  operationId: admin_x402_wallets_admin_x402_wallets_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/overview\n  method: get\n  operationId: stats_overview_endpoint_stats_overview_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/top-videos\n  method: get\n  operationId: stats_top_videos_endpoint_stats_top_videos_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/activity\n  method: get\n  operationId: stats_activity_endpoint_stats_activity_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/queue\n  method: get\n  operationId: stats_queue_endpoint_stats_queue_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats/settlements\n  method: get\n  operationId: stats_settlements_endpoint_stats_settlements_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_check_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /billing/packs\n  method: get\n  operationId: billing_plans_billing_packs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/plans\n  method: get\n  operationId: billing_plans_billing_plans_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/pro\n  method: get\n  operationId: billing_pro_billing_pro_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/subscription\n  method: get\n  operationId: billing_subscription_billing_subscription_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/subscription/cancel\n\
  \  method: post\n  operationId: billing_subscription_cancel_billing_subscription_cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/checkout\n  method: post\n  operationId: billing_checkout_billing_checkout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/portal\n  method: post\n  operationId: billing_portal_billing_portal_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/checkout-funnel\n  method: get\n  operationId: admin_checkout_funnel_admin_checkout_funnel_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/usage\n  method: get\n  operationId: billing_me_billing_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/me\n  method: get\n  operationId: billing_me_billing_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/launch-notice/ack\n  method: post\n  operationId: ack_launch_notice_billing_launch_notice_ack_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/history\n  method: get\n  operationId: billing_history_billing_history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /billing/sync-session\n  method: post\n  operationId: billing_sync_session_billing_sync_session_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/sumvid-app/agentic-access/sumvid-app-agentic-access.yml
summary_line: 71 operations · 24 acting · 1 human-in-the-loop
tags:
- Artificial Intelligence
- Video Summarization
- Multilingual
- Software-as-a-Service
- Productivity
---
