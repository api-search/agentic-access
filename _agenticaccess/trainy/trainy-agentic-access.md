---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 19
api_specs:
- filename: trainy-auth-api-openapi.yml
  format: yaml
  label: Trainy Auth API
  slug: trainy-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trainy/openapi/trainy-auth-api-openapi.yml
- filename: trainy-dashboards-api-openapi.yml
  format: yaml
  label: Trainy Dashboards API
  slug: trainy-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trainy/openapi/trainy-dashboards-api-openapi.yml
- filename: trainy-projects-api-openapi.yml
  format: yaml
  label: Trainy Projects API
  slug: trainy-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trainy/openapi/trainy-projects-api-openapi.yml
- filename: trainy-runs-api-openapi.yml
  format: yaml
  label: Trainy Runs API
  slug: trainy-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trainy/openapi/trainy-runs-api-openapi.yml
consequence_counts:
  read: 19
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Trainy Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 30
overview: 'Trainy exposes 30 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read and 11 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Trainy
provider_slug: trainy
slug: trainy-agentic-access
source_filename: trainy-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/trainy-pluto-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 30\n  by_action_class:\n    acting: 11\n    connected: 19\n  by_consequence:\n    write: 11\n    read: 19\n  human_in_the_loop_required: 0\noperations:\n- path: /api/runs/create\n  method: post\n  operationId: createANewRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/runs/resume\n  method: post\n  operationId: resumeAnExistingRun\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/runs/status/update\n  method: post\n  operationId: updateRunStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/runs/status/history\n  method: get\n  operationId: getRunStatusTransitionHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/runs/logName/add\n  method: post\n  operationId: addLogNamesToARun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/runs/tags/update\n  method: post\n  operationId: updateRunTags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/runs/notes/update\n  method: post\n  operationId: updateRunNotes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/runs/config/update\n  method: post\n  operationId: updateRunConfig\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/runs/list\n  method: get\n  operationId: listRunsWithOptionalSearchAndTagFiltering\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/runs/modelGraph/create\n  method: post\n  operationId: createModelGraph\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/runs/auth/validate\n  method: get\n  operationId: validateAPIKey\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/runs/details/{runId}\n  method: get\n  operationId: getFullRunDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/runs/details/by-display-id/{displayId}\n  method: get\n  operationId: getRunDetailsByDisplayID\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/runs/logs\n  method: get\n  operationId: queryConsoleLogsFromARun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/runs/metrics\n  method: get\n  operationId: queryMetricsFromARun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/runs/metrics/raw\n  method: get\n  operationId: queryRawUnDedupedMetricWritesFromARun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/runs/files\n  method: get\n  operationId: getFilesAndArtifactsFromARun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/runs/projects\n  method: get\n  operationId: listAllProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/runs/statistics\n  method: get\n  operationId: getStatisticsForARunSMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/runs/compare\n  method: get\n  operationId:\
  \ compareMetricsAcrossMultipleRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/runs/metric-names\n  method: get\n  operationId: listDistinctMetricNamesInAProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/runs/leaderboard\n  method: get\n  operationId: rankRunsByAMetric\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/runs/{runId}\n  method: get\n  operationId: getRunByID\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/dashboards/list\n  method: get\n  operationId: listDashboardsForAProject\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/dashboards/details/{viewId}\n  method: get\n  operationId: getADashboardWithItsFullConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/dashboards/details/{viewId}/versions\n  method: get\n  operationId: listImmutableDashboardVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/dashboards/details/{viewId}/versions/{version}\n  method: get\n  operationId: getAnImmutableDashboardVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/dashboards/create\n  method: post\n  operationId: createADashboard\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/dashboards/update\n  method: post\n  operationId: updateADashboard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/dashboards/restore\n  method: post\n  operationId: restoreAHistoricalDashboardVersion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/trainy/agentic-access/trainy-agentic-access.yml
summary_line: 30 operations · 11 acting
tags:
- Company
- Machine Learning
- MLOps
- Experiment Tracking
- GPU
- Kubernetes
- AI Infrastructure
- MCP
---
