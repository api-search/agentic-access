---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 19
api_specs:
- filename: inforcer-assessments-api-openapi.yml
  format: yaml
  label: Inforcer Assessments API
  slug: inforcer-assessments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inforcer/openapi/inforcer-assessments-api-openapi.yml
- filename: inforcer-audit-api-openapi.yml
  format: yaml
  label: Inforcer Audit API
  slug: inforcer-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inforcer/openapi/inforcer-audit-api-openapi.yml
- filename: inforcer-reports-api-openapi.yml
  format: yaml
  label: Inforcer Reports API
  slug: inforcer-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inforcer/openapi/inforcer-reports-api-openapi.yml
- filename: inforcer-tenants-api-openapi.yml
  format: yaml
  label: Inforcer Tenants API
  slug: inforcer-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inforcer/openapi/inforcer-tenants-api-openapi.yml
consequence_counts:
  read: 19
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Inforcer Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 21
overview: 'Inforcer exposes 21 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Inforcer
provider_slug: inforcer
slug: inforcer-agentic-access
source_filename: inforcer-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: generated\nsource: openapi/inforcer-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 19\n    acting: 2\n  by_consequence:\n    read: 19\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /beta/assessments\n  method: get\n  operationId: getAssessments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /beta/tenants/{tenantId}/assessments/{assessmentId}/runs\n  method: post\n  operationId: runAssessment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /beta/baselines\n  method: get\n  operationId: getBaselineGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /beta/alignmentScores\n  method: get\n  operationId: getAlignmentScores\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /beta/tenants\n  method: get\n  operationId: getAllTenants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /beta/tenants/{tenantId}\n  method: get\n  operationId: getTenantById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /beta/tenants/{tenantId}/policies\n  method: get\n  operationId: getTenantPolicies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /beta/tenants/{tenantId}/alignmentDetails\n  method: get\n  operationId: getAlignmentDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /beta/auditEvents/eventTypes\n  method: get\n  operationId: getEventTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /beta/auditEvents/search\n  method: post\n  operationId: searchAuditEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /beta/reports/runs\n \
  \ method: get\n  operationId: listReportRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /beta/reports/runs\n  method: post\n  operationId: queueReportRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /beta/reports/types\n  method: get\n  operationId: getReportTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /beta/reports/runs/{reportRunId}/outputs\n  method: get\n  operationId: listReportRunOutputs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n   \
  \ audit: none\n- path: /beta/reports/runs/{reportRunId}/outputs/{outputId}\n  method: get\n  operationId: getReportRunOutput\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /beta/tenants/{tenantId}/users\n  method: get\n  operationId: searchUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /beta/tenants/{tenantId}/users/{userId}\n  method: get\n  operationId: getUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /beta/tenants/{tenantId}/groups\n  method: get\n  operationId: searchGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /beta/tenants/{tenantId}/groups/{groupId}\n\
  \  method: get\n  operationId: getGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /beta/tenants/{tenantId}/roles\n  method: get\n  operationId: getTenantRoles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /beta/tenants/{tenantId}/secureScores\n  method: get\n  operationId: getTenantSecureScores\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/inforcer/agentic-access/inforcer-agentic-access.yml
summary_line: 21 operations · 2 acting
tags:
- Company
- MSP
- Microsoft 365
- Security
- Artificial Intelligence
---
