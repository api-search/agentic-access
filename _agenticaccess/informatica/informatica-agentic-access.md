---
acting_count: 23
action_class_counts:
  acting: 23
  connected: 34
api_specs:
- filename: informatica-authentication-api-openapi.yml
  format: yaml
  label: Informatica Authentication API
  slug: informatica-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/informatica/openapi/informatica-authentication-api-openapi.yml
- filename: informatica-connections-api-openapi.yml
  format: yaml
  label: Informatica Connections API
  slug: informatica-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/informatica/openapi/informatica-connections-api-openapi.yml
- filename: informatica-jobs-api-openapi.yml
  format: yaml
  label: Informatica Jobs API
  slug: informatica-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/informatica/openapi/informatica-jobs-api-openapi.yml
- filename: informatica-mapping-tasks-api-openapi.yml
  format: yaml
  label: Informatica Mapping Tasks API
  slug: informatica-mapping-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/informatica/openapi/informatica-mapping-tasks-api-openapi.yml
- filename: informatica-mappings-api-openapi.yml
  format: yaml
  label: Informatica Mappings API
  slug: informatica-mappings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/informatica/openapi/informatica-mappings-api-openapi.yml
- filename: informatica-schedules-api-openapi.yml
  format: yaml
  label: Informatica Schedules API
  slug: informatica-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/informatica/openapi/informatica-schedules-api-openapi.yml
- filename: informatica-job-api-openapi.yml
  format: yaml
  label: Informatica Job API
  slug: informatica-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/informatica/openapi/informatica-job-api-openapi.yml
- filename: informatica-profile-api-openapi.yml
  format: yaml
  label: Informatica Profile API
  slug: informatica-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/informatica/openapi/informatica-profile-api-openapi.yml
- filename: informatica-profile-results-api-openapi.yml
  format: yaml
  label: Informatica Profile Results API
  slug: informatica-profile-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/informatica/openapi/informatica-profile-results-api-openapi.yml
- filename: informatica-query-api-openapi.yml
  format: yaml
  label: Informatica Query API
  slug: informatica-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/informatica/openapi/informatica-query-api-openapi.yml
- filename: informatica-run-management-api-openapi.yml
  format: yaml
  label: Informatica Run Management API
  slug: informatica-run-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/informatica/openapi/informatica-run-management-api-openapi.yml
