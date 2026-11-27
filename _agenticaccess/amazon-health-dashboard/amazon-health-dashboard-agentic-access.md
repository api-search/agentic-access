---
acting_count: 15
action_class_counts:
  acting: 15
api_specs:
- filename: amazon-health-dashboard-aws-health-apis-and-notifications-api-openapi.yml
  format: yaml
  label: Amazon Health Dashboard AWS Health APIs And Notifications API
  slug: amazon-health-dashboard-aws-health-apis-and-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-health-dashboard/openapi/amazon-health-dashboard-aws-health-apis-and-notifications-api-openapi.yml
- filename: amazon-health-dashboard-operations-api-openapi.yml
  format: yaml
  label: Amazon Health Dashboard Health Dashboard Operations API
  slug: amazon-health-dashboard-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-health-dashboard/openapi/amazon-health-dashboard-operations-api-openapi.yml
consequence_counts:
  safety-critical: 1
  write: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon Health Dashboard Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#DisableHealthServiceAccessForOrganization
operation_count: 15
overview: 'Amazon Health Dashboard exposes 15 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 write and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon Health Dashboard
provider_slug: amazon-health-dashboard
slug: amazon-health-dashboard-agentic-access
source_filename: amazon-health-dashboard-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-health-dashboard-aws-health-apis-and-notifications-api-openapi.yml, openapi/amazon-health-dashboard-operations-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    acting: 15\n  by_consequence:\n    write: 14\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /#DescribeAffectedAccountsForOrganization\n  method: post\n  operationId: DescribeAffectedAccountsForOrganization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n     \
  \ - high-value\n    audit: required\n- path: /#DescribeAffectedEntities\n  method: post\n  operationId: DescribeAffectedEntities\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeAffectedEntitiesForOrganization\n  method: post\n  operationId: DescribeAffectedEntitiesForOrganization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeEntityAggregates\n  method: post\n  operationId: DescribeEntityAggregates\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeEventAggregates\n  method: post\n  operationId: DescribeEventAggregates\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeEventDetails\n  method: post\n  operationId: DescribeEventDetails\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeEventDetailsForOrganization\n  method: post\n  operationId: DescribeEventDetailsForOrganization\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeEvents\n  method: post\n  operationId: DescribeEvents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeEventsForOrganization\n  method: post\n  operationId: DescribeEventsForOrganization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /#DescribeEventTypes\n  method: post\n  operationId: DescribeEventTypes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeHealthServiceStatusForOrganization\n  method: post\n  operationId: DescribeHealthServiceStatusForOrganization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DisableHealthServiceAccessForOrganization\n  method: post\n  operationId: DisableHealthServiceAccessForOrganization\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /#EnableHealthServiceAccessForOrganization\n  method: post\n  operationId: EnableHealthServiceAccessForOrganization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeEntityAggregatesForOrganization\n  method: post\n  operationId: DescribeEntityAggregatesForOrganization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /#DescribeServiceLifecycle\n  method: post\n  operationId: DescribeServiceLifecycle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-health-dashboard/agentic-access/amazon-health-dashboard-agentic-access.yml
summary_line: 15 operations · 15 acting · 1 human-in-the-loop
tags:
- Amazon Web Services
- Health Monitoring
- Notification
- Service Status
---
