---
acting_count: 253
action_class_counts:
  acting: 253
  connected: 308
api_specs:
- filename: streamsets-alerts-api-openapi.yml
  format: yaml
  label: StreamSets Alerts API
  slug: streamsets-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamsets/openapi/streamsets-alerts-api-openapi.yml
- filename: streamsets-bannedemails-api-openapi.yml
  format: yaml
  label: StreamSets Banned Emails API
  slug: streamsets-bannedemails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamsets/openapi/streamsets-bannedemails-api-openapi.yml
- filename: streamsets-connection-api-openapi.yml
  format: yaml
  label: StreamSets Connection API
  slug: streamsets-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamsets/openapi/streamsets-connection-api-openapi.yml
- filename: streamsets-connections-api-openapi.yml
  format: yaml
  label: StreamSets Connections API
  slug: streamsets-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamsets/openapi/streamsets-connections-api-openapi.yml
- filename: streamsets-csp-api-openapi.yml
  format: yaml
  label: StreamSets Csp API
  slug: streamsets-csp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamsets/openapi/streamsets-csp-api-openapi.yml
- filename: streamsets-el-api-openapi.yml
  format: yaml
  label: StreamSets El API
  slug: streamsets-el-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamsets/openapi/streamsets-el-api-openapi.yml
- filename: streamsets-events-api-openapi.yml
  format: yaml
  label: StreamSets Events API
  slug: streamsets-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamsets/openapi/streamsets-events-api-openapi.yml
- filename: streamsets-eventsubs-api-openapi.yml
  format: yaml
  label: StreamSets Eventsubs API
  slug: streamsets-eventsubs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamsets/openapi/streamsets-eventsubs-api-openapi.yml
- filename: streamsets-externalactions-api-openapi.yml
  format: yaml
  label: StreamSets External Actions API
  slug: streamsets-externalactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamsets/openapi/streamsets-externalactions-api-openapi.yml
- filename: streamsets-jobrunner-api-openapi.yml
  format: yaml
  label: StreamSets Job Runner API
  slug: streamsets-jobrunner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamsets/openapi/streamsets-jobrunner-api-openapi.yml
- filename: streamsets-legacy-api-openapi.yml
  format: yaml
  label: StreamSets Legacy API
  slug: streamsets-legacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamsets/openapi/streamsets-legacy-api-openapi.yml
- filename: streamsets-messaging-api-openapi.yml
  format: yaml
  label: StreamSets Messaging API
  slug: streamsets-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamsets/openapi/streamsets-messaging-api-openapi.yml
- filename: streamsets-pipelinestore-api-openapi.yml
  format: yaml
  label: StreamSets Pipeline Store API
  slug: streamsets-pipelinestore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamsets/openapi/streamsets-pipelinestore-api-openapi.yml
- filename: streamsets-scheduler-api-openapi.yml
  format: yaml
  label: StreamSets Scheduler API
  slug: streamsets-scheduler-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamsets/openapi/streamsets-scheduler-api-openapi.yml
- filename: streamsets-security-api-openapi.yml
  format: yaml
  label: StreamSets Security API
  slug: streamsets-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamsets/openapi/streamsets-security-api-openapi.yml
- filename: streamsets-sequencing-api-openapi.yml
  format: yaml
  label: StreamSets Sequencing API
  slug: streamsets-sequencing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamsets/openapi/streamsets-sequencing-api-openapi.yml
- filename: streamsets-sla-api-openapi.yml
  format: yaml
  label: StreamSets Sla API
  slug: streamsets-sla-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamsets/openapi/streamsets-sla-api-openapi.yml
- filename: streamsets-topologies-api-openapi.yml
  format: yaml
  label: StreamSets Topologies API
  slug: streamsets-topologies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamsets/openapi/streamsets-topologies-api-openapi.yml
- filename: streamsets-time-series-api-openapi.yml
  format: yaml
  label: StreamSets Time Series API
  slug: streamsets-time-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamsets/openapi/streamsets-time-series-api-openapi.yml
