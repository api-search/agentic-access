---
acting_count: 31
action_class_counts:
  acting: 31
  connected: 44
api_specs:
- filename: pensar-agentlogs-api-openapi.yml
  format: yaml
  label: Pensar Agent Logs API
  slug: pensar-agentlogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-agentlogs-api-openapi.yml
- filename: pensar-applications-api-openapi.yml
  format: yaml
  label: Pensar Applications API
  slug: pensar-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-applications-api-openapi.yml
- filename: pensar-auth-api-openapi.yml
  format: yaml
  label: Pensar Auth API
  slug: pensar-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-auth-api-openapi.yml
- filename: pensar-domains-api-openapi.yml
  format: yaml
  label: Pensar Domains API
  slug: pensar-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-domains-api-openapi.yml
- filename: pensar-endpoints-api-openapi.yml
  format: yaml
  label: Pensar Endpoints API
  slug: pensar-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-endpoints-api-openapi.yml
- filename: pensar-fixes-api-openapi.yml
  format: yaml
  label: Pensar Fixes API
  slug: pensar-fixes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-fixes-api-openapi.yml
- filename: pensar-incidents-api-openapi.yml
  format: yaml
  label: Pensar Incidents API
  slug: pensar-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-incidents-api-openapi.yml
- filename: pensar-issues-api-openapi.yml
  format: yaml
  label: Pensar Issues API
  slug: pensar-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-issues-api-openapi.yml
- filename: pensar-knowledgebase-api-openapi.yml
  format: yaml
  label: Pensar Knowledge Base API
  slug: pensar-knowledgebase-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-knowledgebase-api-openapi.yml
- filename: pensar-pentests-api-openapi.yml
  format: yaml
  label: Pensar Pentests API
  slug: pensar-pentests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-pentests-api-openapi.yml
- filename: pensar-remediations-api-openapi.yml
  format: yaml
  label: Pensar Remediations API
  slug: pensar-remediations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-remediations-api-openapi.yml
- filename: pensar-topology-api-openapi.yml
  format: yaml
  label: Pensar Topology API
  slug: pensar-topology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-topology-api-openapi.yml
- filename: pensar-webhookendpoints-api-openapi.yml
  format: yaml
  label: Pensar Webhook Endpoints API
  slug: pensar-webhookendpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pensar/openapi/pensar-webhookendpoints-api-openapi.yml
