---
acting_count: 55
action_class_counts:
  acting: 55
  connected: 76
api_specs:
- filename: monit-rs-ai-analyses-api-openapi.yml
  format: yaml
  label: monit-rs AI Analyses API
  slug: monit-rs-ai-analyses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monit-rs/openapi/monit-rs-ai-analyses-api-openapi.yml
- filename: monit-rs-alerts-api-openapi.yml
  format: yaml
  label: monit-rs Alerts API
  slug: monit-rs-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monit-rs/openapi/monit-rs-alerts-api-openapi.yml
- filename: monit-rs-api-keys-api-openapi.yml
  format: yaml
  label: monit-rs API Keys API
  slug: monit-rs-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monit-rs/openapi/monit-rs-api-keys-api-openapi.yml
- filename: monit-rs-badges-api-openapi.yml
  format: yaml
  label: monit-rs Badges API
  slug: monit-rs-badges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monit-rs/openapi/monit-rs-badges-api-openapi.yml
- filename: monit-rs-changelog-api-openapi.yml
  format: yaml
  label: monit-rs Changelog API
  slug: monit-rs-changelog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monit-rs/openapi/monit-rs-changelog-api-openapi.yml
- filename: monit-rs-dashboard-api-openapi.yml
  format: yaml
  label: monit-rs Dashboard API
  slug: monit-rs-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monit-rs/openapi/monit-rs-dashboard-api-openapi.yml
- filename: monit-rs-dependencies-api-openapi.yml
  format: yaml
  label: monit-rs Dependencies API
  slug: monit-rs-dependencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monit-rs/openapi/monit-rs-dependencies-api-openapi.yml
- filename: monit-rs-endpoints-api-openapi.yml
  format: yaml
  label: monit-rs Endpoints API
  slug: monit-rs-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monit-rs/openapi/monit-rs-endpoints-api-openapi.yml
- filename: monit-rs-feeds-api-openapi.yml
  format: yaml
  label: monit-rs Feeds API
  slug: monit-rs-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monit-rs/openapi/monit-rs-feeds-api-openapi.yml
- filename: monit-rs-incidents-api-openapi.yml
  format: yaml
  label: monit-rs Incidents API
  slug: monit-rs-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monit-rs/openapi/monit-rs-incidents-api-openapi.yml
- filename: monit-rs-ingestion-api-openapi.yml
  format: yaml
  label: monit-rs Ingestion API
  slug: monit-rs-ingestion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monit-rs/openapi/monit-rs-ingestion-api-openapi.yml
- filename: monit-rs-public-api-api-openapi.yml
  format: yaml
  label: monit-rs Public API
  slug: monit-rs-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monit-rs/openapi/monit-rs-public-api-api-openapi.yml
- filename: monit-rs-regressions-api-openapi.yml
  format: yaml
  label: monit-rs Regressions API
  slug: monit-rs-regressions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monit-rs/openapi/monit-rs-regressions-api-openapi.yml
- filename: monit-rs-security-findings-api-openapi.yml
  format: yaml
  label: monit-rs Security Findings API
  slug: monit-rs-security-findings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monit-rs/openapi/monit-rs-security-findings-api-openapi.yml
- filename: monit-rs-stats-api-openapi.yml
  format: yaml
  label: monit-rs Stats API
  slug: monit-rs-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monit-rs/openapi/monit-rs-stats-api-openapi.yml
- filename: monit-rs-status-pages-api-openapi.yml
  format: yaml
  label: monit-rs Status Pages API
  slug: monit-rs-status-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monit-rs/openapi/monit-rs-status-pages-api-openapi.yml
- filename: monit-rs-subscriptions-api-openapi.yml
  format: yaml
  label: monit-rs Subscriptions API
  slug: monit-rs-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monit-rs/openapi/monit-rs-subscriptions-api-openapi.yml
- filename: monit-rs-tools-api-openapi.yml
  format: yaml
  label: monit-rs Tools API
  slug: monit-rs-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monit-rs/openapi/monit-rs-tools-api-openapi.yml
- filename: monit-rs-users-api-openapi.yml
  format: yaml
  label: monit-rs Users API
  slug: monit-rs-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monit-rs/openapi/monit-rs-users-api-openapi.yml
