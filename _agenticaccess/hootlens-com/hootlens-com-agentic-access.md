---
acting_count: 22
action_class_counts:
  acting: 22
  connected: 38
api_specs:
- filename: hootlens-com-account-api-openapi.yml
  format: yaml
  label: Hoot Lens Account API
  slug: hootlens-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hootlens-com/openapi/hootlens-com-account-api-openapi.yml
- filename: hootlens-com-analysis-api-openapi.yml
  format: yaml
  label: Hoot Lens Analysis API
  slug: hootlens-com-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hootlens-com/openapi/hootlens-com-analysis-api-openapi.yml
- filename: hootlens-com-changes-api-openapi.yml
  format: yaml
  label: Hoot Lens Changes API
  slug: hootlens-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hootlens-com/openapi/hootlens-com-changes-api-openapi.yml
- filename: hootlens-com-conversions-api-openapi.yml
  format: yaml
  label: Hoot Lens Conversions API
  slug: hootlens-com-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hootlens-com/openapi/hootlens-com-conversions-api-openapi.yml
- filename: hootlens-com-element-names-api-openapi.yml
  format: yaml
  label: Hoot Lens Element names API
  slug: hootlens-com-element-names-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hootlens-com/openapi/hootlens-com-element-names-api-openapi.yml
- filename: hootlens-com-errors-api-openapi.yml
  format: yaml
  label: Hoot Lens Errors API
  slug: hootlens-com-errors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hootlens-com/openapi/hootlens-com-errors-api-openapi.yml
- filename: hootlens-com-funnels-api-openapi.yml
  format: yaml
  label: Hoot Lens Funnels API
  slug: hootlens-com-funnels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hootlens-com/openapi/hootlens-com-funnels-api-openapi.yml
- filename: hootlens-com-goals-api-openapi.yml
  format: yaml
  label: Hoot Lens Goals API
  slug: hootlens-com-goals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hootlens-com/openapi/hootlens-com-goals-api-openapi.yml
- filename: hootlens-com-heatmaps-api-openapi.yml
  format: yaml
  label: Hoot Lens Heatmaps API
  slug: hootlens-com-heatmaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hootlens-com/openapi/hootlens-com-heatmaps-api-openapi.yml
- filename: hootlens-com-improvements-api-openapi.yml
  format: yaml
  label: Hoot Lens Improvements API
  slug: hootlens-com-improvements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hootlens-com/openapi/hootlens-com-improvements-api-openapi.yml
- filename: hootlens-com-install-api-openapi.yml
  format: yaml
  label: Hoot Lens Install API
  slug: hootlens-com-install-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hootlens-com/openapi/hootlens-com-install-api-openapi.yml
- filename: hootlens-com-recordings-api-openapi.yml
  format: yaml
  label: Hoot Lens Recordings API
  slug: hootlens-com-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hootlens-com/openapi/hootlens-com-recordings-api-openapi.yml
- filename: hootlens-com-service-api-openapi.yml
  format: yaml
  label: Hoot Lens Service API
  slug: hootlens-com-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hootlens-com/openapi/hootlens-com-service-api-openapi.yml
- filename: hootlens-com-settings-changes-api-openapi.yml
  format: yaml
  label: Hoot Lens Settings changes API
  slug: hootlens-com-settings-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hootlens-com/openapi/hootlens-com-settings-changes-api-openapi.yml
- filename: hootlens-com-sites-api-openapi.yml
  format: yaml
  label: Hoot Lens Sites API
  slug: hootlens-com-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hootlens-com/openapi/hootlens-com-sites-api-openapi.yml
- filename: hootlens-com-visits-api-openapi.yml
  format: yaml
  label: Hoot Lens Visits API
  slug: hootlens-com-visits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hootlens-com/openapi/hootlens-com-visits-api-openapi.yml
