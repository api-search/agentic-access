---
acting_count: 31
action_class_counts:
  acting: 31
  connected: 72
api_specs:
- filename: measure-sh-alerts-api-openapi.yml
  format: yaml
  label: Measure Alerts API
  slug: measure-sh-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/measure-sh/openapi/measure-sh-alerts-api-openapi.yml
- filename: measure-sh-apps-api-openapi.yml
  format: yaml
  label: Measure Apps API
  slug: measure-sh-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/measure-sh/openapi/measure-sh-apps-api-openapi.yml
- filename: measure-sh-auth-api-openapi.yml
  format: yaml
  label: Measure Auth API
  slug: measure-sh-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/measure-sh/openapi/measure-sh-auth-api-openapi.yml
- filename: measure-sh-bug-reports-api-openapi.yml
  format: yaml
  label: Measure Bug Reports API
  slug: measure-sh-bug-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/measure-sh/openapi/measure-sh-bug-reports-api-openapi.yml
- filename: measure-sh-builds-api-openapi.yml
  format: yaml
  label: Measure Builds API
  slug: measure-sh-builds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/measure-sh/openapi/measure-sh-builds-api-openapi.yml
- filename: measure-sh-config-api-openapi.yml
  format: yaml
  label: Measure Config API
  slug: measure-sh-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/measure-sh/openapi/measure-sh-config-api-openapi.yml
- filename: measure-sh-devices-api-openapi.yml
  format: yaml
  label: Measure Devices API
  slug: measure-sh-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/measure-sh/openapi/measure-sh-devices-api-openapi.yml
- filename: measure-sh-errors-api-openapi.yml
  format: yaml
  label: Measure Errors API
  slug: measure-sh-errors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/measure-sh/openapi/measure-sh-errors-api-openapi.yml
- filename: measure-sh-events-api-openapi.yml
  format: yaml
  label: Measure Events API
  slug: measure-sh-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/measure-sh/openapi/measure-sh-events-api-openapi.yml
- filename: measure-sh-funnels-api-openapi.yml
  format: yaml
  label: Measure Funnels API
  slug: measure-sh-funnels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/measure-sh/openapi/measure-sh-funnels-api-openapi.yml
- filename: measure-sh-memory-api-openapi.yml
  format: yaml
  label: Measure Memory API
  slug: measure-sh-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/measure-sh/openapi/measure-sh-memory-api-openapi.yml
- filename: measure-sh-network-requests-api-openapi.yml
  format: yaml
  label: Measure Network Requests API
  slug: measure-sh-network-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/measure-sh/openapi/measure-sh-network-requests-api-openapi.yml
- filename: measure-sh-prefs-api-openapi.yml
  format: yaml
  label: Measure Prefs API
  slug: measure-sh-prefs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/measure-sh/openapi/measure-sh-prefs-api-openapi.yml
- filename: measure-sh-profiles-api-openapi.yml
  format: yaml
  label: Measure Profiles API
  slug: measure-sh-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/measure-sh/openapi/measure-sh-profiles-api-openapi.yml
- filename: measure-sh-sessions-api-openapi.yml
  format: yaml
  label: Measure Sessions API
  slug: measure-sh-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/measure-sh/openapi/measure-sh-sessions-api-openapi.yml
- filename: measure-sh-teams-api-openapi.yml
  format: yaml
  label: Measure Teams API
  slug: measure-sh-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/measure-sh/openapi/measure-sh-teams-api-openapi.yml
- filename: measure-sh-traces-api-openapi.yml
  format: yaml
  label: Measure Traces API
  slug: measure-sh-traces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/measure-sh/openapi/measure-sh-traces-api-openapi.yml
