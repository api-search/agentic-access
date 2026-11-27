---
acting_count: 25
action_class_counts:
  acting: 25
  connected: 30
api_specs:
- filename: finch-connect-api-openapi.yml
  format: yaml
  label: Finch Connect API
  slug: finch-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finch/openapi/finch-connect-api-openapi.yml
- filename: finch-benefits-api-openapi.yml
  format: yaml
  label: Finch Benefits API
  slug: finch-benefits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finch/openapi/finch-benefits-api-openapi.yml
- filename: finch-deductions-api-openapi.yml
  format: yaml
  label: Finch Deductions API
  slug: finch-deductions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finch/openapi/finch-deductions-api-openapi.yml
- filename: finch-documents-api-openapi.yml
  format: yaml
  label: Finch Documents API
  slug: finch-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finch/openapi/finch-documents-api-openapi.yml
- filename: finch-management-api-openapi.yml
  format: yaml
  label: Finch Management API
  slug: finch-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finch/openapi/finch-management-api-openapi.yml
- filename: finch-organization-api-openapi.yml
  format: yaml
  label: Finch Organization API
  slug: finch-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finch/openapi/finch-organization-api-openapi.yml
- filename: finch-payroll-api-openapi.yml
  format: yaml
  label: Finch Payroll API
  slug: finch-payroll-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finch/openapi/finch-payroll-api-openapi.yml
- filename: finch-sandbox-api-openapi.yml
  format: yaml
  label: Finch Sandbox API
  slug: finch-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finch/openapi/finch-sandbox-api-openapi.yml
consequence_counts:
  physical: 1
  read: 30
  write: 24
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Finch Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /sandbox/payment
operation_count: 55
overview: 'Finch exposes 55 API operations that an AI agent could call, of which 25 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 30 read, 24 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Finch
provider_slug: finch
slug: finch-agentic-access
source_filename: finch-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/finch-benefits-api-openapi.yml, openapi/finch-connect-api-openapi.yml, openapi/finch-deductions-api-openapi.yml,\n  openapi/finch-documents-api-openapi.yml, openapi/finch-management-api-openapi.yml, openapi/finch-organization-api-openapi.yml,\n  openapi/finch-payroll-api-openapi.yml, openapi/finch-sandbox-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 55\n  by_action_class:\n    connected: 30\n    acting: 25\n  by_consequence:\n    read: 30\n    write: 24\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /employer/plans\n  method: get\n  operationId: list-plans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /employer/plans/{plan_id}\n  method: get\n  operationId: get-plan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /employer/plans-enrollments\n  method: get\n  operationId: list-plan-enrollments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /employer/plans-enrollments\n  method: post\n  operationId: get-plan-enrollments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /employer/plans-dependents\n  method: get\n  operationId: list-plan-dependents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /employer/plans-dependents\n\
  \  method: post\n  operationId: get-plan-dependents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /connect/sessions\n  method: post\n  operationId: post-connect-sessions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /connect/sessions/reauthenticate\n  method: post\n  operationId: post-connect-sessions-reauthenticate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /employer/benefits\n  method: get\n  operationId:\
  \ get-company-benefits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /employer/benefits\n  method: post\n  operationId: create-company-benefits\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /employer/benefits/register\n  method: post\n  operationId: register-company-benefits\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /employer/benefits/meta\n  method: get\n  operationId: get-company-benefits-meta\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /employer/benefits/{benefit_id}\n  method: get\n  operationId: get-company-benefit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /employer/benefits/{benefit_id}\n  method: post\n  operationId: update-company-benefits\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /employer/benefits/{benefit_id}/enrolled\n  method: get\n  operationId: get-company-benefits-enrolled\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /employer/benefits/{benefit_id}/individuals\n  method: get\n  operationId: get-individual-benefits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /employer/benefits/{benefit_id}/individuals\n  method: post\n  operationId: post-employer-individual-benefits-benefit_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /employer/benefits/{benefit_id}/individuals\n  method: delete\n  operationId: delete-individual-benefits\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /employer/documents\n  method: get\n  operationId: list-documents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /employer/documents/{document_id}\n  method: get\n  operationId: get-document\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/token\n  method: post\n  operationId: create-access-token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /providers\n  method: get\n  operationId: get-providers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /introspect\n  method: get\n  operationId: get-introspect\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /disconnect\n  method: post\n  operationId: post-disconnect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /forward\n  method: post\n  operationId: post-forward\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs/automated\n  method: get\n  operationId:\
  \ get-jobs-automated\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/automated\n  method: post\n  operationId: post-jobs-automated\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs/automated/{job_id}\n  method: get\n  operationId: get-jobs-job_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/manual/{job_id}\n  method: get\n  operationId: get-jobs-manual-job_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /disconnect-entity\n\
  \  method: post\n  operationId: post-disconnect-entity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /employer/company\n  method: get\n  operationId: get-company\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /employer/directory\n  method: get\n  operationId: get-directory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /employer/individual\n  method: post\n  operationId: get-individual\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /employer/employment\n  method: post\n  operationId: get-employment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /employer/payment\n  method: get\n  operationId: get-payment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /employer/pay-statement\n  method: post\n  operationId: get-pay-statement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /employer/pay-statement-item\n  method: get\n  operationId: get-pay-statement-item\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /employer/pay-statement-item/rule\n  method: post\n  operationId: create-rule\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /employer/pay-statement-item/rule\n  method: get\n  operationId: get-rules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /employer/pay-statement-item/rule/{rule_id}\n  method: put\n  operationId: update-rule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /employer/pay-statement-item/rule/{rule_id}\n  method: delete\n  operationId: delete-rule\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /employer/pay-groups\n  method: get\n  operationId: get-all-pay-groups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /employer/pay-groups/{pay_group_id}\n  method: get\n  operationId: get-pay-group\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /employer/ledger-items\n  method: post\n  operationId: get-ledger-items\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sandbox/connections\n  method: post\n  operationId: post-sandbox-connections\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sandbox/connections/accounts\n  method: post\n  operationId: post-sandbox-connections-accounts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sandbox/connections/accounts\n  method: put\n  operationId: put-sandbox-connections-accounts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /sandbox/company\n  method: put\n  operationId: put-sandbox-company\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sandbox/directory\n  method: post\n  operationId: post-sandbox-directory\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sandbox/individual/{individual_id}\n  method: put\n  operationId: put-sandbox-individual-individual_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sandbox/employment/{individual_id}\n  method: put\n  operationId: put-sandbox-employment-individual_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sandbox/payment\n  method: post\n  operationId: post-sandbox-payment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sandbox/jobs\n  method: post\n  operationId:\
  \ post-sandbox-job\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sandbox/jobs/configuration\n  method: get\n  operationId: get-sandbox-jobs-configuration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sandbox/jobs/configuration\n  method: put\n  operationId: put-sandbox-jobs-configuration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/finch/agentic-access/finch-agentic-access.yml
summary_line: 55 operations · 25 acting
tags:
- Employment
- HRIS
- Payroll
- Benefits
- Human Resources
- Unified API
- Workforce
- Integration
- Employee Benefits
---