consequence_counts:
  physical: 37
  read: 308
  safety-critical: 17
  write: 199
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 17
kind: agentic-access
layout: agentic-access
method: generated
name: StreamSets Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/csp/deployment/{depId}/forceStop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/csp/deployment/{depId}/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/csp/deployments/stopDeployments
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/csp/kubernetes/resetDeploymentYaml
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/deployment/{deploymentId}/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/deployments/stopDeployments
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/dpmAgent/{dpmAgentId}/acl
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/dpmAgent/{dpmAgentId}/permissions/{subjectId}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/job/{jobId}/forceStop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/job/{jobId}/resetErrorInfo
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/job/{jobId}/resetOffset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/job/{jobId}/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/jobs/forceStopJobs
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/jobs/resetOffset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/jobs/stopJobs
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/sdcs/shutdownEngines
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/sequencing/{sequenceId}/disable
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/csp/deployment/{depId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/csp/deployment/{depId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v1/csp/deployment/{depId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/csp/deployment/{depId}/acl
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/csp/deployment/{depId}/advancedConfiguration
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/csp/deployment/{depId}/clone
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/csp/deployment/{depId}/deactivateAndDeleteEngines
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/csp/deployment/{depId}/events
operation_count: 561
overview: 'StreamSets exposes 561 API operations that an AI agent could call, of which 253 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 308 read, 199 write, 37 physical, and 17 safety-critical.


  17 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: StreamSets
provider_slug: streamsets
slug: streamsets-agentic-access
source_filename: streamsets-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/streamsets-connection-openapi.yml, openapi/streamsets-jobrunner-openapi.yml,\n  openapi/streamsets-messaging-openapi.yml, openapi/streamsets-notification-openapi.yml, openapi/streamsets-pipelinestore-openapi.yml,\n  openapi/streamsets-provisioning-openapi.yml, openapi/streamsets-scheduler-openapi.yml, openapi/streamsets-security-openapi.yml,\n  openapi/streamsets-sequencing-openapi.yml, openapi/streamsets-sla-openapi.yml, openapi/streamsets-timeseries-openapi.yml,\n  openapi/streamsets-topology-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 561\n  by_action_class:\n    connected: 308\n    acting: 253\n  by_consequence:\n    read: 308\n    write: 199\n    physical: 37\n\
  \    safety-critical: 17\n  human_in_the_loop_required: 17\noperations:\n- path: /v1/connection/{connId}/acl\n  method: get\n  operationId: getAcl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connection/{connId}/acl\n  method: post\n  operationId: updateConnectionAcl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connection/{connId}/permissions/{subjectId}\n  method: get\n  operationId: getConnectionPermissionsForSubject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connection/{connId}/permissions/{subjectId}\n  method: post\n\
  \  operationId: updateConnectionPermissionsForSubject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connection/{connectionId}\n  method: get\n  operationId: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connection/{connectionId}\n  method: delete\n  operationId: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connection/{connId}\n  method: post\n  operationId: update\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connection/{connId}/getPipelineCommits\n  method: get\n  operationId: getPipelineCommitsUsedByConnection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connection/{connId}/countPipelineCommits\n  method: get\n  operationId: countPipelineCommitsUsedByConnection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connection/listAclAudits\n  method: get\n  operationId: listAclAuditsForOrg\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/connections/name\n  method: get\n  operationId: getConnectionName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections/{connectionId}/audit\n  method: get\n  operationId: getConnectionAudits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections/{orgId}/connectionAudits\n  method: get\n  operationId: listUserActionsForOrg\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections/names\n  method: post\n  operationId: getConnectionNames\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections/types\n\
  \  method: get\n  operationId: getConnectionNames_1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections\n  method: get\n  operationId: getConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections\n  method: put\n  operationId: createConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/connections/{connectionId}/tags\n  method: get\n  operationId: getConnectionTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/connections/{orgId}/connectionAuditsTime\n  method: get\n  operationId: getConnectionAuditsForOrgFilteredByTime\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections/namesTypes\n  method: get\n  operationId: getConnectionNamesAndTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections/tags\n  method: get\n  operationId: listAllConnectionTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connections/listAclAudits\n  method: get\n  operationId: listAclAuditsForOrg_1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobCD/configureMultipleCD\n\
  \  method: post\n  operationId: configureMultipleCD\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobCD/{jobId}/configureCD\n  method: post\n  operationId: configureCD\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/csp/listAclAudits\n  method: get\n  operationId: listAclAuditsForOrg\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/job/logMessages\n  method: get\n  operationId: getJobLogMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobPolicy/{jobId}\n  method: get\n  operationId: getJobPolicies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobPolicy\n  method: post\n  operationId: setJobPolicies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/saql/jobs/search/draftRuns\n  method: get\n  operationId: searchJobDraftRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/saql/jobs/search\n  method: get\n  operationId: searchJobInstances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/saql/jobs/search/templates\n  method: get\n  operationId: searchJobTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/saql/jobs/search/{jobId}/runs\n  method: get\n  operationId: searchJobRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/job/{jobId}/history\n  method: get\n  operationId: getHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/job/{jobId}/currentStatus\n\
  \  method: get\n  operationId: getCurrentStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/job/{jobId}/committedOffsets\n  method: get\n  operationId: downloadOffset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/job/{jobId}/latestCommittedOffsets\n  method: get\n  operationId: downloadLatestCommittedOffsets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/job/{jobId}/forceStop\n  method: post\n  operationId: forceStopJob\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession:\
  \ true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/job/{jobId}/acl\n  method: get\n  operationId: getJobAcl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/job/{jobId}/acl\n  method: post\n  operationId: updateJobAcl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/job/{jobId}/permissions/{subjectId}\n  method: get\n  operationId: getJobPermissionForSubject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/job/{jobId}/permissions/{subjectId}\n  method: post\n  operationId: updateJobPermissions\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/job/deleteSubjectFromAcl/{subjectId}\n  method: delete\n  operationId: deleteSubjectFromACL\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/job/{jobId}/duplicate\n  method: post\n  operationId: duplicatePipeline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/job/{jobId}/rollbackJobMigration\n  method: post\n  operationId: rollbackJobMigration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/job/{jobId}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/job/{jobId}\n  method: post\n  operationId: updateJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/job/{jobId}\n  method: delete\n  operationId:\
  \ removeJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/job/jobTagsBulk\n  method: post\n  operationId: getJobTagsBulk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/job/{templateJobId}/createAndStartJobInstancesAsync\n  method: post\n  operationId: createAndStartJobInstancesAsync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/job/{jobId}/start\n  method: post\n  operationId: startJob\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/job/{jobId}/uploadOffsetAsJson\n  method: post\n  operationId: uploadOffset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/job/{jobId}/uploadOffset\n  method: post\n  operationId: uploadOffset_1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/job/{jobId}/resetOffset\n\
  \  method: post\n  operationId: resetOffset\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/job/{jobId}/labels\n  method: get\n  operationId: getJobLabels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/job/{templateJobId}/createAndStartJobInstances\n  method: post\n  operationId: createAndStartJobInstances\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/job/{jobId}/stop\n\
  \  method: post\n  operationId: stopJob\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/job/{jobId}/sync\n  method: post\n  operationId: syncJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/job/{jobId}/acknowledgeError\n  method: post\n  operationId: acknowledgeError\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/job/{jobStatusId}/jobStatusHistory\n  method: get\n  operationId: getJobStatusHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/job/{jobTemplateId}/runHistory\n  method: get\n  operationId: getJobTemplateRunHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/job/{jobId}/balance\n  method: post\n  operationId: balanceJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/job/{jobId}/resetErrorInfo\n  method: post\n  operationId: resetErrorInfo\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/job/{jobId}/upgrade\n  method: post\n  operationId: upgradeJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/job/{jobId}/migrateJob\n  method: post\n  operationId: migrateJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/job/{jobId}/runMigrationTest\n  method: post\n  operationId: runMigrationTest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/job/{jobId}\n  method: delete\n  operationId: removeJob_1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/status\n  method: get\n  operationId: getAllJobStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/status\n  method: post\n  operationId:\
  \ getMultipleJobStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/deleteJobs\n  method: post\n  operationId: deleteJobs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/byStatus\n  method: get\n  operationId: getJobsByStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/labels\n  method: get\n  operationId: getAllJobLabels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/exportAllJobs\n  method: post\n\
  \  operationId: exportAllJobs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/importJobsFromJson\n  method: post\n  operationId: importJobsFromJson\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/importJobs\n  method: post\n  operationId: importJobs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/jobs/createJobs\n  method: put\n  operationId: createJobs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs\n  method: get\n  operationId: getJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs\n  method: post\n  operationId: getMultipleJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs\n  method: put\n  operationId: createJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/upgradeJobs\n  method: post\n  operationId: upgradeJobs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/deleteJobTemplates\n  method: post\n  operationId: deleteJobTemplates\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/startJobs\n  method: post\n  operationId: startJobs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/stopJobs\n  method: post\n  operationId: stopJobs\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/jobs/forceStopJobs\n  method: post\n  operationId: forceStopJobs\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/jobs/syncJobs\n  method: post\n  operationId:\
  \ syncJobs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/acknowledgeErrors\n  method: post\n  operationId: acknowledgeErrors\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/resetOffset\n  method: post\n  operationId: resetOffsetForJobs\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop:\
  \ required\n    audit: required\n- path: /v1/jobs/acls\n  method: post\n  operationId: getAclsForJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/purgeDeletedJobs\n  method: delete\n  operationId: purgeDeletedJobs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/archiveJobTemplates\n  method: post\n  operationId: archiveJobTemplates\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/updateJobs\n\
  \  method: post\n  operationId: updateJobs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/exportJobs\n  method: post\n  operationId: exportJobs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/forPipelineCommit\n  method: get\n  operationId: getJobsForPipelineCommit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/tags\n  method: get\n  operationId: getJobTags\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/count\n  method: get\n  operationId: getOrgJobsCount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/balanceSDCs\n  method: post\n  operationId: balanceSDCs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/purgeJobStatusHistory\n  method: delete\n  operationId: purgeJobStatusHistory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/jobs/draftRunJobForPipelineId\n  method: get\n  operationId: getDraftRunJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/balanceJobs\n  method: post\n  operationId: balanceJobs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/listAclAudits\n  method: get\n  operationId: listAclAuditsForOrg_1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/metrics/problematicJobs\n  method: get\n  operationId: getRedJobs\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/metrics/executors\n  method: get\n  operationId: getResourceMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/metrics/job/{jobId}\n  method: get\n  operationId: getJobMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/metrics/jobCountByStatus\n  method: get\n  operationId: getOrgJobsCountByStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/metrics/listAclAudits\n  method: get\n  operationId: listAclAuditsForOrg_2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/sdc/{sdcId}/updateLabels\n  method: post\n  operationId: updateLabels\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sdc/clearPipelinesCommitted/{sdcId}\n  method: post\n  operationId: clearPipelinesCommitted\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sdc/{sdcId}/pipelines\n  method: get\n  operationId: getPipelineStatuses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sdc/{sdcId}/acl\n\
  \  method: get\n  operationId: getDataCollectorAcl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sdc/{sdcId}/acl\n  method: post\n  operationId: updateDataCollectorAcl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sdc/memoryThresholdCompatibility/{sdcId}\n  method: get\n  operationId: checkMemoryThresholdsCompatibility\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sdc/{sdcId}/labels\n  method: get\n  operationId: getDataCollectorLabels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (159 KB total) ---\n# Full source: https://artifacts.apis.io/streamsets/agentic-access/streamsets-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/streamsets/agentic-access/streamsets-agentic-access.yml
summary_line: 561 operations · 253 acting · 17 human-in-the-loop
tags:
- Company
- Data Integration
- DataOps
- Data Pipeline
- ETL
- Streaming Data
- Change Data Capture
- Data Engineering
---