- filename: hootlens-com-webhooks-api-openapi.yml
  format: yaml
  label: Hoot Lens Webhooks API
  slug: hootlens-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hootlens-com/openapi/hootlens-com-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 38
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Hoot Lens Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/projects/{projectId}/webhooks/{endpointId}/test
operation_count: 60
overview: 'Hoot Lens exposes 60 API operations that an AI agent could call, of which 22 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 38 read, 21 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hoot Lens
provider_slug: hootlens-com
slug: hootlens-com-agentic-access
source_filename: hootlens-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/hootlens-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 60\n  by_action_class:\n    connected: 38\n    acting: 22\n  by_consequence:\n    read: 38\n    write: 21\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects\n  method: get\n\
  \  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects\n  method: post\n  operationId: createProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}\n  method: patch\n  operationId: updateProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/install-snippet\n  method: get\n  operationId: getInstallSnippet\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/install-status\n  method: get\n  operationId: getInstallStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/recordings\n  method: get\n  operationId: listRecordings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/recordings/{id}\n  method: get\n  operationId: getRecording\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/recordings/{id}/narrative\n  method: get\n  operationId: getRecordingNarrative\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/sessions\n  method: get\n  operationId: listSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/sessions/{sessionId}\n  method: get\n  operationId: getSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/sessions/{sessionId}/narrative\n  method: get\n  operationId: getSessionNarrative\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/heatmaps\n  method: get\n  operationId: listHeatmaps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/heatmaps/{key}\n  method: get\n  operationId: getHeatmap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/heatmaps/{key}/clicks\n  method: get\n  operationId: getHeatmapClicks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/findings\n  method: get\n  operationId: getFindings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/improvements\n  method: get\n  operationId: getImprovements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/projects/{projectId}/finding-work\n  method: get\n  operationId: listFindingWork\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/finding-work/assignees\n  method: get\n  operationId: listFindingAssignees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/finding-work/{findingId}\n  method: get\n  operationId: getFindingWork\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/finding-work/{findingId}\n  method: put\n  operationId: updateFindingWork\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n \
  \     max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/traffic\n  method: get\n  operationId: getTraffic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/trends\n  method: get\n  operationId: getTrends\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/weekly-summary\n  method: get\n  operationId: getWeeklySummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/changes\n  method: get\n  operationId: listChanges\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/changes\n  method: post\n  operationId: createChange\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/changes/{changeId}\n  method: delete\n  operationId: deleteChange\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/changes/{changeId}/impact\n  method: get\n  operationId: getChangeImpact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/goals\n  method: get\n  operationId: listGoals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/goals\n  method: post\n  operationId: createGoal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/goals/{goalId}\n  method: put\n  operationId: replaceGoal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/projects/{projectId}/goals/{goalId}\n  method: delete\n  operationId: deleteGoal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/goals/stats\n  method: get\n  operationId: getGoalStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/conversions\n  method: post\n  operationId: recordConversion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/projects/{projectId}/conversions/report\n  method: get\n  operationId: getConversionReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/funnels\n  method: get\n  operationId: listFunnels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/funnels\n  method: post\n  operationId: createFunnel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/funnels/{funnelId}\n  method: put\n  operationId: replaceFunnel\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/funnels/{funnelId}\n  method: delete\n  operationId: deleteFunnel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/funnels/{funnelId}/stats\n  method: get\n  operationId: getFunnelStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/settings\n  method: get\n  operationId: getSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/settings-changes/preview\n  method: post\n  operationId: previewSettingsChange\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/settings-changes/apply\n  method: post\n  operationId: applySettingsChange\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/page-suggestions\n  method: get\n  operationId: getPageSuggestions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/element-names\n\
  \  method: get\n  operationId: listElementNames\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/element-names\n  method: put\n  operationId: setElementName\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/element-names\n  method: delete\n  operationId: removeElementName\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/webhooks\n  method: get\n\
  \  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/webhooks/{endpointId}\n  method: patch\n  operationId: updateWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/webhooks/{endpointId}\n  method: delete\n  operationId:\
  \ deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/webhooks/{endpointId}/secret\n  method: post\n  operationId: rotateWebhookSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/webhooks/{endpointId}/test\n  method: post\n  operationId: testWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/webhooks/{endpointId}/deliveries\n  method: get\n  operationId: listWebhookDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/errors\n  method: get\n  operationId: listErrors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/errors/{errorId}\n  method: get\n  operationId: getError\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/sourcemaps\n  method: get\n  operationId: listSourceMaps\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/{projectId}/sourcemaps\n  method: put\n  operationId: putSourceMap\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/{projectId}/sourcemaps\n  method: delete\n  operationId: deleteSourceMaps\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/hootlens-com/agentic-access/hootlens-com-agentic-access.yml
summary_line: 60 operations · 22 acting
tags:
- Analytics
- Session Replay
- Heatmaps
- User Experience
- Software-as-a-Service
- Parallel Platforms
---
