---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 11
api_specs:
- filename: reps-log-com-breakdown-api-openapi.yml
  format: yaml
  label: REPSLog Breakdown API
  slug: reps-log-com-breakdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reps-log-com/openapi/reps-log-com-breakdown-api-openapi.yml
- filename: reps-log-com-categories-api-openapi.yml
  format: yaml
  label: REPSLog Categories API
  slug: reps-log-com-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reps-log-com/openapi/reps-log-com-categories-api-openapi.yml
- filename: reps-log-com-dashboard-api-openapi.yml
  format: yaml
  label: REPSLog Dashboard API
  slug: reps-log-com-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reps-log-com/openapi/reps-log-com-dashboard-api-openapi.yml
- filename: reps-log-com-goal-progress-api-openapi.yml
  format: yaml
  label: REPSLog Goal Progress API
  slug: reps-log-com-goal-progress-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reps-log-com/openapi/reps-log-com-goal-progress-api-openapi.yml
- filename: reps-log-com-hours-summary-api-openapi.yml
  format: yaml
  label: REPSLog Hours Summary API
  slug: reps-log-com-hours-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reps-log-com/openapi/reps-log-com-hours-summary-api-openapi.yml
- filename: reps-log-com-me-api-openapi.yml
  format: yaml
  label: REPSLog Me API
  slug: reps-log-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reps-log-com/openapi/reps-log-com-me-api-openapi.yml
- filename: reps-log-com-participants-api-openapi.yml
  format: yaml
  label: REPSLog Participants API
  slug: reps-log-com-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reps-log-com/openapi/reps-log-com-participants-api-openapi.yml
- filename: reps-log-com-properties-api-openapi.yml
  format: yaml
  label: REPSLog Properties API
  slug: reps-log-com-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reps-log-com/openapi/reps-log-com-properties-api-openapi.yml
- filename: reps-log-com-stats-api-openapi.yml
  format: yaml
  label: REPSLog Stats API
  slug: reps-log-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reps-log-com/openapi/reps-log-com-stats-api-openapi.yml
- filename: reps-log-com-time-logs-api-openapi.yml
  format: yaml
  label: REPSLog Time Logs API
  slug: reps-log-com-time-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reps-log-com/openapi/reps-log-com-time-logs-api-openapi.yml
- filename: reps-log-com-user-settings-api-openapi.yml
  format: yaml
  label: REPSLog User Settings API
  slug: reps-log-com-user-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reps-log-com/openapi/reps-log-com-user-settings-api-openapi.yml
consequence_counts:
  read: 11
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: REPSLog Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'REPSLog exposes 15 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: REPSLog
provider_slug: reps-log-com
slug: reps-log-com-agentic-access
source_filename: reps-log-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/reps-log-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    acting: 4\n    connected: 11\n  by_consequence:\n    write: 4\n    read: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /time-logs\n  method: post\n  operationId: createTimeLog\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /time-logs\n  method: get\n  operationId: listTimeLogs\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /time-logs/batch\n  method: post\n  operationId: createTimeLogs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /time-logs/{id}\n  method: patch\n  operationId: updateTimeLog\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /time-logs/{id}\n  method: delete\n  operationId: deleteTimeLog\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /properties\n  method: get\n  operationId: listProperties\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /categories\n  method: get\n  operationId: listCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /participants\n  method: get\n  operationId: listParticipants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hours-summary\n  method: get\n  operationId: getHoursSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /breakdown\n  method: get\n  operationId: getBreakdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /goal-progress\n  method: get\n  operationId: getGoalProgress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard\n  method: get\n  operationId: getDashboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method: get\n  operationId: whoami\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /user-settings\n  method: get\n  operationId: getUserSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/reps-log-com/agentic-access/reps-log-com-agentic-access.yml
summary_line: 15 operations · 4 acting
tags:
- Company
- Real Estate
- Tax Compliance
- Time Tracking
---
