---
acting_count: 72
action_class_counts:
  acting: 72
  connected: 64
api_specs:
- filename: seenpaid-com-accounts-api-openapi.yml
  format: yaml
  label: Seenpaid Accounts API
  slug: seenpaid-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-accounts-api-openapi.yml
- filename: seenpaid-com-analytics-api-openapi.yml
  format: yaml
  label: Seenpaid Analytics API
  slug: seenpaid-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-analytics-api-openapi.yml
- filename: seenpaid-com-api-keys-api-openapi.yml
  format: yaml
  label: Seenpaid Api Keys API
  slug: seenpaid-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-api-keys-api-openapi.yml
- filename: seenpaid-com-autopilot-api-openapi.yml
  format: yaml
  label: Seenpaid Autopilot API
  slug: seenpaid-com-autopilot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-autopilot-api-openapi.yml
- filename: seenpaid-com-billing-api-openapi.yml
  format: yaml
  label: Seenpaid Billing API
  slug: seenpaid-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-billing-api-openapi.yml
- filename: seenpaid-com-bio-api-openapi.yml
  format: yaml
  label: Seenpaid Bio API
  slug: seenpaid-com-bio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-bio-api-openapi.yml
- filename: seenpaid-com-experiments-api-openapi.yml
  format: yaml
  label: Seenpaid Experiments API
  slug: seenpaid-com-experiments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-experiments-api-openapi.yml
- filename: seenpaid-com-health-api-openapi.yml
  format: yaml
  label: Seenpaid Health API
  slug: seenpaid-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-health-api-openapi.yml
- filename: seenpaid-com-insights-api-openapi.yml
  format: yaml
  label: Seenpaid Insights API
  slug: seenpaid-com-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-insights-api-openapi.yml
- filename: seenpaid-com-media-api-openapi.yml
  format: yaml
  label: Seenpaid Media API
  slug: seenpaid-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-media-api-openapi.yml
- filename: seenpaid-com-notifications-api-openapi.yml
  format: yaml
  label: Seenpaid Notifications API
  slug: seenpaid-com-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-notifications-api-openapi.yml
- filename: seenpaid-com-posts-api-openapi.yml
  format: yaml
  label: Seenpaid Posts API
  slug: seenpaid-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-posts-api-openapi.yml
- filename: seenpaid-com-proof-api-openapi.yml
  format: yaml
  label: Seenpaid Proof API
  slug: seenpaid-com-proof-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-proof-api-openapi.yml
- filename: seenpaid-com-recycle-api-openapi.yml
  format: yaml
  label: Seenpaid Recycle API
  slug: seenpaid-com-recycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-recycle-api-openapi.yml
- filename: seenpaid-com-referrals-api-openapi.yml
  format: yaml
  label: Seenpaid Referrals API
  slug: seenpaid-com-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-referrals-api-openapi.yml
- filename: seenpaid-com-revenue-api-openapi.yml
  format: yaml
  label: Seenpaid Revenue API
  slug: seenpaid-com-revenue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-revenue-api-openapi.yml
- filename: seenpaid-com-revenue-connectors-api-openapi.yml
  format: yaml
  label: Seenpaid Revenue Connectors API
  slug: seenpaid-com-revenue-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-revenue-connectors-api-openapi.yml
- filename: seenpaid-com-stats-api-openapi.yml
  format: yaml
  label: Seenpaid Stats API
  slug: seenpaid-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-stats-api-openapi.yml
- filename: seenpaid-com-stripe-connect-api-openapi.yml
  format: yaml
  label: Seenpaid Stripe Connect API
  slug: seenpaid-com-stripe-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seenpaid-com/openapi/seenpaid-com-stripe-connect-api-openapi.yml
consequence_counts:
  physical: 2
  read: 64
  safety-critical: 4
  write: 66
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 4
kind: agentic-access
layout: agentic-access
method: generated
name: Seenpaid Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/api-keys/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/api-keys/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/revenue/{postId}/proof
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/revenue/{postId}/proof
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/billing/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/billing/checkout
operation_count: 136
overview: 'Seenpaid exposes 136 API operations that an AI agent could call, of which 72 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 64 read, 66 write, 2 physical, and 4 safety-critical.


  4 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Seenpaid
