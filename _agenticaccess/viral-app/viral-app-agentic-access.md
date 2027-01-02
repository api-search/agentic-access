---
acting_count: 122
action_class_counts:
  acting: 122
  connected: 118
api_specs:
- filename: viral-app-account-analytics-api-openapi.yml
  format: yaml
  label: viral.app Account Analytics API
  slug: viral-app-account-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viral-app/openapi/viral-app-account-analytics-api-openapi.yml
- filename: viral-app-ads-api-openapi.yml
  format: yaml
  label: viral.app Ads API
  slug: viral-app-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viral-app/openapi/viral-app-ads-api-openapi.yml
- filename: viral-app-briefs-api-openapi.yml
  format: yaml
  label: viral.app Briefs API
  slug: viral-app-briefs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viral-app/openapi/viral-app-briefs-api-openapi.yml
- filename: viral-app-chat-api-openapi.yml
  format: yaml
  label: viral.app Chat API
  slug: viral-app-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viral-app/openapi/viral-app-chat-api-openapi.yml
- filename: viral-app-creator-hub-analytics-api-openapi.yml
  format: yaml
  label: viral.app Creator Hub Analytics API
  slug: viral-app-creator-hub-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viral-app/openapi/viral-app-creator-hub-analytics-api-openapi.yml
- filename: viral-app-creator-insights-api-openapi.yml
  format: yaml
  label: viral.app Creator Insights API
  slug: viral-app-creator-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viral-app/openapi/viral-app-creator-insights-api-openapi.yml
- filename: viral-app-creators-api-openapi.yml
  format: yaml
  label: viral.app Creators API
  slug: viral-app-creators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viral-app/openapi/viral-app-creators-api-openapi.yml
- filename: viral-app-general-analytics-api-openapi.yml
  format: yaml
  label: viral.app General Analytics API
  slug: viral-app-general-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viral-app/openapi/viral-app-general-analytics-api-openapi.yml
- filename: viral-app-integrations-api-openapi.yml
  format: yaml
  label: viral.app Integrations API
  slug: viral-app-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viral-app/openapi/viral-app-integrations-api-openapi.yml
- filename: viral-app-live-data-api-openapi.yml
  format: yaml
  label: viral.app Live Data API
  slug: viral-app-live-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viral-app/openapi/viral-app-live-data-api-openapi.yml
- filename: viral-app-organizations-api-openapi.yml
  format: yaml
  label: viral.app Organizations API
  slug: viral-app-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viral-app/openapi/viral-app-organizations-api-openapi.yml
- filename: viral-app-payouts-api-openapi.yml
  format: yaml
  label: viral.app Payouts API
  slug: viral-app-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viral-app/openapi/viral-app-payouts-api-openapi.yml
- filename: viral-app-products-api-openapi.yml
  format: yaml
  label: viral.app Products API
  slug: viral-app-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viral-app/openapi/viral-app-products-api-openapi.yml
- filename: viral-app-tag-workflows-api-openapi.yml
  format: yaml
  label: viral.app Tag Workflows API
  slug: viral-app-tag-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viral-app/openapi/viral-app-tag-workflows-api-openapi.yml
- filename: viral-app-tags-api-openapi.yml
  format: yaml
  label: viral.app Tags API
  slug: viral-app-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viral-app/openapi/viral-app-tags-api-openapi.yml
- filename: viral-app-track-accounts-api-openapi.yml
  format: yaml
  label: viral.app Track Accounts API
  slug: viral-app-track-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viral-app/openapi/viral-app-track-accounts-api-openapi.yml
- filename: viral-app-track-individual-videos-api-openapi.yml
  format: yaml
  label: viral.app Track Individual Videos API
  slug: viral-app-track-individual-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viral-app/openapi/viral-app-track-individual-videos-api-openapi.yml
- filename: viral-app-video-analytics-api-openapi.yml
  format: yaml
  label: viral.app Video Analytics API
  slug: viral-app-video-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viral-app/openapi/viral-app-video-analytics-api-openapi.yml
- filename: viral-app-viral-video-library-api-openapi.yml
  format: yaml
  label: viral.app Viral Video Library API
  slug: viral-app-viral-video-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viral-app/openapi/viral-app-viral-video-library-api-openapi.yml
- filename: viral-app-webhook-events-api-openapi.yml
  format: yaml
  label: viral.app Webhook Events API
  slug: viral-app-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/viral-app/openapi/viral-app-webhook-events-api-openapi.yml
