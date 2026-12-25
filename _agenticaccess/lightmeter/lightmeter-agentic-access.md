---
acting_count: 113
action_class_counts:
  acting: 113
  connected: 115
api_specs:
- filename: lightmeter-attention-api-openapi.yml
  format: yaml
  label: Lightmeter Attention API
  slug: lightmeter-attention-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-attention-api-openapi.yml
- filename: lightmeter-billing-api-openapi.yml
  format: yaml
  label: Lightmeter Billing API
  slug: lightmeter-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-billing-api-openapi.yml
- filename: lightmeter-blocklists-api-openapi.yml
  format: yaml
  label: Lightmeter Blocklists API
  slug: lightmeter-blocklists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-blocklists-api-openapi.yml
- filename: lightmeter-campaign-analytics-api-openapi.yml
  format: yaml
  label: Lightmeter Campaign Analytics API
  slug: lightmeter-campaign-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-campaign-analytics-api-openapi.yml
- filename: lightmeter-campaigns-api-openapi.yml
  format: yaml
  label: Lightmeter Campaigns API
  slug: lightmeter-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-campaigns-api-openapi.yml
- filename: lightmeter-creative-api-openapi.yml
  format: yaml
  label: Lightmeter Creative API
  slug: lightmeter-creative-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-creative-api-openapi.yml
- filename: lightmeter-crm-integration-api-openapi.yml
  format: yaml
  label: Lightmeter Crm Integration API
  slug: lightmeter-crm-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-crm-integration-api-openapi.yml
- filename: lightmeter-lead-analytics-api-openapi.yml
  format: yaml
  label: Lightmeter Lead Analytics API
  slug: lightmeter-lead-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-lead-analytics-api-openapi.yml
- filename: lightmeter-leads-api-openapi.yml
  format: yaml
  label: Lightmeter Leads API
  slug: lightmeter-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-leads-api-openapi.yml
- filename: lightmeter-lens-api-openapi.yml
  format: yaml
  label: Lightmeter Lens API
  slug: lightmeter-lens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-lens-api-openapi.yml
- filename: lightmeter-organization-analytics-api-openapi.yml
  format: yaml
  label: Lightmeter Organization Analytics API
  slug: lightmeter-organization-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-organization-analytics-api-openapi.yml
- filename: lightmeter-qualification-api-openapi.yml
  format: yaml
  label: Lightmeter Qualification API
  slug: lightmeter-qualification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-qualification-api-openapi.yml
- filename: lightmeter-reports-api-openapi.yml
  format: yaml
  label: Lightmeter Reports API
  slug: lightmeter-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-reports-api-openapi.yml
- filename: lightmeter-sending-status-api-openapi.yml
  format: yaml
  label: Lightmeter Sending Status API
  slug: lightmeter-sending-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-sending-status-api-openapi.yml
- filename: lightmeter-settings-api-openapi.yml
  format: yaml
  label: Lightmeter Settings API
  slug: lightmeter-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-settings-api-openapi.yml
- filename: lightmeter-slack-integration-api-openapi.yml
  format: yaml
  label: Lightmeter Slack Integration API
  slug: lightmeter-slack-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-slack-integration-api-openapi.yml
- filename: lightmeter-unibox-api-openapi.yml
  format: yaml
  label: Lightmeter Unibox API
  slug: lightmeter-unibox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-unibox-api-openapi.yml