provider_slug: seenpaid-com
slug: seenpaid-com-agentic-access
source_filename: seenpaid-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/openapi.json, openapi/seenpaid-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 136\n  by_action_class:\n    connected: 64\n    acting: 72\n  by_consequence:\n    read: 64\n    write: 66\n    safety-critical: 4\n    physical: 2\n  human_in_the_loop_required: 4\noperations:\n- path: /api/posts\n  method: get\n  operationId: listPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - posts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/posts\n  method: post\n  operationId: createPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n\
  \    - posts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/posts/translate\n  method: post\n  operationId: translatePostCaption\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - posts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/posts/{id}\n  method: get\n  operationId: getPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - posts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/posts/{id}\n  method: patch\n  operationId: updatePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n  \
  \  scope:\n    - posts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/posts/{id}\n  method: delete\n  operationId: deletePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - posts:delete\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/posts/{id}/cancel\n  method: post\n  operationId: cancelPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - posts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts\n \
  \ method: get\n  operationId: listAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - accounts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts/connectable\n  method: get\n  operationId: listConnectablePlatforms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - accounts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts/{platform}/authorize-url\n  method: get\n  operationId: getAccountAuthorizeUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - accounts:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts/callback\n  method: post\n  operationId: completeAccountOAuthCallback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - accounts:write\n   \
  \ audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts/bluesky/connect\n  method: post\n  operationId: connectBlueskyAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - accounts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts/discord/connect\n  method: post\n  operationId: connectDiscordAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - accounts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts/telegram/connect\n\
  \  method: post\n  operationId: connectTelegramAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - accounts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts/x/byok\n  method: post\n  operationId: connectXByokAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - accounts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts/{id}\n  method: delete\n  operationId: disconnectAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - accounts:delete\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/media/presign\n  method: post\n  operationId: presignMediaUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - posts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/media\n  method: post\n  operationId: registerMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - posts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/media/generate\n  method: post\n  operationId: generateMediaImage\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - posts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/analytics\n  method: get\n  operationId: getOrgAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - posts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/analytics/events\n  method: get\n  operationId: getRecentAnalyticsEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - posts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/analytics/match-health\n  method: get\n  operationId: getMatchHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - posts:read\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/analytics/tracking-status\n  method: get\n  operationId: getTrackingStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - posts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/revenue\n  method: get\n  operationId: listRevenueByPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - posts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/revenue/by-account\n  method: get\n  operationId: getRevenueBySourceAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - posts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/revenue/{postId}\n  method: get\n  operationId: getPostRevenue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    scope:\n    - posts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/revenue/{postId}/proof\n  method: get\n  operationId: getPostProofStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - posts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/revenue/{postId}/proof\n  method: post\n  operationId: enablePostProof\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - posts:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/revenue/{postId}/proof\n  method: delete\n  operationId: disablePostProof\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - posts:read\n    audience: null\n    token:\n      max-ttl:\
  \ 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/proof/{token}\n  method: get\n  operationId: getPublicRevenueProof\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp\n- path: /api/insights/dna\n  method: get\n  operationId: getMoneyDna\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - posts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/insights/forecast\n  method: post\n  operationId: forecastPostRevenue\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - posts:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /api/notifications\n  method: get\n  operationId: listNotifications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - posts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/notifications/read\n  method: post\n  operationId: markAllNotificationsRead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - posts:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/notifications/prefs\n  method: get\n  operationId: getNotificationPrefs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - posts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/notifications/prefs\n\
  \  method: put\n  operationId: updateNotificationPrefs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - posts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/autopilot\n  method: get\n  operationId: getAutopilotStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - posts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/autopilot\n  method: put\n  operationId: updateAutopilotConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - posts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/autopilot/generate\n  method: post\n  operationId: generateAutopilotSuggestionsNow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - posts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/autopilot/suggestions/{id}/approve\n  method: post\n  operationId: approveAutopilotSuggestion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - posts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/autopilot/suggestions/{id}/dismiss\n  method: post\n  operationId: dismissAutopilotSuggestion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    scope:\n    - posts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/experiments\n  method: get\n  operationId: listExperiments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - posts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/experiments\n  method: post\n  operationId: createExperiment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - posts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/experiments/{id}/launch\n  method: post\n  operationId: launchExperiment\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    scope:\n    - posts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/experiments/{id}/scale\n  method: post\n  operationId: scaleExperimentWinner\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - posts:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/recycle\n  method: get\n  operationId: getRecycleStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - posts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/recycle\n  method: put\n  operationId: upsertRecycleRule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - posts:write\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/revenue-connectors\n  method: get\n  operationId: listRevenueConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - accounts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/revenue-connectors\n  method: post\n  operationId: createRevenueConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - accounts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/revenue-connectors/{provider}\n  method: delete\n  operationId: disconnectRevenueConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    scope:\n    - accounts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/bio\n  method: get\n  operationId: getBioPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - posts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/bio\n  method: put\n  operationId: upsertBioPage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - posts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/bio/{handle}\n  method: get\n  operationId: getBioPageByHandle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp\n- path: /api/api-keys\n  method: get\n  operationId: listApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/api-keys\n  method: post\n  operationId: createApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/api-keys/{id}\n  method: delete\n  operationId: revokeApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n\
  \    audit: required\n- path: /api/billing/plan\n  method: get\n  operationId: getBillingPlanStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - posts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/billing/checkout\n  method: post\n  operationId: createBillingCheckoutSession\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - org:billing\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/portal\n  method: post\n  operationId: createBillingPortalSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - org:billing\n    audience: null\n    token:\n      max-ttl: 900\n  \
  \  escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/cancel\n  method: post\n  operationId: cancelSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - org:billing\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/stripe-connect/connect\n  method: get\n  operationId: getStripeConnectAuthorizeUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - org:billing\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stripe-connect/status\n  method: get\n  operationId: getStripeConnectStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - org:billing\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stripe-connect/disconnect\n  method: post\n  operationId: disconnectStripeAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - org:billing\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/stripe-connect/label\n  method: post\n  operationId: setStripeAccountLabel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - org:billing\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/referrals\n  method: get\n  operationId: getReferralsOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stats\n  method: get\n  operationId: getPublicStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp\n- path: /health/deep\n  method: get\n  operationId: getDeepHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp\n- path: /api/posts\n  method: get\n  operationId: listPosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - posts:read\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/posts\n  method: post\n  operationId: createPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - posts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/posts/translate\n  method: post\n  operationId: translatePostCaption\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - posts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/posts/{id}\n  method: get\n  operationId: getPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - posts:read\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/posts/{id}\n  method: patch\n  operationId: updatePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - posts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/posts/{id}\n  method: delete\n  operationId: deletePost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - posts:delete\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/posts/{id}/cancel\n  method: post\n  operationId: cancelPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - posts:write\n    audience: null\n    token:\n   \
  \   max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts\n  method: get\n  operationId: listAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - accounts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts/connectable\n  method: get\n  operationId: listConnectablePlatforms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - accounts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts/{platform}/authorize-url\n  method: get\n  operationId: getAccountAuthorizeUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - accounts:write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accounts/callback\n  method: post\n  operationId:\
  \ completeAccountOAuthCallback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - accounts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts/bluesky/connect\n  method: post\n  operationId: connectBlueskyAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - accounts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts/discord/connect\n  method: post\n  operationId: connectDiscordAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - accounts:write\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts/telegram/connect\n  method: post\n  operationId: connectTelegramAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - accounts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts/x/byok\n  method: post\n  operationId: connectXByokAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - accounts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/accounts/{id}\n  method: delete\n  operationId:\
  \ disconnectAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - accounts:delete\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/media/presign\n  method: post\n  operationId: presignMediaUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - posts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/media\n  method: post\n  operationId: registerMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - posts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/media/generate\n  method: post\n  operationId: generateMediaImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - posts:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/analytics\n  method: get\n  operationId: getOrgAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - posts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/analytics/events\n  method: get\n  operationId: getRecentAnalyticsEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - posts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/analytics/match-health\n\
  \  method: get\n  operationId: getMatchHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - posts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/analytics/tracking-status\n  method: get\n  operationId: getTrackingStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - posts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/revenue\n  method: get\n  operationId: listRevenueByPost\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - posts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/revenue/by-account\n  method: get\n  operationId: getRevenueBySourceAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - posts:read\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/revenue/{postId}\n  method: get\n  operationId: getPostRevenue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - posts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/revenue/{postId}/proof\n  method: get\n  operationId: getPostProofStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - posts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/revenue/{postId}/proof\n  method: post\n  operationId: enablePostProof\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - posts:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/revenue/{postId}/proof\n  method: delete\n  operationId: disablePostProof\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - posts:read\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/proof/{token}\n  method: get\n  operationId: getPublicRevenueProof\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - mcp\n- path: /api/insights/dna\n  method: get\n  operationId: getMoneyDna\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - posts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/insights/forecast\n  method: post\n  operationId: forecastPostRevenue\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n \
  \   scope:\n    - posts:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/notifications\n  method: get\n  operationId: listNotifications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - posts:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/notifications/read\n  method: post\n  operationId: markAllNotificationsRead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - posts:read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/notifications/prefs\n  method: get\n  operationId: getNotificationPrefs\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    scope:\n    - posts:read\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (41 KB total) ---\n# Full source: https://artifacts.apis.io/seenpaid-com/agentic-access/seenpaid-com-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/seenpaid-com/agentic-access/seenpaid-com-agentic-access.yml
summary_line: 136 operations · 72 acting · 4 human-in-the-loop
tags:
- Social Media
- Scheduler
- AI Integration
- Marketing
- Automation
---
