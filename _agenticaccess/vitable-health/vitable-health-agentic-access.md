---
acting_count: 32
action_class_counts:
  acting: 32
  connected: 48
api_specs:
- filename: vitable-health-auth-api-openapi.yml
  format: yaml
  label: Vitable Health Auth API
  slug: vitable-health-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-auth-api-openapi.yml
- filename: vitable-health-carrierapplications-api-openapi.yml
  format: yaml
  label: Vitable Health Carrier Applications API
  slug: vitable-health-carrierapplications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-carrierapplications-api-openapi.yml
- filename: vitable-health-employees-api-openapi.yml
  format: yaml
  label: Vitable Health Employees API
  slug: vitable-health-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-employees-api-openapi.yml
- filename: vitable-health-employers-api-openapi.yml
  format: yaml
  label: Vitable Health Employers API
  slug: vitable-health-employers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-employers-api-openapi.yml
- filename: vitable-health-enrollments-api-openapi.yml
  format: yaml
  label: Vitable Health Enrollments API
  slug: vitable-health-enrollments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-enrollments-api-openapi.yml
- filename: vitable-health-groups-api-openapi.yml
  format: yaml
  label: Vitable Health Groups API
  slug: vitable-health-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-groups-api-openapi.yml
- filename: vitable-health-healthwallets-api-openapi.yml
  format: yaml
  label: Vitable Health Health Wallets API
  slug: vitable-health-healthwallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-healthwallets-api-openapi.yml
- filename: vitable-health-members-api-openapi.yml
  format: yaml
  label: Vitable Health Members API
  slug: vitable-health-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-members-api-openapi.yml
- filename: vitable-health-organizationdomains-api-openapi.yml
  format: yaml
  label: Vitable Health Organization Domains API
  slug: vitable-health-organizationdomains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-organizationdomains-api-openapi.yml
- filename: vitable-health-organizations-api-openapi.yml
  format: yaml
  label: Vitable Health Organizations API
  slug: vitable-health-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-organizations-api-openapi.yml
- filename: vitable-health-organizationuserinvitations-api-openapi.yml
  format: yaml
  label: Vitable Health Organization User Invitations API
  slug: vitable-health-organizationuserinvitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-organizationuserinvitations-api-openapi.yml
- filename: vitable-health-plans-api-openapi.yml
  format: yaml
  label: Vitable Health Plans API
  slug: vitable-health-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-plans-api-openapi.yml
- filename: vitable-health-sync-api-openapi.yml
  format: yaml
  label: Vitable Health Sync API
  slug: vitable-health-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-sync-api-openapi.yml
- filename: vitable-health-webhookevents-api-openapi.yml
  format: yaml
  label: Vitable Health Webhook Events API
  slug: vitable-health-webhookevents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitable-health/openapi/vitable-health-webhookevents-api-openapi.yml
