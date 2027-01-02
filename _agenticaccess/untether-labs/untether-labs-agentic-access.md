---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 29
api_specs:
- filename: untether-labs-appointment-types-api-openapi.yml
  format: yaml
  label: Untether Labs Appointment Types API
  slug: untether-labs-appointment-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untether-labs/openapi/untether-labs-appointment-types-api-openapi.yml
- filename: untether-labs-appointments-api-openapi.yml
  format: yaml
  label: Untether Labs Appointments API
  slug: untether-labs-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untether-labs/openapi/untether-labs-appointments-api-openapi.yml
- filename: untether-labs-employment-types-api-openapi.yml
  format: yaml
  label: Untether Labs Employment Types API
  slug: untether-labs-employment-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untether-labs/openapi/untether-labs-employment-types-api-openapi.yml
- filename: untether-labs-forecasting-api-openapi.yml
  format: yaml
  label: Untether Labs Forecasting API
  slug: untether-labs-forecasting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untether-labs/openapi/untether-labs-forecasting-api-openapi.yml
- filename: untether-labs-providers-api-openapi.yml
  format: yaml
  label: Untether Labs Providers API
  slug: untether-labs-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untether-labs/openapi/untether-labs-providers-api-openapi.yml
- filename: untether-labs-reporting-api-openapi.yml
  format: yaml
  label: Untether Labs Reporting API
  slug: untether-labs-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untether-labs/openapi/untether-labs-reporting-api-openapi.yml
- filename: untether-labs-roles-api-openapi.yml
  format: yaml
  label: Untether Labs Roles API
  slug: untether-labs-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untether-labs/openapi/untether-labs-roles-api-openapi.yml
- filename: untether-labs-settings-api-openapi.yml
  format: yaml
  label: Untether Labs Settings API
  slug: untether-labs-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untether-labs/openapi/untether-labs-settings-api-openapi.yml
- filename: untether-labs-shifts-api-openapi.yml
  format: yaml
  label: Untether Labs Shifts API
  slug: untether-labs-shifts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untether-labs/openapi/untether-labs-shifts-api-openapi.yml
- filename: untether-labs-teams-api-openapi.yml
  format: yaml
  label: Untether Labs Teams API
  slug: untether-labs-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untether-labs/openapi/untether-labs-teams-api-openapi.yml
- filename: untether-labs-time-off-api-openapi.yml
  format: yaml
  label: Untether Labs Time Off API
  slug: untether-labs-time-off-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untether-labs/openapi/untether-labs-time-off-api-openapi.yml
- filename: untether-labs-timekeeping-api-openapi.yml
  format: yaml
  label: Untether Labs Timekeeping API
  slug: untether-labs-timekeeping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untether-labs/openapi/untether-labs-timekeeping-api-openapi.yml
- filename: untether-labs-users-api-openapi.yml
  format: yaml
  label: Untether Labs Users API
  slug: untether-labs-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untether-labs/openapi/untether-labs-users-api-openapi.yml