- filename: monit-rs-webhooks-api-openapi.yml
  format: yaml
  label: monit-rs Webhooks API
  slug: monit-rs-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monit-rs/openapi/monit-rs-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 76
  safety-critical: 2
  write: 52
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: monit-rs Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/api-keys/{key_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/regressions/{regression_id}/share
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/webhooks/{sub_id}/test
operation_count: 131
overview: 'monit-rs exposes 131 API operations that an AI agent could call, of which 55 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 76 read, 52 write, 1 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: monit-rs
provider_slug: monit-rs
slug: monit-rs-agentic-access
source_filename: monit-rs-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/monit-rs-ai-analyses-api-openapi.yml, openapi/monit-rs-alerts-api-openapi.yml,\n  openapi/monit-rs-api-keys-api-openapi.yml, openapi/monit-rs-badges-api-openapi.yml, openapi/monit-rs-changelog-api-openapi.yml,\n  openapi/monit-rs-dashboard-api-openapi.yml, openapi/monit-rs-dependencies-api-openapi.yml,\n  openapi/monit-rs-endpoints-api-openapi.yml, openapi/monit-rs-feeds-api-openapi.yml, openapi/monit-rs-incidents-api-openapi.yml,\n  openapi/monit-rs-ingestion-api-openapi.yml, openapi/monit-rs-public-api-api-openapi.yml, openapi/monit-rs-regressions-api-openapi.yml,\n  openapi/monit-rs-security-findings-api-openapi.yml, openapi/monit-rs-stats-api-openapi.yml,\n  openapi/monit-rs-status-pages-api-openapi.yml, openapi/monit-rs-subscriptions-api-openapi.yml,\n  openapi/monit-rs-tools-api-openapi.yml, openapi/monit-rs-users-api-openapi.yml, openapi/monit-rs-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access\
  \ execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 131\n  by_action_class:\n    connected: 76\n    acting: 55\n  by_consequence:\n    read: 76\n    write: 52\n    safety-critical: 2\n    physical: 1\n  human_in_the_loop_required: 2\noperations:\n- path: /api/v1/ai-analyses\n  method: get\n  operationId: getApiV1AiAnalyses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ai-analyses/{analysis_id}\n  method: get\n  operationId: getApiV1AiAnalysesByAnalysisId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/ai-analyses/regressions/{regression_id}/regenerate\n  method: post\n\
  \  operationId: postApiV1AiAnalysesRegressionsByRegressionIdRegenerate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/alerts/channels\n  method: get\n  operationId: getApiV1AlertsChannels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/alerts/channels\n  method: post\n  operationId: postApiV1AlertsChannels\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/alerts/channels/{channel_id}\n  method:\
  \ delete\n  operationId: deleteApiV1AlertsChannelsByChannelId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/alerts/channels/{channel_id}\n  method: patch\n  operationId: patchApiV1AlertsChannelsByChannelId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/escalation/policies\n  method: get\n  operationId: getApiV1EscalationPolicies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/escalation/policies\n\
  \  method: post\n  operationId: postApiV1EscalationPolicies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/escalation/policies/{policy_id}\n  method: delete\n  operationId: deleteApiV1EscalationPoliciesByPolicyId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/escalation/status\n  method: get\n  operationId: getApiV1EscalationStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/alerts/readiness\n\
  \  method: get\n  operationId: alert_readiness_api_v1_alerts_readiness_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/alerts/deliveries\n  method: get\n  operationId: list_alert_deliveries_api_v1_alerts_deliveries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/alerts/deliveries/{regression_id}/retry\n  method: post\n  operationId: retry_alert_delivery_api_v1_alerts_deliveries__regression_id__retry_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/alerts/notifications\n  method: get\n  operationId: list_notification_deliveries_api_v1_alerts_notifications_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/alerts/notifications/{job_id}/retry\n  method: post\n  operationId: retry_notification_delivery_api_v1_alerts_notifications__job_id__retry_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/alerts/channels/{channel_id}/test\n  method: post\n  operationId: test_alert_channel_api_v1_alerts_channels__channel_id__test_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/v1/alerts/history\n  method: get\n  operationId: list_alert_history_api_v1_alerts_history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/api-keys\n  method: post\n  operationId: postApiV1ApiKeys\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/api-keys\n  method: get\n  operationId: getApiV1ApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/api-keys/{key_id}\n  method: delete\n  operationId: deleteApiV1ApiKeysByKeyId\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /badge/stability/{slug}.svg\n  method: get\n  operationId: getStabilityBadge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /badge/{slug}.svg\n  method: get\n  operationId: getBadge{slug}Svg\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/changes/{slug}\n  method: get\n  operationId: getChangesForSlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/changelog/apis\n  method: get\n  operationId: getApiV1ChangelogApis\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/changelog/apis/{slug}\n  method: get\n  operationId: getApiV1ChangelogApisBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/changelog/apis/{slug}/entries/{entry_id}\n  method: get\n  operationId: getApiV1ChangelogApisBySlugEntriesByEntryId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dashboard\n  method: get\n  operationId: getApiV1Dashboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dashboard/heatmaps\n  method: get\n  operationId: getApiV1DashboardHeatmaps\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dashboard/response-times\n  method: get\n  operationId: getApiV1DashboardResponseTimes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dashboard/uptime-history\n  method: get\n  operationId: getApiV1DashboardUptimeHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dashboard/dependency-graph\n  method: get\n  operationId: getApiV1DashboardDependencyGraph\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/endpoints\n  method: post\n  operationId: postApiV1Endpoints\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/endpoints\n  method: get\n  operationId: getApiV1Endpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/endpoints/{endpoint_id}\n  method: patch\n  operationId: patchApiV1EndpointsByEndpointId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/endpoints/{endpoint_id}\n  method: delete\n  operationId: deleteApiV1EndpointsByEndpointId\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/endpoints/{endpoint_id}\n  method: get\n  operationId: getApiV1EndpointsByEndpointId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/endpoints/{endpoint_id}/security-findings\n  method: get\n  operationId: getApiV1EndpointsByEndpointIdSecurityFindings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/endpoints/{endpoint_id}/openapi-spec\n  method: patch\n  operationId: patchApiV1EndpointsByEndpointIdOpenapiSpec\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/endpoints/import-openapi\n  method: post\n  operationId: postApiV1EndpointsImportOpenapi\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/endpoints/import-openapi/preview\n  method: post\n  operationId: postApiV1EndpointsImportOpenapiPreview\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/endpoints/recently-deleted\n  method: get\n  operationId:\
  \ getApiV1EndpointsRecentlyDeleted\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/endpoints/recently-deleted/{snapshot_id}/restore\n  method: post\n  operationId: postApiV1EndpointsRecentlyDeletedBySnapshotIdRestore\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/endpoints/{endpoint_id}/baselines\n  method: get\n  operationId: getApiV1EndpointsByEndpointIdBaselines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/endpoints/{endpoint_id}/codegen\n  method: get\n  operationId: getApiV1EndpointsByEndpointIdCodegen\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/endpoints/{endpoint_id}/configurations\n  method: get\n  operationId: getApiV1EndpointsByEndpointIdConfigurations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/endpoints/{endpoint_id}/contract-test\n  method: post\n  operationId: postApiV1EndpointsByEndpointIdContractTest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/endpoints/{endpoint_id}/cost-analysis\n  method: get\n  operationId: getApiV1EndpointsByEndpointIdCostAnalysis\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/endpoints/{endpoint_id}/fuzz-results\n  method: get\n  operationId: getApiV1EndpointsByEndpointIdFuzzResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/endpoints/{endpoint_id}/fuzz-test\n  method: post\n  operationId: postApiV1EndpointsByEndpointIdFuzzTest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/endpoints/{endpoint_id}/generate-tests\n  method: post\n  operationId: postApiV1EndpointsByEndpointIdGenerateTests\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n \
  \   token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/endpoints/{endpoint_id}/generated-tests\n  method: get\n  operationId: getApiV1EndpointsByEndpointIdGeneratedTests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/endpoints/{endpoint_id}/heatmap\n  method: get\n  operationId: getApiV1EndpointsByEndpointIdHeatmap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/endpoints/{endpoint_id}/promote-baseline-now\n  method: post\n  operationId: postApiV1EndpointsByEndpointIdPromoteBaselineNow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/endpoints/{endpoint_id}/results\n  method: get\n  operationId: getApiV1EndpointsByEndpointIdResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/endpoints/{endpoint_id}/snapshot\n  method: get\n  operationId: getApiV1EndpointsByEndpointIdSnapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/endpoints/{endpoint_id}/timeline\n  method: get\n  operationId: getApiV1EndpointsByEndpointIdTimeline\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /changelog/{slug}.rss\n  method: get\n  operationId: getVendorFeed\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /changes.rss\n  method: get\n  operationId: getGlobalFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /blog.rss\n  method: get\n  operationId: getBlogFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sitemap.xml\n  method: get\n  operationId: getSitemap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /changelog.rss\n  method: get\n  operationId: getChangelogRss\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/incidents\n\
  \  method: get\n  operationId: getApiV1Incidents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/incidents/{incident_id}\n  method: get\n  operationId: getApiV1IncidentsByIncidentId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/incidents/{incident_id}/ack\n  method: post\n  operationId: postApiV1IncidentsByIncidentIdAck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/incidents/{incident_id}/assign\n  method: post\n  operationId: postApiV1IncidentsByIncidentIdAssign\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/incidents/{incident_id}/resolve\n  method: post\n  operationId: postApiV1IncidentsByIncidentIdResolve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/probes\n  method: post\n  operationId: postApiV1Probes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/probes/{probe_id}\n\
  \  method: get\n  operationId: getApiV1ProbesByProbeId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/heartbeats/{token}\n  method: post\n  operationId: postApiV1HeartbeatsByToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/heartbeats/{token}\n  method: get\n  operationId: getApiV1HeartbeatsByToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/heartbeats/{token}\n  method: head\n  operationId: headApiV1HeartbeatsByToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/heartbeats/{token}/fail\n  method: post\n  operationId: postApiV1HeartbeatsByTokenFail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/heartbeats/{token}/fail\n  method: get\n  operationId: getApiV1HeartbeatsByTokenFail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/incidents\n  method: post\n  operationId: postApiV1Incidents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n     \
  \ - high-value\n    audit: required\n- path: /api/v1/endpoints/{endpoint_id}/probes\n  method: get\n  operationId: getApiV1EndpointsByEndpointIdProbes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/endpoints/{endpoint_id}/uptime\n  method: get\n  operationId: getApiV1EndpointsByEndpointIdUptime\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me\n  method: get\n  operationId: getApiV1Me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/changelog-subscribe/unsubscribe\n  method: get\n  operationId: getApiV1PublicChangelogSubscribeUnsubscribe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/digest/confirm\n  method: get\n  operationId: getApiV1PublicDigestConfirm\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/digest/unsubscribe\n  method: get\n  operationId: getApiV1PublicDigestUnsubscribe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/digest/unsubscribe\n  method: post\n  operationId: postApiV1PublicDigestUnsubscribe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/public/geo\n  method: get\n  operationId: getApiV1PublicGeo\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/hero-feed\n  method: get\n  operationId: getApiV1PublicHeroFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/marketplace-action-usage\n  method: get\n  operationId: getApiV1PublicMarketplaceActionUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/report/{share_token}\n  method: get\n  operationId: getApiV1PublicReportByShareToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/status/{slug}\n  method: get\n  operationId: getApiV1PublicStatusBySlug\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/status/{slug}/badge.svg\n  method: get\n  operationId: getApiV1PublicStatusBySlugBadgeSvg\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/unsubscribe\n  method: get\n  operationId: getApiV1PublicUnsubscribe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/unsubscribe\n  method: post\n  operationId: postApiV1PublicUnsubscribe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/regressions\n\
  \  method: get\n  operationId: getApiV1Regressions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/regressions/{regression_id}\n  method: get\n  operationId: getApiV1RegressionsByRegressionId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/regressions/{regression_id}/acknowledge\n  method: post\n  operationId: postApiV1RegressionsByRegressionIdAcknowledge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/regressions/{regression_id}/analyses\n  method: get\n  operationId: getApiV1RegressionsByRegressionIdAnalyses\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/regressions/{regression_id}/archive\n  method: delete\n  operationId: deleteApiV1RegressionsByRegressionIdArchive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/regressions/{regression_id}/archive\n  method: post\n  operationId: postApiV1RegressionsByRegressionIdArchive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/regressions/{regression_id}/diff-context\n  method:\
  \ get\n  operationId: getApiV1RegressionsByRegressionIdDiffContext\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/regressions/{regression_id}/markdown\n  method: get\n  operationId: getApiV1RegressionsByRegressionIdMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/regressions/{regression_id}/promote-baseline\n  method: post\n  operationId: postApiV1RegressionsByRegressionIdPromoteBaseline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/regressions/{regression_id}/resolve\n  method: post\n  operationId: postApiV1RegressionsByRegressionIdResolve\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/regressions/{regression_id}/share\n  method: delete\n  operationId: deleteApiV1RegressionsByRegressionIdShare\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/regressions/{regression_id}/share\n  method: get\n  operationId: getApiV1RegressionsByRegressionIdShare\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/regressions/{regression_id}/share\n\
  \  method: post\n  operationId: postApiV1RegressionsByRegressionIdShare\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/security-findings\n  method: get\n  operationId: getApiV1SecurityFindings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/security-findings/{finding_id}\n  method: get\n  operationId: getApiV1SecurityFindingsByFindingId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/endpoints/{endpoint_id}/security-findings\n  method: get\n  operationId: getApiV1EndpointsByEndpointIdSecurityFindings\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/public/stats\n  method: get\n  operationId: getPublicStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/status-pages\n  method: get\n  operationId: getApiV1StatusPages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (39 KB total) ---\n# Full source: https://artifacts.apis.io/monit-rs/agentic-access/monit-rs-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/monit-rs/agentic-access/monit-rs-agentic-access.yml
summary_line: 131 operations · 55 acting · 2 human-in-the-loop
tags:
- API Monitoring
- API Regression Detection
- Schema Monitoring
- Endpoint Monitoring
- API Security Testing
- OpenAPI Contract Testing
- Uptime Monitoring
- Status Pages
- Slack Alerts
- PagerDuty Alerts
---