consequence_counts:
  physical: 2
  read: 48
  safety-critical: 3
  write: 27
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: Vitable Health Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/employees/{employee_id}/terminate
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/enrollments/{enrollment_id}/terminate
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/organization-user-invitations/{invitation_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/carrier-applications/{carrier_application_id}/payment-tracking
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/members/{member_id}/ichra-payment-accounts/{payment_account_id}/card-sessions
operation_count: 80
overview: 'Vitable Health exposes 80 API operations that an AI agent could call, of which 32 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 48 read, 27 write, 2 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Vitable Health
provider_slug: vitable-health
slug: vitable-health-agentic-access
source_filename: vitable-health-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/vitable-health-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 80\n  by_action_class:\n    acting: 32\n    connected: 48\n  by_consequence:\n    write: 27\n    read: 48\n    safety-critical: 3\n    physical: 2\n  human_in_the_loop_required: 3\noperations:\n- path: /v1/auth/access-tokens\n  method: post\n  operationId: auth_issue_access_token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/employees/{employee_id}\n  method: get\n  operationId:\
  \ employees_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/employees/{employee_id}\n  method: patch\n  operationId: employees_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/employees/{employee_id}/enrollments\n  method: get\n  operationId: employees_list_enrollments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/employees/{employee_id}/reactivate\n  method: post\n  operationId: employees_reactivate_employee\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/employees/{employee_id}/terminate\n  method: post\n  operationId: employees_terminate_employee\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/employers/{employer_id}/employees\n  method: post\n  operationId: employees_create_employee\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/employers/{employer_id}/employees\n\
  \  method: get\n  operationId: employers_list_employees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/employers\n  method: get\n  operationId: employers_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/employers\n  method: post\n  operationId: employers_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/employers/{employer_id}\n  method: get\n  operationId: employers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/employers/{employer_id}\n  method: put\n  operationId: employers_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/employers/{employer_id}/census-sync\n  method: post\n  operationId: employers_submit_census_sync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/employers/{employer_id}/settings\n  method: put\n  operationId: employers_update_settings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/employers/hris-providers\n  method: get\n  operationId: employers_list_hris_providers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/employers/{employer_id}/hris\n  method: get\n  operationId: employers_get_hris\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/employers/{employer_id}/benefit-plan-years\n  method: get\n  operationId: employers_list_benefit_plan_years\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/employers/{employer_id}/benefit-plan-years/{benefit_plan_year_id}\n  method: get\n  operationId: employers_get_benefit_plan_year\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/employers/{employer_id}/benefit-plan-years/{benefit_plan_year_id}/enrollments\n  method: get\n  operationId: employers_list_benefit_plan_year_enrollments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/employers/{employer_id}/invoices\n  method: get\n  operationId: employers_list_invoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/employers/{employer_id}/invoices/{invoice_id}/pdf\n  method: get\n  operationId: employers_get_invoice_pdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/employers/{employer_id}/payroll-access-setup\n\
  \  method: get\n  operationId: employers_get_payroll_access_setup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/employers/{employer_id}/payroll-access-setup\n  method: put\n  operationId: employers_submit_payroll_access_setup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/employers/{employer_id}/payroll-deduction-statements\n  method: get\n  operationId: employers_list_payroll_deduction_statements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/employers/{employer_id}/payroll-integration-email\n  method: put\n  operationId: employers_ensure_payroll_integration_email\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/employers/{employer_id}/aca-full-time-employees\n  method: get\n  operationId: employers_list_employer_aca_full_time_employees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/enrollments/{enrollment_id}\n  method: get\n  operationId: enrollments_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/enrollments/{enrollment_id}/reissue\n  method: post\n  operationId: enrollments_reissue\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/enrollments/{enrollment_id}/terminate\n  method: post\n  operationId: enrollments_terminate\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/enrollments\n  method: get\n  operationId: enrollments_list_organization_enrollments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/enrollments/{enrollment_id}/carrier-question-responses\n  method: get\n  operationId: enrollments_get_carrier_question_responses\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/enrollments/{enrollment_id}/carrier-question-responses\n  method: put\n  operationId: enrollments_save_carrier_question_responses\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/enrollments/{enrollment_id}/medicare-coverage-type\n  method: get\n  operationId: enrollments_get_enrollment_medicare_coverage_type\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/enrollments/{enrollment_id}/plans\n  method: post\n  operationId: enrollments_search_enrollment_plans\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/enrollments/{enrollment_id}/selected-plan\n  method: put\n  operationId: enrollments_select_enrollment_plan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook-events\n  method: get\n  operationId: webhookEvents_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhook-events/{event_id}\n  method: get\n  operationId: webhookEvents_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhook-events/{event_id}/deliveries\n\
  \  method: get\n  operationId: webhookEvents_list_deliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/groups\n  method: get\n  operationId: groups_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/groups\n  method: post\n  operationId: groups_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/groups/{group_id}\n  method: get\n  operationId: groups_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/groups/{group_id}\n\
  \  method: patch\n  operationId: groups_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/groups/{group_id}/members/sync\n  method: post\n  operationId: sync_submit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/groups/{group_id}/members/sync/{request_id}\n  method: get\n  operationId: sync_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/members\n  method: get\n  operationId: members_list\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/members/{member_id}\n  method: get\n  operationId: members_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/members/{member_id}/dependents\n  method: get\n  operationId: members_list_dependents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/members/{member_id}/dependents\n  method: post\n  operationId: members_create_dependent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/members/{member_id}/employments\n\
  \  method: get\n  operationId: members_list_employments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/members/{member_id}/enrollments\n  method: get\n  operationId: members_list_enrollments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/members/{member_id}/household\n  method: get\n  operationId: members_get_household\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/members/{member_id}/id-cards\n  method: get\n  operationId: members_list_id_cards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/members/{member_id}/qualifying-life-events\n  method: get\n\
  \  operationId: members_list_qualifying_life_events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/members/{member_id}/qualifying-life-events\n  method: post\n  operationId: members_create_qualifying_life_event\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/members/{member_id}/dependent-enrollments\n  method: get\n  operationId: members_list_member_dependent_enrollments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/members/{member_id}/enrollment-audits\n  method: get\n  operationId: members_list_member_enrollment_audits\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/members/{member_id}/ichra-payment-accounts\n  method: get\n  operationId: members_list_member_ichra_payment_accounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/members/{member_id}/ichra-payment-accounts/{payment_account_id}/card-sessions\n  method: post\n  operationId: members_create_member_card_embed_session\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/qualifying-life-event-types\n  method: get\n  operationId: members_list_qualifying_life_event_types\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organizations\n  method: get\n  operationId: organizations_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/plans\n  method: get\n  operationId: plans_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/carrier-applications/{carrier_application_id}\n  method: get\n  operationId: carrierApplications_get_carrier_application\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/carrier-applications/{carrier_application_id}/agent-of-record\n  method: put\n  operationId: carrierApplications_change_carrier_application_agent_of_record\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/carrier-applications/{carrier_application_id}/applicants/{applicant_id}/ssn-reveal\n  method: post\n  operationId: carrierApplications_reveal_carrier_application_applicant_ssn\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/carrier-applications/{carrier_application_id}/assignment\n  method: post\n  operationId: carrierApplications_assign_carrier_application\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/carrier-applications/{carrier_application_id}/deeplink\n  method: get\n  operationId: carrierApplications_get_carrier_application_deeplink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/carrier-applications/{carrier_application_id}/payment-redirect\n  method: get\n  operationId: carrierApplications_get_carrier_application_payment_redirect\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/carrier-applications/{carrier_application_id}/payment-tracking\n  method: post\n  operationId: carrierApplications_record_carrier_application_payment_tracking\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/carrier-applications/{carrier_application_id}/plan\n  method: patch\n  operationId: carrierApplications_update_carrier_application_plan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/carrier-applications/{carrier_application_id}/reroute\n  method: get\n  operationId: carrierApplications_get_carrier_application_channel_options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/carrier-applications/{carrier_application_id}/reroute\n  method: post\n  operationId: carrierApplications_reroute_carrier_application\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/carrier-applications/{carrier_application_id}/status-updates\n  method: post\n  operationId: carrierApplications_record_carrier_application_status_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/carrier-applications/carriers\n  method: get\n  operationId: carrierApplications_list_carrier_application_carriers\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health-wallet-accounts/{health_wallet_account_id}/reimbursement-requests/proof-of-coverage-requirement\n  method: get\n  operationId: healthWallets_get_reimbursement_request_proof_of_coverage_requirement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organization-domains\n  method: get\n  operationId: organizationDomains_list_organization_domains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organization-domains\n  method: post\n  operationId: organizationDomains_request_organization_domain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organization-domains/{organization_domain_id}\n  method: delete\n  operationId: organizationDomains_remove_organization_domain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organization-user-invitations\n  method: get\n  operationId: organizationUserInvitations_list_organization_user_invitations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/organization-user-invitations\n  method: post\n  operationId: organizationUserInvitations_invite_organization_user\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/organization-user-invitations/{invitation_id}\n  method: delete\n  operationId: organizationUserInvitations_revoke_organization_user_invitation\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/vitable-health/agentic-access/vitable-health-agentic-access.yml
summary_line: 80 operations · 32 acting · 3 human-in-the-loop
tags:
- Company
- Health Benefits
- Healthcare
- Embedded Benefits
- ICHRA
- Payroll
- Human Resources
- Insurance
- Webhook
---