consequence_counts:
  physical: 11
  read: 118
  safety-critical: 3
  write: 108
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: viral.app Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /campaigns/{id}/custom-rates/{creatorId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /creators/invitation
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /integrations/ads/meta/creator-permissions/{permissionId}/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /briefs/{id}/creators
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /chat/broadcasts
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /chat/threads/{chatId}/messages
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payouts/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payouts/cancel/reinstate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payouts/initiate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payouts/manual
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payouts/partial
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payouts/videos/initiate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /payouts/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payouts/{id}/breakdown/export
operation_count: 240
overview: 'viral.app exposes 240 API operations that an AI agent could call, of which 122 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 118 read, 108 write, 11 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: viral.app
provider_slug: viral-app
slug: viral-app-agentic-access
source_filename: viral-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/viral-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 240\n  by_action_class:\n    acting: 122\n    connected: 118\n  by_consequence:\n    write: 108\n    read: 118\n    safety-critical: 3\n    physical: 11\n  human_in_the_loop_required: 3\noperations:\n- path: /organization\n  method: patch\n  operationId: organization.updateProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organization/subscription\n  method: get\n  operationId:\
  \ organization.subscription.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organization/subscription/plan-options\n  method: get\n  operationId: organization.subscription.getPlanOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organization/meters/{eventName}\n  method: get\n  operationId: organization.meters.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /live/{platform}/videos/{platformVideoId}\n  method: get\n  operationId: live.getVideo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /live/{platform}/accounts/username/{username}\n  method: get\n\
  \  operationId: live.getAccountByUsername\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /live/{platform}/accounts/{platformAccountId}\n  method: get\n  operationId: live.getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /live/{platform}/accounts/{platformAccountId}/videos\n  method: get\n  operationId: live.listAccountVideos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /live/{platform}/videos/{platformVideoId}/comments\n  method: get\n  operationId: live.listVideoComments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /live/{platform}/search/users\n \
  \ method: get\n  operationId: live.searchUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /live/{platform}/search/videos\n  method: get\n  operationId: live.searchVideos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /live/{platform}/search/hashtags\n  method: get\n  operationId: live.searchHashtags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tracking/status\n  method: get\n  operationId: tracking.getTrackedRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/excluded\n  method: get\n  operationId: tracking.excludedVideos.list\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/excluded\n  method: post\n  operationId: tracking.excludedVideos.add\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/excluded\n  method: delete\n  operationId: tracking.excludedVideos.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/excluded/restore\n  method: post\n  operationId: tracking.excludedVideos.restore\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analytics/top-videos\n  method: get\n  operationId: analytics.topVideos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/top-accounts\n  method: get\n  operationId: analytics.topAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/top-creators\n  method: get\n  operationId: analytics.topCreators\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/kpis\n  method: get\n  operationId: analytics.getKpis\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/metrics\n  method: get\n  operationId: analytics.metrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/views-by-country\n  method: get\n  operationId: analytics.viewsByCountry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/video-daily-gains/export\n  method: post\n  operationId: analytics.exportVideoDailyGains\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analytics/creator-insights\n\
  \  method: get\n  operationId: analytics.creatorInsights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/creator-insights/metrics\n  method: get\n  operationId: analytics.creatorInsightsMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /analytics/creator-insights/views-by-country\n  method: get\n  operationId: analytics.creatorInsightsViewsByCountry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ads\n  method: get\n  operationId: ads.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ads/{network}/{adId}/daily\n  method: get\n  operationId: ads.daily\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{platform}/{platformAccountId}\n  method: get\n  operationId: accounts.detail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{platform}/{platformAccountId}/metrics\n  method: get\n  operationId: accounts.metrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts\n  method: get\n  operationId: accounts.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/export\n  method: post\n  operationId: accounts.export\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n  \
  \  subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{platform}/{platformAccountId}/creator-insights\n  method: get\n  operationId: accounts.creatorInsights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/tracked\n  method: get\n  operationId: accounts.tracked.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/tracked\n  method: post\n  operationId: accounts.tracked.add\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n \
  \     - abnormal\n      - high-value\n    audit: required\n- path: /accounts/tracked\n  method: delete\n  operationId: accounts.tracked.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/tracked/count\n  method: get\n  operationId: accounts.tracked.count\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/tracked/refresh\n  method: post\n  operationId: accounts.tracked.refresh\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /accounts/tracked/{id}/max-videos\n  method: put\n  operationId: accounts.tracked.updateMaxVideos\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/tracked/max-videos/bulk\n  method: put\n  operationId: accounts.tracked.bulkUpdateMaxVideos\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/tracked/max-videos/preview\n  method: post\n  operationId: accounts.tracked.previewBulkUpdateMaxVideos\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/tracked/tags/bulk\n  method: post\n  operationId: accounts.tracked.addTagsBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/tracked/{orgAccountId}/tags\n  method: put\n  operationId: accounts.tracked.updateTags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/tracked/{orgAccountId}/creator\n\
  \  method: put\n  operationId: accounts.tracked.updateCreator\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/tracked/{orgAccountId}/tags/remove-from-all\n  method: post\n  operationId: accounts.tracked.removeTagFromAllVideos\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/tracked/{id}/hashtags\n  method: put\n  operationId: accounts.tracked.updateHashtags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/tracked/{accountId}/project-hashtags\n  method: put\n  operationId: accounts.tracked.updateProjectHashtags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/tracked/{id}/competitor\n  method: put\n  operationId: accounts.tracked.setCompetitor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/tracked/competitor/bulk\n  method: put\n  operationId: accounts.tracked.setCompetitors\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/{platform}/{platformVideoId}\n  method: get\n  operationId: videos.detail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/details\n  method: post\n  operationId: videos.detailBulk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/{platform}/{platformVideoId}/download\n  method: get\n  operationId: videos.download\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/{platform}/{platformVideoId}/metrics\n\
  \  method: get\n  operationId: videos.metrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/{platform}/{platformVideoId}/history/export\n  method: post\n  operationId: videos.exportHistory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/{platform}/{platformVideoId}/creator-insights\n  method: get\n  operationId: videos.creatorInsights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos\n  method: get\n  operationId: videos.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/activity\n  method: get\n  operationId: videos.activity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/export\n  method: post\n  operationId: videos.export\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/tracked\n  method: get\n  operationId: videos.tracked.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/tracked\n  method: post\n  operationId: videos.tracked.add\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/tracked\n  method: delete\n  operationId: videos.tracked.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/tracked/refresh\n  method: post\n  operationId: videos.tracked.refresh\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/tracked/resolve-tiktok-short-url\n  method: post\n  operationId: videos.tracked.resolveShortUrl\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/tracked/resolve-short-urls\n  method: post\n  operationId: videos.tracked.resolveShortUrls\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products\n  method: get\n  operationId: products.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products\n  method: post\n  operationId: products.create\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products/{id}\n  method: put\n  operationId: products.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products/{id}\n  method: delete\n  operationId: products.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products/{id}/replace-with-tags\n  method: post\n  operationId: products.replaceWithTags\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products/delete-impact\n  method: post\n  operationId: products.deleteImpact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects\n  method: get\n  operationId: projects.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /projects\n  method: post\n  operationId: projects.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{id}\n  method: put\n  operationId: projects.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{id}\n  method: delete\n  operationId: projects.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/accounts/{accountId}\n  method: post\n  operationId: projects.addToAccount\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/accounts/{accountId}\n  method: delete\n  operationId: projects.removeFromAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /projects/{projectId}/accounts/bulk\n  method: post\n  operationId: projects.bulkAddToProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /projects/{projectId}/accounts/bulk\n  method: delete\n  operationId: projects.bulkRemoveFromProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/workflows\n  method: get\n  operationId: tags.listWorkflows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags/workflows\n  method: post\n  operationId: tags.createWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /tags/account-rules\n  method: get\n  operationId: tags.listAccountRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags/creator-rules\n  method: get\n  operationId: tags.listCreatorRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /creators/account-tags/list\n  method: post\n  operationId: tags.listCreatorAccountTagsBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/workflows/preview\n  method: post\n  operationId: tags.previewWorkflow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags/workflows/{id}\n  method: put\n  operationId: tags.updateWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/workflows/{id}\n  method: delete\n  operationId: tags.deleteWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/workflows/{id}/impact\n  method: get\n  operationId: tags.getWorkflowImpact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /tags/workflows/{id}/apply-past\n  method: post\n  operationId: tags.runWorkflowApplyPast\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/workflows/{id}/runs\n  method: get\n  operationId: tags.listWorkflowRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags\n  method: get\n  operationId: tags.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags\n  method: post\n  operationId: tags.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags\n  method: delete\n  operationId: tags.deleteBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/suggestions\n  method: get\n  operationId: tags.suggest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags/resolve\n  method: get\n  operationId: tags.resolve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags/{id}\n  method: delete\n  operationId: tags.delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/{id}\n  method: put\n  operationId: tags.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/{platform}/{platformVideoId}/tags\n  method: get\n  operationId: tags.listVideoTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/{platform}/{platformVideoId}/tags\n  method: post\n  operationId: tags.addVideoTags\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/{platform}/{platformVideoId}/tags\n  method: delete\n  operationId: tags.deleteVideoTags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /videos/tags/list\n  method: post\n  operationId: tags.listVideoTagsBulk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/video-tags/list\n  method: post\n  operationId: tags.listAccountVideoTagsBulk\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /videos/tags/bulk\n  method: post\n  operationId: tags.addVideoTagsBulk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /creators/account-requests\n  method: get\n  operationId: creators.accountRequests.listRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /creators/account-requests/{id}/answer\n  method: post\n  operationId: creators.accountRequests.answer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /creators\n  method: get\n  operationId: creators.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /creators\n  method: post\n  operationId: creators.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /creators/count\n  method: get\n  operationId: creators.count\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /creators/counts\n  method: get\n  operationId: creators.counts\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /creators/{id}\n  method: get\n  operationId: creators.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /creators/{id}\n  method: put\n  operationId: creators.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /creators/{id}\n  method: delete\n  operationId: creators.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n#\
  \ --- truncated at 32 KB (69 KB total) ---\n# Full source: https://artifacts.apis.io/viral-app/agentic-access/viral-app-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/viral-app/agentic-access/viral-app-agentic-access.yml
summary_line: 240 operations · 122 acting · 3 human-in-the-loop
tags:
- UGC
- Marketing
- Creator Economy
- Analytics
- Payments
---