consequence_counts:
  read: 29
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Untether Labs Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 42
overview: 'Untether Labs exposes 42 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 29 read and 13 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Untether Labs
provider_slug: untether-labs
slug: untether-labs-agentic-access
source_filename: untether-labs-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/untether-labs-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 42\n  by_action_class:\n    acting: 13\n    connected: 29\n  by_consequence:\n    write: 13\n    read: 29\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/appointment-types/{appointmentTypeId}\n  method: delete\n  operationId: v1_appointment-types__appointmentTypeId__archiveAppointmentType\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/appointment-types/{appointmentTypeId}\n\
  \  method: patch\n  operationId: v1_appointment-types__appointmentTypeId__updateAppointmentType\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/appointment-types\n  method: post\n  operationId: v1_appointment-types_createAppointmentType\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/appointment-types\n  method: get\n  operationId: v1_appointment-types_getAppointmentTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/appointments/{appointmentId}\n  method: delete\n  operationId: v1_appointments__appointmentId__deleteAppointment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/appointments/{appointmentId}\n  method: get\n  operationId: v1_appointments__appointmentId__getAppointment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/appointments/{appointmentId}\n  method: patch\n  operationId: v1_appointments__appointmentId__updateAppointment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/appointments\n  method: post\n  operationId: v1_appointments_createAppointment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/appointments\n  method: get\n  operationId: v1_appointments_getAppointments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/appointments/slots\n  method: post\n  operationId: v1_appointments_slots_searchAppointmentSlots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/employment-types/{id}\n  method: get\n  operationId:\
  \ v1_employment-types__id__getEmploymentType\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/employment-types\n  method: get\n  operationId: v1_employment-types_getEmploymentTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/forecasting/demand-config/{teamId}\n  method: get\n  operationId: v1_forecasting_demand-config__teamId__getDemandConfig\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/forecasting/demand\n  method: post\n  operationId: v1_forecasting_demand_uploadDemandForecast\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/providers/count\n  method: get\n  operationId: v1_providers_count_getProvidersCount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/providers\n  method: get\n  operationId: v1_providers_getProviders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reporting/reports/runs/{reportRunId}\n  method: get\n  operationId: v1_reporting_reports_runs__reportRunId__getReportRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/reporting/reports/runs\n  method: post\n  operationId: v1_reporting_reports_runs_createReportRun\n  x-agentic-access:\n    action-class: acting\n  \
  \  consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/reporting/reports/runs\n  method: get\n  operationId: v1_reporting_reports_runs_getReportRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/roles/{roleId}\n  method: get\n  operationId: v1_roles__roleId__getRole\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/roles\n  method: get\n  operationId: v1_roles_getRoles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/settings/labels/{labelId}\n  method: delete\n  operationId: v1_settings_labels__labelId__deleteLabel\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/settings/labels/{labelId}\n  method: get\n  operationId: v1_settings_labels__labelId__getLabel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/settings/labels/{labelId}\n  method: put\n  operationId: v1_settings_labels__labelId__updateLabel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/settings/labels\n  method: post\n  operationId: v1_settings_labels_createLabel\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/settings/labels\n  method: get\n  operationId: v1_settings_labels_getLabels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/settings/pay-codes/{payCodeId}\n  method: get\n  operationId: v1_settings_pay-codes__payCodeId__getPayCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/settings/pay-codes\n  method: get\n  operationId: v1_settings_pay-codes_getPayCodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/shifts\n  method: get\n  operationId: v1_shifts_getShifts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/teams/{teamId}\n  method: get\n  operationId: v1_teams__teamId__getTeam\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/teams\n  method: get\n  operationId: v1_teams_getTeams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/time-off/policies/{policyId}\n  method: get\n  operationId: v1_time-off_policies__policyId__getPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/time-off/policies\n  method: get\n  operationId:\
  \ v1_time-off_policies_getPolicies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/time-off/requests/{requestId}\n  method: get\n  operationId: v1_time-off_requests__requestId__getRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/time-off/requests/count\n  method: get\n  operationId: v1_time-off_requests_count_getTimeOffRequestsCount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/time-off/requests\n  method: get\n  operationId: v1_time-off_requests_getRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/timekeeping/timecard/{provider}\n  method:\
  \ get\n  operationId: v1_timekeeping_timecard__provider__getTimecard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/timekeeping/timecard/punches/{punchId}\n  method: delete\n  operationId: v1_timekeeping_timecard_punches__punchId__deleteTimecardPunch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/timekeeping/timecard/punches\n  method: post\n  operationId: v1_timekeeping_timecard_punches_createTimecardPunch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/timekeeping/timesheet\n  method: get\n  operationId: v1_timekeeping_timesheet_getTimesheets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/users/{userId}\n  method: get\n  operationId: v1_users__userId__getUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/users\n  method: get\n  operationId: v1_users_getUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/untether-labs/agentic-access/untether-labs-agentic-access.yml
summary_line: 42 operations · 13 acting
tags:
- AI Scheduling
- Workforce Management
- Healthcare
- AI Agents
- Forecasting
- Mobile App
- Integration
---
