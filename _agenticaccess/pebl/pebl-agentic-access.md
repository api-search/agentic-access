---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 48
api_specs:
- filename: pebl-benefits-api-openapi.yml
  format: yaml
  label: Pebl Benefits API
  slug: pebl-benefits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pebl/openapi/pebl-benefits-api-openapi.yml
- filename: pebl-compensation-api-openapi.yml
  format: yaml
  label: Pebl Compensation API
  slug: pebl-compensation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pebl/openapi/pebl-compensation-api-openapi.yml
- filename: pebl-employee-profile-api-openapi.yml
  format: yaml
  label: Pebl Employee Profile API
  slug: pebl-employee-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pebl/openapi/pebl-employee-profile-api-openapi.yml
- filename: pebl-health-check-api-openapi.yml
  format: yaml
  label: Pebl Health Check API
  slug: pebl-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pebl/openapi/pebl-health-check-api-openapi.yml
- filename: pebl-lead-generation-api-openapi.yml
  format: yaml
  label: Pebl Lead Generation API
  slug: pebl-lead-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pebl/openapi/pebl-lead-generation-api-openapi.yml
- filename: pebl-offboarding-api-openapi.yml
  format: yaml
  label: Pebl Offboarding API
  slug: pebl-offboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pebl/openapi/pebl-offboarding-api-openapi.yml
- filename: pebl-offer-generation-api-openapi.yml
  format: yaml
  label: Pebl Offer Generation API
  slug: pebl-offer-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pebl/openapi/pebl-offer-generation-api-openapi.yml
- filename: pebl-options-api-openapi.yml
  format: yaml
  label: Pebl Options API
  slug: pebl-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pebl/openapi/pebl-options-api-openapi.yml
- filename: pebl-quote-generation-api-openapi.yml
  format: yaml
  label: Pebl Quote Generation API
  slug: pebl-quote-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pebl/openapi/pebl-quote-generation-api-openapi.yml
- filename: pebl-time-off-api-openapi.yml
  format: yaml
  label: Pebl Time Off API
  slug: pebl-time-off-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pebl/openapi/pebl-time-off-api-openapi.yml
consequence_counts:
  read: 48
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Pebl Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 58
overview: 'Pebl exposes 58 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 48 read and 10 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Pebl
provider_slug: pebl
slug: pebl-agentic-access
source_filename: pebl-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: generated\nsource: openapi/pebl-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 58\n  by_action_class:\n    connected: 48\n    acting: 10\n  by_consequence:\n    read: 48\n    write: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /ext-developer/v1/lead\n  method: options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/lead\n  method: post\n  operationId: postLead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n \
  \     triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ext-developer/v1/lead\n  method: get\n  operationId: listLeads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/lead/{id}\n  method: options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/create-an-estimated-quote\n  method: options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/create-an-estimated-quote\n  method: post\n  operationId: postEstimatedQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ext-developer/v1/create-an-estimated-quote/{id}\n  method: options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/offers/generate-offer\n  method: options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/offers/generate-offer\n  method: post\n  operationId: postGenerateOffer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ext-developer/v1/offers/generate-offer/{id}\n  method: options\n  x-agentic-access:\n \
  \   action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/offers/approve-offer\n  method: options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/offers/approve-offer\n  method: post\n  operationId: postApproveOffer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ext-developer/v1/offers/approve-offer/{id}\n  method: options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/offers/invite-candidate\n  method: options\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/offers/invite-candidate\n  method: post\n  operationId: postInviteCandidate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ext-developer/v1/offers/invite-candidate/{id}\n  method: options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/time-off/requests\n  method: options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/time-off/requests\n\
  \  method: get\n  operationId: listTimeOffRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/time-off/create-request\n  method: options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/time-off/create-request\n  method: post\n  operationId: postTimeOffRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ext-developer/v1/time-off/create-request/{id}\n  method: options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n  \
  \  audit: none\n- path: /ext-developer/v1/time-off/review-request\n  method: options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/time-off/review-request\n  method: post\n  operationId: postReviewTimeOff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ext-developer/v1/time-off/review-request/{id}\n  method: options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/time-off/cancel-request\n  method: options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/time-off/cancel-request/{id}\n  method: options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/time-off/cancel-request/{id}\n  method: patch\n  operationId: patchCancelTimeOff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ext-developer/v1/time-off/get-balance\n  method: options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/time-off/get-balance/{id}\n  method: options\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/time-off/get-balance/{id}\n  method: get\n  operationId: getTimeOffBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/time-off/get-emp-timeoff-policies\n  method: options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/time-off/get-emp-timeoff-policies\n  method: get\n  operationId: listTimeOffPolicies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/time-off/get-emp-timeoff-policies/{id}\n  method: options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/employee-profile/list-employees\n  method: options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/employee-profile/list-employees\n  method: get\n  operationId: listEmployees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/employee-profile/get-employee-profile\n  method: options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/employee-profile/get-employee-profile\n  method: get\n  operationId: listGetEmployeeProfiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /ext-developer/v1/employee-profile/get-employee-profile/{id}\n  method: options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/employee-profile/update-employee-profile/{id}\n  method: options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/employee-profile/update-employee-profile/{id}\n  method: patch\n  operationId: patchUpdateEmployeeProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ext-developer/v1/offers\n  method: options\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/offers\n  method: get\n  operationId: listOffers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/offers/{id}\n  method: options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/compensations\n  method: options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/compensations\n  method: get\n  operationId: listCompensations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/compensations/{id}\n  method:\
  \ options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/benefits/benefit-plan-recommendations\n  method: options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/benefits/benefit-plan-recommendations\n  method: get\n  operationId: getBenefitPlanRecommendations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health-check\n  method: options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health-check\n  method: get\n  operationId: healthCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/offboarding-categories\n  method: options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/offboarding-categories\n  method: get\n  operationId: listOffboardingCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/offboarding-categories/{id}\n  method: options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/employment-end-requests\n  method: options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/employment-end-requests\n\
  \  method: get\n  operationId: listEmploymentEndRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/employment-end-requests\n  method: post\n  operationId: postEmploymentEndRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ext-developer/v1/employment-end-requests/{id}\n  method: options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ext-developer/v1/employment-end-requests/{id}\n  method: get\n  operationId: getEmploymentEndRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pebl/agentic-access/pebl-agentic-access.yml
summary_line: 58 operations · 10 acting
tags:
- Human Resources
- Payroll
- Global Workforce
- Employer of Record
- Artificial Intelligence
---
