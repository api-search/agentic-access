---
acting_count: 0
action_class_counts:
  connected: 17
api_specs:
- filename: leadchangegroup-com-service-api-openapi.yml
  format: yaml
  label: LeadChange Group Service API
  slug: leadchangegroup-com-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadchangegroup-com/openapi/leadchangegroup-com-service-api-openapi.yml
- filename: leadchangegroup-com-atlas-api-openapi.yml
  format: yaml
  label: LeadChange Group Atlas API
  slug: leadchangegroup-com-atlas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadchangegroup-com/openapi/leadchangegroup-com-atlas-api-openapi.yml
- filename: leadchangegroup-com-datasets-api-openapi.yml
  format: yaml
  label: LeadChange Group Datasets API
  slug: leadchangegroup-com-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadchangegroup-com/openapi/leadchangegroup-com-datasets-api-openapi.yml
consequence_counts:
  read: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: LeadChange Group Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'LeadChange Group exposes 17 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: LeadChange Group
provider_slug: leadchangegroup-com
slug: leadchangegroup-com-agentic-access
source_filename: leadchangegroup-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: generated\nsource: openapi/leadchangegroup-com-compliance-data-api-openapi.yml, openapi/leadchangegroup-com-hiring-cost-atlas-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 17\n  by_consequence:\n    read: 17\n  human_in_the_loop_required: 0\noperations:\n- path: /\n  method: get\n  operationId: index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status\n  method: get\n  operationId: status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /minimum-wage\n\
  \  method: get\n  operationId: minimumWage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payroll-taxes\n  method: get\n  operationId: payrollTaxes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /paid-leave\n  method: get\n  operationId: paidLeave\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /local-employer-costs\n  method: get\n  operationId: localEmployerCosts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payroll-calendar\n  method: get\n  operationId: payrollCalendar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /changes\n  method: get\n  operationId: ruleChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jurisdictions\n  method: get\n  operationId: jurisdictions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage\n  method: get\n  operationId: usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /states/\n  method: get\n  operationId: listStates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /states/{slug}/\n  method: get\n  operationId: getState\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payroll-tax-2027/\n  method: get\n  operationId: listPayrollTax2027\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payroll-tax-2027/{code}/\n  method: get\n  operationId: getPayrollTax2027\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payroll-calendar-2027/\n  method: get\n  operationId: listPayrollCalendar2027\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payroll-calendar-2027/{code}/\n  method: get\n  operationId: getPayrollCalendar2027\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /changes/\n  method: get\n  operationId: listChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/leadchangegroup-com/agentic-access/leadchangegroup-com-agentic-access.yml
summary_line: 17 operations
tags:
- Company
- US Compliance
- Payroll
- Minimum Wage
- Data API
---