consequence_counts:
  read: 34
  safety-critical: 2
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Informatica Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /profiling-service/api/v1/job/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /saas/api/v2/job/stop
operation_count: 57
overview: 'Informatica exposes 57 API operations that an AI agent could call, of which 23 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 34 read, 21 write, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Informatica
provider_slug: informatica
slug: informatica-agentic-access
source_filename: informatica-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/informatica-authentication-api-openapi.yml, openapi/informatica-connections-api-openapi.yml,\n  openapi/informatica-job-api-openapi.yml, openapi/informatica-jobs-api-openapi.yml, openapi/informatica-mapping-tasks-api-openapi.yml,\n  openapi/informatica-mappings-api-openapi.yml, openapi/informatica-profile-api-openapi.yml,\n  openapi/informatica-profile-results-api-openapi.yml, openapi/informatica-query-api-openapi.yml,\n  openapi/informatica-run-management-api-openapi.yml, openapi/informatica-schedules-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 57\n  by_action_class:\n    acting: 23\n    connected: 34\n  by_consequence:\n    write: 21\n    read: 34\n    safety-critical:\
  \ 2\n  human_in_the_loop_required: 2\noperations:\n- path: /ma/api/v2/user/login\n  method: post\n  operationId: login\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /saas/api/v2/user/logout\n  method: post\n  operationId: logout\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /saas/api/v2/connection\n  method: get\n  operationId: listConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /saas/api/v2/connection\n\
  \  method: post\n  operationId: createConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /saas/api/v2/connection/{connectionId}\n  method: get\n  operationId: getConnection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /saas/api/v2/connection/{connectionId}\n  method: put\n  operationId: updateConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /saas/api/v2/connection/{connectionId}\n  method: delete\n\
  \  operationId: deleteConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /saas/api/v2/connection/name/{connectionName}\n  method: get\n  operationId: getConnectionByName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /saas/api/v2/connection/search\n  method: get\n  operationId: searchConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /saas/api/v2/connection/{connectionId}/test\n  method: post\n  operationId: testConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /profiling-service/api/v1/job/{id}\n  method: get\n  operationId: getJobById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profiling-service/api/v1/job/runningJobs/{profileId}\n  method: get\n  operationId: getRunningJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profiling-service/api/v1/job/getSessionLogs/{jobStepId}\n  method: get\n  operationId: getSessionLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profiling-service/api/v1/job/resume\n  method: post\n  operationId: resumeJob\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /profiling-service/api/v1/job/stop\n  method: post\n  operationId: stopJob\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /saas/api/v2/job\n  method: post\n  operationId: startJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /saas/api/v2/job/stop\n  method: post\n  operationId: stopJob\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /saas/api/v2/activity/activityLog\n  method: get\n  operationId: getActivityLog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /saas/api/v2/mttask\n  method: get\n  operationId: listMappingTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /saas/api/v2/mttask\n  method: post\n  operationId: createMappingTask\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /saas/api/v2/mttask/{taskId}\n  method: get\n  operationId: getMappingTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /saas/api/v2/mttask/{taskId}\n  method: put\n  operationId: updateMappingTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /saas/api/v2/mttask/{taskId}\n  method: delete\n  operationId: deleteMappingTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /saas/api/v2/mttask/name/{taskName}\n  method: get\n  operationId: getMappingTaskByName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /saas/api/v2/mapping\n  method: get\n  operationId: listMappings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /saas/api/v2/mapping/{mappingId}\n  method: get\n  operationId: getMapping\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /saas/api/v2/mapping/name/{mappingName}\n  method: get\n  operationId: getMappingByName\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /saas/api/v2/mapping/search\n  method: get\n  operationId: searchMappings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profiling-service/api/v1/profile/{id}\n  method: delete\n  operationId: deleteProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /profiling-service/api/v1/profile/{id}\n  method: get\n  operationId: getProfileById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profiling-service/api/v1/profile/{id}/execute\n\
  \  method: post\n  operationId: executeProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /profiling-service/api/v1/profile\n  method: get\n  operationId: listAllProfiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metric-store/api/v1/Profiles('{profileId}')/CompareColumns\n  method: get\n  operationId: compareColumns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metric-store/api/v1/Profiles('{profileId}')/CompareColumnValues\n  method: get\n  operationId: compareColumnValues\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metric-store/api/v1/Profiles('{profileId}')/CompareProfileRuns\n  method: get\n  operationId: compareRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metric-store/api/v1/Profiles('{profileId}')/Columns('{columnId}')/CompareProfileRuns\n  method: get\n  operationId: compareRunsByColumn\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metric-store/api/v1/Profiles('{profileId}')/Export\n  method: get\n  operationId: exportProfileResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metric-store/api/v1/odata/Profiles('{profileId}')/Columns('{columnId}')\n  method:\
  \ get\n  operationId: getColumnById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metric-store/api/v1/odata/Profiles('{profileId}')/Columns('{columnId}')/DataTypes\n  method: get\n  operationId: getDatatypesInferencesByColumnId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metric-store/api/v1/odata/Profiles('{profileId}')/Columns('{columnId}')/Patterns\n  method: get\n  operationId: getPatternInferencesByColumnId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metric-store/api/v1/odata/Profiles('{profileId}')/Columns('{columnId}')/ValueFrequencies\n  method: get\n  operationId: getValueFrequenciesByColumnId\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metric-store/api/v1/odata/Profiles('{profileId}')/Columns\n  method: get\n  operationId: listAllColumns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profiling-service/api/v1/query\n  method: post\n  operationId: createQueryOperation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /profiling-service/api/v1/query\n  method: get\n  operationId: listAllQueryOperationsByProfileLight\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profiling-service/api/v1/query/{id}\n\
  \  method: delete\n  operationId: deleteDrillDownOperation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /profiling-service/api/v1/query/{id}\n  method: get\n  operationId: getQueryOperationById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profiling-service/api/v1/query/{id}\n  method: put\n  operationId: updateQueryOperation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /profiling-service/api/v1/query/{id}/execute\n\
  \  method: post\n  operationId: executePublic\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /profiling-service/api/v1/query/{queryId}/queryResults\n  method: get\n  operationId: getQueryResultsPublic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profiling-service/api/v1/runDetail\n  method: delete\n  operationId: deleteRuns\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /profiling-service/api/v1/runDetail\n\
  \  method: get\n  operationId: listRunDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profiling-service/api/v1/runDetail/{id}\n  method: get\n  operationId: getRunDetailById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /saas/api/v2/schedule\n  method: get\n  operationId: listSchedules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /saas/api/v2/schedule\n  method: post\n  operationId: createSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /saas/api/v2/schedule/{scheduleId}\n  method: get\n  operationId: getSchedule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /saas/api/v2/schedule/{scheduleId}\n  method: put\n  operationId: updateSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /saas/api/v2/schedule/{scheduleId}\n  method: delete\n  operationId: deleteSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/informatica/agentic-access/informatica-agentic-access.yml
summary_line: 57 operations · 23 acting · 2 human-in-the-loop
tags:
- Address Verification
- B2B Gateway
- Cloud Services
- Data Governance
- Data Integration
- Data Profiling
- Data Quality
- Enterprise Software
- ETL
- IDMC
- IICS
- Master Data Management
- Reference Data Management
- Data Catalog
---