consequence_counts:
  physical: 11
  read: 115
  safety-critical: 8
  write: 94
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 8
kind: agentic-access
layout: agentic-access
method: generated
name: Lightmeter Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /api/v1/campaigns/{campaign_id}/creative/approved/variants/{sequence_id}/eligibility
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /api/v1/campaigns/{campaign_id}/creative/steps/{step_number}/variants/{variant_number}/eligibility
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PATCH
  path: /api/v1/campaigns/{campaign_id}/subjects/{subject_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /api/v1/unibox/threads/{thread_id}/ai-replies
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /crm-integration/blocklist/lists/approve
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /crm-integration/close/blocklist/lists/approve
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /crm-integration/salesforce/blocklist/lists/approve
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /crm-integration/salesforce/capabilities/email_observation/disable
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/campaigns/{campaign_id}/boxhost-routing/targets/{target}/senders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /api/v1/campaigns/{campaign_id}/schedule
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/campaigns/{campaign_id}/test-email
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /api/v1/settings/general/adaptive-interactive-reply-send-times
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/unibox/leads/{lead_id}/messages
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/unibox/scheduled-interactive-replies/{scheduled_interactive_reply_id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/unibox/scheduled-interactive-replies/{scheduled_interactive_reply_id}/send_anyway
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/unibox/scheduled-interactive-replies/{scheduled_interactive_reply_id}/send_now
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/unibox/threads/{thread_id}/reply
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /billing/stripe/refresh
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /slack-integration/test-message
operation_count: 228
overview: 'Lightmeter exposes 228 API operations that an AI agent could call, of which 113 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 115 read, 94 write, 11 physical, and 8 safety-critical.


  8 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Lightmeter
provider_slug: lightmeter
slug: lightmeter-agentic-access
source_filename: lightmeter-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/lightmeter-analytics-openapi.yml, openapi/lightmeter-campaigns-openapi.yml,\n  openapi/lightmeter-leads-openapi.yml, openapi/lightmeter-qualification-openapi.yml, openapi/lightmeter-settings-crm-lists-openapi.yml,\n  openapi/lightmeter-unibox-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 228\n  by_action_class:\n    connected: 115\n    acting: 113\n  by_consequence:\n    read: 115\n    write: 94\n    physical: 11\n    safety-critical: 8\n  human_in_the_loop_required: 8\noperations:\n- path: /api/v1/reports/clicks\n  method: get\n  operationId: getWorkspaceClicksReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/analytics/overview\n  method: get\n  operationId: getPublicAnalyticsOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports/summary\n  method: get\n  operationId: getPublicSummaryReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports/campaigns\n  method: get\n  operationId: getPublicCampaignsReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports/campaign-performance\n  method: get\n  operationId: getPublicCampaignPerformanceReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v1/reports/engagement/performance\n  method: get\n  operationId: getPublicEngagementPerformanceReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports/engagement/reply-breakdown\n  method: get\n  operationId: getPublicEngagementReplyBreakdownReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports/deliverability\n  method: get\n  operationId: getPublicDeliverabilityReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports/deliverability/overall\n  method: get\n  operationId: getPublicDeliverabilityOverallReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n \
  \   token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports/deliverability/list-quality\n  method: get\n  operationId: getPublicDeliverabilityListQualityReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports/deliverability/bounce-breakdown\n  method: get\n  operationId: getPublicDeliverabilityBounceBreakdownReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports/deliverability/boxhost\n  method: get\n  operationId: getPublicDeliverabilityBoxhostReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports/deliverability/boxhost-trends\n  method: get\n  operationId: getPublicDeliverabilityBoxhostTrendsReport\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports/deliverability/campaigns\n  method: get\n  operationId: getPublicDeliverabilityCampaignsReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports/commercial/sales-outcome\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/reports/commercial/mark\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/reports/commercial/deals\n  method: get\n  operationId: getCommercialDeals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports/commercial/projection-plan\n  method: get\n  operationId: getCommercialProjectionPlan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports/commercial/projection\n  method: get\n  operationId: getCommercialProjection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports/commercial/summary\n  method: get\n  operationId: getCommercialSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports/commercial/cases\n  method: get\n  operationId: getCommercialCases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports/speed-to-lead/replies\n  method: get\n  operationId: getReplyHandlingCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports/speed-to-lead\n  method: get\n  operationId: getPublicSpeedToLeadReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports/revenue/availability\n  method: get\n  operationId: getPublicRevenueReportAvailability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/reports/revenue\n  method: get\n  operationId: getPublicRevenueReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports/volume\n  method: get\n  operationId: getPublicVolumeReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports/volume/all-time\n  method: get\n  operationId: getPublicVolumeAllTimeReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/bookings\n  method: get\n  operationId: listPublicBookings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports/stocks\n  method:\
  \ get\n  operationId: getPublicStocksReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{campaign_id}/analytics\n  method: get\n  operationId: getCampaignAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{campaign_id}/analytics/deliverability-trend\n  method: get\n  operationId: getCampaignDeliverabilityTrend\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{campaign_id}/analytics/boxhost-performance-trend\n  method: get\n  operationId: getCampaignBoxhostPerformanceTrend\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v1/reports/refresh\n  method: post\n  operationId: refreshReportData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/{campaign_id}/analytics/timeseries\n  method: get\n  operationId: getCampaignAnalyticsTimeseries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{campaign_id}/analytics/sequence\n  method: get\n  operationId: getCampaignSequenceAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{campaign_id}/send-timeline\n  method: get\n  operationId: getPublicCampaignSendTimeline\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{campaign_id}/analytics/replies\n  method: get\n  operationId: listCampaignReplyEvidence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{campaign_id}/analytics/leads\n  method: get\n  operationId: listCampaignLeadAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{campaign_id}/analytics/lead-quality\n  method: get\n  operationId: getCampaignLeadQualityDiagnostics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{campaign_id}/leads/{lead_id}/activity\n\
  \  method: get\n  operationId: listCampaignLeadActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{campaign_id}/lifecycle/launch\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/creative/quality/assess\n  method: post\n  operationId: assessCreativeQuality\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns\n  method: post\n  operationId: createCampaignDraft\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns\n  method: get\n  operationId: listCampaigns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{campaign_id}\n  method: get\n  operationId: getCampaign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{campaign_id}\n  method: delete\n  operationId: deleteCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/{campaign_id}/activation-readiness\n  method: get\n  operationId: getCampaignActivationReadiness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{campaign_id}/sequences\n  method: get\n  operationId: listCampaignSequences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{campaign_id}/sequences/reorderability\n  method: get\n  operationId: getCampaignSequenceReorderability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{campaign_id}/mailbox-allocation-policy\n  method: get\n  operationId: getCampaignMailboxAllocationPolicy\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{campaign_id}/lifecycle/submit-for-review\n  method: post\n  operationId: submitCampaignForReview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/{campaign_id}/priority\n  method: patch\n  operationId: updateCampaignPriority\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/{campaign_id}/sender-identities\n  method:\
  \ get\n  operationId: getCampaignSenderIdentities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{campaign_id}/sender-identities\n  method: put\n  operationId: updateCampaignSenderIdentities\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/{campaign_id}/sender-identities/preview\n  method: post\n  operationId: previewCampaignSenderIdentities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{campaign_id}/lead-settings\n  method: patch\n  operationId: updateCampaignLeadSettings\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/{campaign_id}/lead-send-order-fields\n  method: get\n  operationId: listCampaignLeadSendOrderFields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{campaign_id}/name\n  method: patch\n  operationId: updateCampaignName\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/{campaign_id}/schedule\n  method: put\n  operationId: updateCampaignSchedule\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/{campaign_id}/duplicate\n  method: post\n  operationId: duplicateCampaignDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/{campaign_id}/mailboxes/sharing-preview\n  method: get\n  operationId: previewCampaignInfrastructureSharing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1/campaigns/{campaign_id}/leads/move/preview\n  method: post\n  operationId: previewCampaignLeadMove\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{campaign_id}/leads/move\n  method: post\n  operationId: moveCampaignLeads\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/{campaign_id}/leads/follow-up/preview\n  method: post\n  operationId: previewFollowUpCampaign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{campaign_id}/leads/follow-up\n  method: post\n  operationId: createFollowUpCampaign\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/{campaign_id}/recycling\n  method: get\n  operationId: getCampaignLeadRecycling\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{campaign_id}/email-checks/retry-errors\n  method: post\n  operationId: retryCampaignEmailCheckErrors\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/{campaign_id}/mailboxes\n  method: get\n\
  \  operationId: listCampaignMailboxes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{campaign_id}/mailboxes/continuity-only\n  method: get\n  operationId: listCampaignContinuityOnlyMailboxes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{campaign_id}/mailboxes/assign\n  method: post\n  operationId: assignCampaignMailboxes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/{campaign_id}/mailboxes/indivisible-domain-preview\n  method: post\n  operationId: previewCampaignIndivisibleDomains\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{campaign_id}/boxhost-routing\n  method: get\n  operationId: getCampaignSendingPools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{campaign_id}/boxhost-routing/targets/{target}/senders\n  method: get\n  operationId: listSendingPoolMailboxCandidates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{campaign_id}/boxhost-routing/targets/{target}/senders\n  method: post\n  operationId: addSendingPoolMailboxes\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange:\
  \ true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/{campaign_id}/restore\n  method: post\n  operationId: restoreCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/{campaign_id}/creative/preview\n  method: post\n  operationId: previewCampaignEmail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{campaign_id}/test-email\n  method: post\n  operationId: sendCampaignTestEmail\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/{campaign_id}/lifecycle\n  method: get\n  operationId: getCampaignLifecycle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{campaign_id}/lifecycle/pause\n  method: post\n  operationId: pauseCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/{campaign_id}/lifecycle/end\n  method: post\n  operationId: endCampaign\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/{campaign_id}/lifecycle/fast-forward\n  method: post\n  operationId: fastForwardCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/{campaign_id}/lifecycle/resume\n  method: post\n  operationId: resumeCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/v1/campaigns/{campaign_id}/lifecycle/reopen\n  method: post\n  operationId: reopenCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/{campaign_id}/leads/recovery/preview\n  method: post\n  operationId: previewCampaignPausedLeadRecovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{campaign_id}/leads/recovery/apply\n  method: post\n  operationId: applyCampaignPausedLeadRecovery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n  \
  \    triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/{campaign_id}/leads/recovery/defer\n  method: post\n  operationId: deferCampaignPausedLeadRecovery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/submit\n  method: post\n  operationId: submitCampaign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/{campaign_id}/creative\n  method: get\n  operationId: getCampaignCreative\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{campaign_id}/creative\n  method: put\n  operationId: updateCampaignCreative\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/{campaign_id}/creative/steps/reorder\n  method: put\n  operationId: reorderCreativeStep\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/{campaign_id}/creative/steps/{step_number}\n  method: delete\n  operationId: deleteCreativeStep\n  x-agentic-access:\n \
  \   action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/{campaign_id}/creative/steps/{step_number}/variants/{variant_number}\n  method: delete\n  operationId: deleteCreativeVariant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/{campaign_id}/creative/documents/{creative_document_id}\n  method: delete\n  operationId: deleteCreativeSubject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/{campaign_id}/creative/steps/{step_number}/variants/{variant_number}/duplicate\n  method: post\n  operationId: duplicateCreativeVariant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/{campaign_id}/creative/steps/{step_number}/variants/{variant_number}/eligibility\n  method: put\n  operationId: updateCreativeVariantEligibility\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n   \
  \ audit: required\n- path: /api/v1/campaigns/{campaign_id}/creative/approved\n  method: get\n  operationId: getPublicCampaignApprovedCreative\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{campaign_id}/creative/approved/variants/{sequence_id}/eligibility\n  method: put\n  operationId: updateApprovedCreativeVariantEligibility\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/campaigns/{campaign_id}/creative/workspace\n  method: get\n  operationId: getCreativeWorkspaceHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{campaign_id}/creative/workspace-snapshots\n  method: get\n  operationId: listCreativeRecoverySnapshots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{campaign_id}/creative/generation-capability\n  method: get\n  operationId: getCreativeGenerationCapability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/campaigns/{campaign_id}/creative/generations\n  method: post\n  operationId: generateCreativeDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/{campaign_id}/creative/generated-draft/apply\n\
  \  method: post\n  operationId: applyGeneratedCreativeDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/{campaign_id}/creative/workspace-snapshots/{snapshot_id}/restore\n  method: post\n  operationId: restoreCreativeRecoverySnapshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/{campaign_id}/creative/checkpoints\n  method: post\n  operationId: createCreativeCheckpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/campaigns/{campaign_id}/creative/checkpoints/{checkpoint_id}/restore\n  method: post\n  operationId: restoreCreativeCheckpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (70 KB total) ---\n# Full source: https://artifacts.apis.io/lightmeter/agentic-access/lightmeter-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/lightmeter/agentic-access/lightmeter-agentic-access.yml
summary_line: 228 operations · 113 acting · 8 human-in-the-loop
tags:
- Company
- Email
- Email Deliverability
- Sales Outreach
- Cold Email
- Sales Engagement
- MCP
---