consequence_counts:
  physical: 1
  read: 44
  write: 30
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Pensar Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /webhook-endpoints/{endpointId}/test
operation_count: 75
overview: 'Pensar exposes 75 API operations that an AI agent could call, of which 31 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 44 read, 30 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Pensar
provider_slug: pensar
slug: pensar-agentic-access
source_filename: pensar-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/pensar-console-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 75\n  by_action_class:\n    connected: 44\n    acting: 31\n  by_consequence:\n    read: 44\n    write: 30\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /incidents\n  method: get\n  operationId: incidents_listIncidents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /incidents/events\n  method: get\n  operationId: incidents_listIncidentEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /incidents/{incidentId}\n  method: get\n  operationId: incidents_getIncident\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /incidents/{incidentId}\n  method: patch\n  operationId: incidents_updateIncidentStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /incidents/{incidentId}/logs\n  method: get\n  operationId: incidents_listIncidentLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /incidents/{incidentId}/logs/{partId}/attachment\n  method: get\n  operationId: incidents_getIncidentLogAttachment\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pentests\n  method: get\n  operationId: pentests_listPentests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pentests\n  method: post\n  operationId: pentests_launchPentest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pentest-schedules\n  method: get\n  operationId: pentests_listPentestSchedules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pentest-schedules\n  method: post\n  operationId: pentests_createPentestSchedule\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pentest-schedules/{scheduleId}\n  method: delete\n  operationId: pentests_deletePentestSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pentest-schedules/{scheduleId}\n  method: patch\n  operationId: pentests_updatePentestSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /pentests/{pentestId}\n  method: get\n  operationId: pentests_getPentest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pentests/{pentestId}/reports\n  method: get\n  operationId: pentests_listPentestReports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pentests/{pentestId}/reports/{reportId}/download\n  method: get\n  operationId: pentests_getPentestReportDownload\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pentests/{pentestId}/targets\n  method: get\n  operationId: pentests_listPentestTargets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /issues\n  method: get\n  operationId: issues_listIssues\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /issues\n  method: patch\n  operationId: issues_bulkUpdateIssues\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /issues/{issueId}\n  method: get\n  operationId: issues_getIssue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /issues/{issueId}\n  method: patch\n  operationId: issues_updateIssue\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /issues/{issueId}/evidence\n  method: get\n  operationId: issues_getIssueEvidence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /issues/{issueId}/retest\n  method: post\n  operationId: issues_retestIssue\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /issues/{issueId}/retests\n  method: get\n  operationId: issues_listIssueRetests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /issues/{issueId}/pull-requests\n  method: get\n  operationId: issues_listIssuePullRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /issues/{issueId}/pull-requests\n  method: post\n  operationId: issues_linkIssuePullRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /issues/{issueId}/comments\n  method: get\n  operationId: issues_listIssueComments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /issues/{issueId}/comments\n  method: post\n  operationId: issues_createIssueComment\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /issues/{issueId}/fixes\n  method: get\n  operationId: fixes_listFixes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fixes/{fixId}\n  method: get\n  operationId: fixes_getFix\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /issues/{issueId}/remediations\n  method: get\n  operationId: remediations_listIssueRemediations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /issues/{issueId}/remediations\n  method: post\n  operationId: remediations_requestIssueRemediation\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /issues/{issueId}/handoff\n  method: get\n  operationId: remediations_getIssueHandoff\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /issues/{issueId}/remediations/current\n  method: get\n  operationId: remediations_getCurrentRemediation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /remediations/{remediationId}\n  method: get\n  operationId: remediations_getRemediation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /remediations/{remediationId}/refinements\n  method: post\n  operationId: remediations_refineRemediation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /issues/{issueId}/logs\n  method: get\n  operationId: agentLogs_listIssueLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /issues/{issueId}/logs/search\n  method: post\n  operationId: agentLogs_searchIssueLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /targets/{targetId}/logs\n  method: get\n  operationId: agentLogs_listTargetLogs\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /targets/{targetId}/logs/search\n  method: post\n  operationId: agentLogs_searchTargetLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains\n  method: get\n  operationId: domains_listDomains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /domains\n  method: post\n  operationId: domains_createDomain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /domain-allowlist\n  method: post\n  operationId: domains_addDomainAllowlistHosts\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps\n  method: get\n  operationId: applications_listApps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps\n  method: post\n  operationId: applications_createApp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{appId}\n  method: get\n  operationId: applications_getApp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{appId}\n  method: delete\n  operationId: applications_deleteApp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /apps/{appId}\n  method: patch\n  operationId: applications_updateApp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /search/apps\n  method: get\n  operationId: applications_searchApps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{appId}/endpoints\n\
  \  method: get\n  operationId: endpoints_listEndpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{appId}/endpoints\n  method: post\n  operationId: endpoints_createEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /endpoints/{endpointId}\n  method: get\n  operationId: endpoints_getEndpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /endpoints/{endpointId}\n  method: delete\n  operationId: endpoints_deleteEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /endpoints/{endpointId}\n  method: patch\n  operationId: endpoints_updateEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /search/endpoints\n  method: get\n  operationId: endpoints_searchEndpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /topology\n  method: get\n  operationId: topology_getTopology\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{appId}/topology\n\
  \  method: get\n  operationId: topology_getApplicationTopology\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /topology/records/{recordId}\n  method: get\n  operationId: topology_getTopologyRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /topology/records/{recordId}\n  method: put\n  operationId: topology_updateTopologyRecord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /topology/records/{recordId}\n  method: delete\n  operationId: topology_excludeTopologyRecord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /topology/records/{recordId}/versions\n  method: get\n  operationId: topology_listTopologyRecordVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /topology/records\n  method: post\n  operationId: topology_createTopologyRecord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /topology/records/{recordId}/versions/{version}/restore\n  method: post\n  operationId: topology_restoreTopologyRecordVersion\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /knowledge\n  method: get\n  operationId: knowledgeBase_listKnowledge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /knowledge\n  method: post\n  operationId: knowledgeBase_createKnowledge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /knowledge/{entryId}\n  method: get\n  operationId: knowledgeBase_getKnowledge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /knowledge/{entryId}\n  method: delete\n  operationId: knowledgeBase_archiveKnowledge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /knowledge/{entryId}\n  method: patch\n  operationId: knowledgeBase_updateKnowledge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook-endpoints\n  method: get\n  operationId: webhookEndpoints_listWebhookEndpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /webhook-endpoints\n  method: post\n  operationId: webhookEndpoints_createWebhookEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook-endpoints/{endpointId}\n  method: get\n  operationId: webhookEndpoints_getWebhookEndpoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook-endpoints/{endpointId}\n  method: delete\n  operationId: webhookEndpoints_deleteWebhookEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /webhook-endpoints/{endpointId}\n  method: patch\n  operationId: webhookEndpoints_updateWebhookEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook-endpoints/{endpointId}/test\n  method: post\n  operationId: webhookEndpoints_testWebhookEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook-endpoints/{endpointId}/deliveries\n  method: get\n  operationId: webhookEndpoints_listWebhookDeliveries\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/validate\n  method: get\n  operationId: auth_validateApiKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pensar/agentic-access/pensar-agentic-access.yml
summary_line: 75 operations · 31 acting
tags:
- Company
- Security
- Penetration Testing
- Application Security
- Offensive Security
- AI Agents
- Vulnerability Management
- DevSecOps
---