consequence_counts:
  physical: 1
  read: 72
  write: 30
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Measure Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /teams/{id}/slack/test
operation_count: 103
overview: 'Measure exposes 103 API operations that an AI agent could call, of which 31 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 72 read, 30 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Measure
provider_slug: measure-sh
slug: measure-sh-agentic-access
source_filename: measure-sh-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/dashboard.yaml, openapi/sdk.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 103\n  by_action_class:\n    acting: 31\n    connected: 72\n  by_consequence:\n    write: 30\n    read: 72\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /auth/github\n  method: post\n  operationId: signinGithub\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/google\n  method: post\n  operationId: signinGoogle\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/validateInvite\n  method: post\n  operationId: validateInvite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/refresh\n  method: post\n  operationId: refreshToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/session\n  method: get\n  operationId: getAuthSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /auth/signout\n  method: delete\n  operationId: signout\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{id}/journey\n  method: get\n  operationId: getAppJourney\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/journey/path\n  method: get\n  operationId: getAppJourneyPathUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/journey/errors\n  method: get\n  operationId: getAppJourneyErrors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/journey/traces\n  method: get\n  operationId: getAppJourneyTraces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/journey/network\n  method: get\n  operationId: getAppJourneyNetwork\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/journey/sessions\n  method: get\n  operationId: getAppJourneySessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/metrics\n  method: get\n  operationId: getAppMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/health/plots/instances\n\
  \  method: get\n  operationId: getHealthOverviewPlotInstances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/filters/keys\n  method: get\n  operationId: getFilterKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/filters/values\n  method: get\n  operationId: getFilterValues\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/errorGroups\n  method: get\n  operationId: getErrorOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/errorGroups/plots/instances\n  method: get\n  operationId: getErrorOverviewPlotInstances\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/errorGroups/{errorGroupId}/errors\n  method: get\n  operationId: getErrorDetailErrors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/errorGroups/{errorGroupId}/path\n  method: get\n  operationId: getErrorGroupCommonPath\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/errorGroups/{errorGroupId}/plots/instances\n  method: get\n  operationId: getErrorDetailPlotInstances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/errorGroups/{errorGroupId}/plots/distribution\n  method: get\n  operationId: getErrorDetailAttributeDistribution\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/errorGroups/{errorGroupId}/plots/distribution/{attribute}\n  method: get\n  operationId: getErrorDetailSingleAttributeDistribution\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/sessions\n  method: get\n  operationId: getSessionsOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/sessions/plots/instances\n  method: get\n  operationId: getSessionsOverviewPlotInstances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/sessions/{sessionId}\n  method: get\n  operationId: getSession\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/rename\n  method: patch\n  operationId: renameApp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{id}/apiKey\n  method: patch\n  operationId: rotateApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{id}/retention\n  method: get\n  operationId: getAppRetention\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/retention\n  method: patch\n  operationId: updateAppRetention\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{id}/thresholdPrefs\n  method: get\n  operationId: getAppThresholdPrefs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/thresholdPrefs\n  method: patch\n  operationId: updateAppThresholdPrefs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /apps/{id}/spans/roots/names\n  method: get\n  operationId: getRootSpanNames\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/spans\n  method: get\n  operationId: getSpansForSpanName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/memory/plots/usage\n  method: get\n  operationId: getMemoryUsagePlot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/memory/plots/breakdown\n  method: get\n  operationId: getMemoryUsageBreakdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/memory/sessions/highUsage\n\
  \  method: get\n  operationId: getHighMemoryUsageSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/profiles\n  method: get\n  operationId: getProfiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/devices/plots/sessions\n  method: get\n  operationId: getDevicesSessionsPlot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/devices/sessions\n  method: get\n  operationId: getDevicesSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/devices/errors\n  method: get\n  operationId: getDevicesErrors\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/devices/launches\n  method: get\n  operationId: getDevicesLaunches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/devices/spans\n  method: get\n  operationId: getDevicesSpans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/devices/memory\n  method: get\n  operationId: getDevicesMemory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/spans/plots/metrics\n  method: get\n  operationId: getMetricsPlotForSpanName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/traces/{traceId}\n  method: get\n  operationId: getTrace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/bugReports\n  method: get\n  operationId: getBugReportsOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/bugReports/plots/instances\n  method: get\n  operationId: getBugReportsInstancesPlot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/bugReports/{bugReportId}\n  method: get\n  operationId: getBugReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/bugReports/{bugReportId}\n\
  \  method: patch\n  operationId: updateBugReportStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{id}/alerts\n  method: get\n  operationId: getAlertsOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/builds\n  method: get\n  operationId: getBuilds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/builds/{buildFileId}/download\n  method: get\n  operationId: downloadBuildFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n  \
  \  audit: none\n- path: /apps/{id}/config\n  method: get\n  operationId: getAppConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/config\n  method: patch\n  operationId: updateAppConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{id}/networkRequests/endpoints\n  method: get\n  operationId: getNetworkRequestsEndpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/networkRequests/trends\n  method: get\n  operationId: getNetworkRequestsTrends\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/networkRequests/plots/statusCodes\n  method: get\n  operationId: getNetworkStatusCodesPlot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/networkRequests/plots/latency\n  method: get\n  operationId: getNetworkLatencyPlot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/networkRequests/plots/endpointStatusCodes\n  method: get\n  operationId: getNetworkEndpointStatusCodesPlot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/networkRequests/plots/timeline\n  method: get\n  operationId: getNetworkTimelinePlot\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/funnels\n  method: get\n  operationId: getFunnels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/funnels\n  method: post\n  operationId: createFunnel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{id}/funnels/events\n  method: get\n  operationId: getFunnelEventNames\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/funnels/pinned\n  method: get\n  operationId: getPinnedFunnels\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/funnels/pinned\n  method: put\n  operationId: reorderPinnedFunnels\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{id}/funnels/{funnelId}\n  method: get\n  operationId: getFunnel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/funnels/{funnelId}\n  method: patch\n  operationId: updateFunnel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{id}/funnels/{funnelId}\n  method: delete\n  operationId: deleteFunnel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{id}/funnels/{funnelId}/pin\n  method: put\n  operationId: pinFunnel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{id}/funnels/{funnelId}/pin\n  method: delete\n  operationId: unpinFunnel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{id}/funnels/{funnelId}/conversion\n  method: get\n  operationId: getFunnelConversion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/funnels/{funnelId}/trend\n  method: get\n  operationId: getFunnelTrend\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/funnels/{funnelId}/cadence\n  method: get\n  operationId: getFunnelCadence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/funnels/{funnelId}/errors\n  method: get\n  operationId: getFunnelStepErrors\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/funnels/{funnelId}/traces\n  method: get\n  operationId: getFunnelStepTraces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/funnels/{funnelId}/network\n  method: get\n  operationId: getFunnelStepNetwork\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{id}/funnels/{funnelId}/sessions\n  method: get\n  operationId: getFunnelStepSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams\n  method: post\n  operationId: createTeam\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams\n  method: get\n  operationId: getTeams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{id}/apps\n  method: get\n  operationId: getTeamApps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{id}/apps\n  method: post\n  operationId: createApp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{id}/apps/{appId}\n  method:\
  \ get\n  operationId: getTeamApp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{id}/invites\n  method: get\n  operationId: getValidTeamInvites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{id}/invite\n  method: post\n  operationId: inviteMembers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{id}/invite/{inviteId}\n  method: patch\n  operationId: resendInvite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{id}/invite/{inviteId}\n  method: delete\n  operationId: removeInvite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{id}/rename\n  method: patch\n  operationId: renameTeam\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{id}/members\n  method: get\n  operationId: getTeamMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n \
  \   token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{id}/members/{memberId}\n  method: delete\n  operationId: removeTeamMember\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{id}/members/{memberId}/role\n  method: patch\n  operationId: changeMemberRole\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{id}/authz\n  method: get\n  operationId: getAuthzRoles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /teams/{id}/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{id}/slack\n  method: get\n  operationId: getTeamSlack\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /teams/{id}/slack\n  method: delete\n  operationId: deleteTeamSlack\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{id}/slack/status\n  method: patch\n  operationId: updateTeamSlackStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /teams/{id}/slack/test\n  method: post\n  operationId: sendTestSlackAlert\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /prefs/notifPrefs\n  method: get\n  operationId: getNotifPrefs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prefs/notifPrefs\n  method: patch\n  operationId: updateNotifPrefs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /events\n  method: put\n  operationId: putEvents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /builds\n  method: put\n  operationId: putBuilds\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /builds/ota\n  method: put\n  operationId: putOtaBuilds\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /config\n  method: get\n  operationId: getSdkConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/measure-sh/agentic-access/measure-sh-agentic-access.yml
summary_line: 103 operations · 31 acting
tags:
- Mobile
- Monitoring
- Open Source
- Crash Reporting
- Observability
---
