---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 25
api_specs:
- filename: legl-business-endpoints-api-openapi.yml
  format: yaml
  label: Legl Business Endpoints API
  slug: legl-business-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legl/openapi/legl-business-endpoints-api-openapi.yml
- filename: legl-business-report-endpoints-api-openapi.yml
  format: yaml
  label: Legl Business Report Endpoints API
  slug: legl-business-report-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legl/openapi/legl-business-report-endpoints-api-openapi.yml
- filename: legl-conflict-checks-api-openapi.yml
  format: yaml
  label: Legl Conflict Checks API
  slug: legl-conflict-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legl/openapi/legl-conflict-checks-api-openapi.yml
- filename: legl-engage-endpoints-api-openapi.yml
  format: yaml
  label: Legl Engage Endpoints API
  slug: legl-engage-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legl/openapi/legl-engage-endpoints-api-openapi.yml
- filename: legl-ongoing-monitoring-api-openapi.yml
  format: yaml
  label: Legl Ongoing Monitoring API
  slug: legl-ongoing-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legl/openapi/legl-ongoing-monitoring-api-openapi.yml
- filename: legl-organisation-api-openapi.yml
  format: yaml
  label: Legl Organisation API
  slug: legl-organisation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legl/openapi/legl-organisation-api-openapi.yml
- filename: legl-pay-endpoints-api-openapi.yml
  format: yaml
  label: Legl Pay Endpoints API
  slug: legl-pay-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legl/openapi/legl-pay-endpoints-api-openapi.yml
- filename: legl-risk-assessment-api-openapi.yml
  format: yaml
  label: Legl Risk Assessment API
  slug: legl-risk-assessment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legl/openapi/legl-risk-assessment-api-openapi.yml
- filename: legl-webhooks-api-openapi.yml
  format: yaml
  label: Legl Webhooks API
  slug: legl-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legl/openapi/legl-webhooks-api-openapi.yml
consequence_counts:
  physical: 2
  read: 25
  safety-critical: 1
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Legl Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/monitoring/disable/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/payments/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v1/payments/{reference}/
operation_count: 41
overview: 'Legl exposes 41 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read, 13 write, 2 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Legl
provider_slug: legl
slug: legl-agentic-access
source_filename: legl-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: generated\nsource: openapi/legl-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 41\n  by_action_class:\n    connected: 25\n    acting: 16\n  by_consequence:\n    read: 25\n    write: 13\n    safety-critical: 1\n    physical: 2\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/bank_accounts/\n  method: get\n  operationId: bank_accounts_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bank_accounts/{reference}/\n  method: get\n  operationId: bank_accounts_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /v1/business_reports/\n  method: get\n  operationId: business_reports_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/business_reports/{reference}/\n  method: get\n  operationId: business_reports_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/business_reports/{reference}/\n  method: patch\n  operationId: business_reports_partial_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/businesses/\n  method: get\n  operationId: businesses_list\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/businesses/\n  method: post\n  operationId: businesses_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/businesses/{reference}/\n  method: get\n  operationId: businesses_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/businesses/{reference}/company_report/\n  method: get\n  operationId: businesses_company_report_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/businesses/{reference}/company_report/\n\
  \  method: post\n  operationId: businesses_company_report_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/businesses/{reference}/sanctions_report/\n  method: get\n  operationId: businesses_sanctions_report_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/businesses/{reference}/sanctions_report/\n  method: post\n  operationId: businesses_sanctions_report_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/businesses/registry_search/\n  method: get\n  operationId: businesses_registry_search_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/conflict_checks/\n  method: get\n  operationId: conflict_checks_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/conflict_checks/{reference}/\n  method: get\n  operationId: conflict_checks_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/conflict_checks/{reference}/download_report/\n  method: get\n  operationId: conflict_checks_download_report_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/conflict_searches/\n  method: post\n  operationId: conflict_searches_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/conflict_searches/{uuid}/\n  method: get\n  operationId: conflict_searches_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/engage_requests/\n  method: get\n  operationId: engage_requests_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/engage_requests/\n  method: post\n  operationId: engage_requests_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/engage_requests/{reference}/\n  method: get\n  operationId: engage_requests_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/engage_requests/{reference}/\n  method: patch\n  operationId: engage_requests_partial_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/engage_requests/{reference}/mark_as_reviewed/\n  method: post\n  operationId: engage_requests_mark_as_reviewed_create\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/engage_requests/complete_manual_cdd/\n  method: post\n  operationId: engage_requests_complete_manual_cdd_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/engage_requests/reviewers/\n  method: get\n  operationId: engage_requests_reviewers_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/monitoring/disable/\n  method: post\n  operationId: monitoring_disable_create\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/organisation/\n  method: get\n  operationId: organisation_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payments/\n  method: get\n  operationId: payments_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payments/\n  method: post\n  operationId: payments_create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/payments/{reference}/\n  method: get\n  operationId: payments_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payments/{reference}/\n  method: patch\n  operationId: payments_partial_update\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/risk_assessment_templates/\n  method: get\n  operationId: risk_assessment_templates_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/risk_assessments/\n  method: get\n  operationId: risk_assessments_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/risk_assessments/\n  method: post\n  operationId: risk_assessments_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/risk_assessments/{uuid}/\n  method: get\n  operationId: risk_assessments_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/risk_assessments/{uuid}/\n  method: patch\n  operationId: risk_assessments_partial_update\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/risk_assessments/{uuid}/answers/\n  method: patch\n  operationId: risk_assessments_answers_partial_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/risk_assessments/{uuid}/calculate-score/\n  method: post\n  operationId: risk_assessments_calculate_score_create\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/risk_assessments/{uuid}/submit/\n  method: post\n  operationId: risk_assessments_submit_create\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workflows/\n  method: get\n  operationId: workflows_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workflows/{reference}/\n  method: get\n  operationId: workflows_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/legl/agentic-access/legl-agentic-access.yml
summary_line: 41 operations · 16 acting · 1 human-in-the-loop
tags:
- Company
- Legal Technology
- AML Compliance
- Client Onboarding
- Payments
- KYC
- Identity Verification
- Regulated Industries
---
