---
acting_count: 33
action_class_counts:
  acting: 33
  connected: 43
api_specs:
- filename: shor-attachments-api-openapi.yml
  format: yaml
  label: Shor Attachments API
  slug: shor-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-attachments-api-openapi.yml
- filename: shor-attention-items-api-openapi.yml
  format: yaml
  label: Shor Attention Items API
  slug: shor-attention-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-attention-items-api-openapi.yml
- filename: shor-balances-api-openapi.yml
  format: yaml
  label: Shor Balances API
  slug: shor-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-balances-api-openapi.yml
- filename: shor-business-api-openapi.yml
  format: yaml
  label: Shor Business API
  slug: shor-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-business-api-openapi.yml
- filename: shor-contracts-api-openapi.yml
  format: yaml
  label: Shor Contracts API
  slug: shor-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-contracts-api-openapi.yml
- filename: shor-countries-api-openapi.yml
  format: yaml
  label: Shor Countries API
  slug: shor-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-countries-api-openapi.yml
- filename: shor-country-api-openapi.yml
  format: yaml
  label: Shor Country API
  slug: shor-country-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-country-api-openapi.yml
- filename: shor-coverage-api-openapi.yml
  format: yaml
  label: Shor Coverage API
  slug: shor-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-coverage-api-openapi.yml
- filename: shor-entities-api-openapi.yml
  format: yaml
  label: Shor Entities API
  slug: shor-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-entities-api-openapi.yml
- filename: shor-estimates-api-openapi.yml
  format: yaml
  label: Shor Estimates API
  slug: shor-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-estimates-api-openapi.yml
- filename: shor-exchange-rate-api-openapi.yml
  format: yaml
  label: Shor Exchange Rate API
  slug: shor-exchange-rate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-exchange-rate-api-openapi.yml
- filename: shor-milestones-api-openapi.yml
  format: yaml
  label: Shor Milestones API
  slug: shor-milestones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-milestones-api-openapi.yml
- filename: shor-payment-requests-api-openapi.yml
  format: yaml
  label: Shor Payment Requests API
  slug: shor-payment-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-payment-requests-api-openapi.yml
- filename: shor-payments-api-openapi.yml
  format: yaml
  label: Shor Payments API
  slug: shor-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-payments-api-openapi.yml
- filename: shor-search-api-openapi.yml
  format: yaml
  label: Shor Search API
  slug: shor-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-search-api-openapi.yml
- filename: shor-talent-api-openapi.yml
  format: yaml
  label: Shor Talent API
  slug: shor-talent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-talent-api-openapi.yml
- filename: shor-tax-forms-api-openapi.yml
  format: yaml
  label: Shor Tax Forms API
  slug: shor-tax-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-tax-forms-api-openapi.yml
- filename: shor-timesheets-api-openapi.yml
  format: yaml
  label: Shor Timesheets API
  slug: shor-timesheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-timesheets-api-openapi.yml
- filename: shor-transactions-api-openapi.yml
  format: yaml
  label: Shor Transactions API
  slug: shor-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-transactions-api-openapi.yml
- filename: shor-upcoming-payments-api-openapi.yml
  format: yaml
  label: Shor Upcoming Payments API
  slug: shor-upcoming-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-upcoming-payments-api-openapi.yml
- filename: shor-workers-api-openapi.yml
  format: yaml
  label: Shor Workers API
  slug: shor-workers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shor/openapi/shor-workers-api-openapi.yml
consequence_counts:
  physical: 16
  read: 43
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Shor Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /attachments/{id}/remove
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /contracts/create-and-send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /contracts/{id}/duplicate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /contracts/{id}/payments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /milestones/{id}/approve
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment-requests/{id}/approve
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment-requests/{id}/deny
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/{id}/attachment-uploads
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/{id}/attachments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/{id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/{id}/notes
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/{id}/pay-partial-early
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/{id}/process
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/{id}/retry
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /timesheets
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /timesheets/{id}/approve
operation_count: 76
overview: 'Shor exposes 76 API operations that an AI agent could call, of which 33 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 43 read, 17 write, and 16 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Shor
provider_slug: shor
slug: shor-agentic-access
source_filename: shor-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/shor-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 76\n  by_action_class:\n    connected: 43\n    acting: 33\n  by_consequence:\n    read: 43\n    physical: 16\n    write: 17\n  human_in_the_loop_required: 0\noperations:\n- path: /coverage\n  method: get\n  operationId: getCoverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contracts/create-and-send\n  method: post\n  operationId: createAndSendContract\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange:\
  \ true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contracts/{id}/documents\n  method: get\n  operationId: getContractDocuments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contracts\n  method: post\n  operationId: createContractDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contracts\n  method: get\n  operationId: listContracts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /business\n  method: get\n  operationId:\
  \ getBusiness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contracts/{id}\n  method: get\n  operationId: getContract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contracts/{id}/change-requests\n  method: get\n  operationId: listContractChangeRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contracts/{id}/change-requests\n  method: post\n  operationId: submitContractChangeRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n-\
  \ path: /contracts/{id}/change-requests/{requestId}/resubmit\n  method: post\n  operationId: resubmitContractChangeRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contracts/{id}/change-requests/{requestId}/cancel\n  method: post\n  operationId: cancelContractChangeRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /timesheets\n  method: get\n  operationId: listTimesheets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /timesheets\n  method: post\n  operationId: createTimesheet\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /timesheets/{id}\n  method: get\n  operationId: getTimesheet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contracts/{id}/timesheet-period\n  method: get\n  operationId: getTimesheetPeriod\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /timesheets/{id}/approve\n  method: post\n  operationId: approveTimesheet\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /timesheets/{id}/reject\n  method: post\n  operationId: rejectTimesheet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contracts/{id}/milestones\n  method: get\n  operationId: listMilestones\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contracts/{id}/milestones\n  method: post\n  operationId: addDraftMilestone\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /milestones/{id}\n  method: get\n  operationId: getMilestone\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /milestones/{id}/approve\n  method: post\n  operationId: approveMilestone\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /milestones/{id}/reject\n  method: post\n  operationId: rejectMilestone\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n \
  \   subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments\n  method: get\n  operationId: listPayments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/{id}\n  method: get\n  operationId: getPayment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /balances\n  method: get\n  operationId: getBalances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/{id}/attachment-uploads\n  method: post\n  operationId: createPaymentAttachmentUpload\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/{id}/attachments\n  method: post\n  operationId: attachPaymentDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/{id}/attachments\n  method: get\n  operationId: listPaymentAttachments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tax-forms/1099\n  method: get\n  operationId: getForm1099Summary\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /estimates/take-home\n  method: post\n  operationId: getSalaryEstimate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /estimates/payment\n  method: post\n  operationId: getPaymentFundingEstimate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /estimates/salary-overlap\n  method: post\n  operationId: checkSalaryOverlap\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contracts/{id}/billing-readiness\n\
  \  method: get\n  operationId: getContractBillingReadiness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contracts/{id}/catch-up-payments\n  method: get\n  operationId: getCatchUpPayments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contracts/{id}/offboarding-options\n  method: get\n  operationId: getOffboardingOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workers\n  method: get\n  operationId: listWorkers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workers/{id}\n  method: get\n  operationId: getWorker\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: post\n  operationId: searchShor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /attention-items\n  method: get\n  operationId: getEmployerAttentionItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /talent\n  method: get\n  operationId: getTalentOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /upcoming-payments\n  method: get\n  operationId: listUpcomingPayments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transactions\n  method:\
  \ get\n  operationId: listTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transactions/{id}\n  method: get\n  operationId: getTransaction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment-requests\n  method: get\n  operationId: listPaymentRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment-requests/{id}\n  method: get\n  operationId: getPaymentRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment-requests/{id}/attachments\n  method: get\n  operationId: listRequestAttachments\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /attachments/{id}\n  method: get\n  operationId: getAttachment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contracts/{id}/invoices\n  method: get\n  operationId: listInvoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/{id}/invoice\n  method: get\n  operationId: getPaymentInvoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contracts/{id}/review\n  method: get\n  operationId: getContractReview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /payments/{id}/review\n  method: get\n  operationId: getPaymentReview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contracts/{id}/amendments\n  method: get\n  operationId: listAmendments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contracts/{id}/amendments\n  method: post\n  operationId: createAmendment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contracts/{id}/offboardings\n  method: get\n  operationId: listOffboardings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /entities\n  method: get\n  operationId: listBusinessEntities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /countries\n  method: get\n  operationId: listCountries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /country\n  method: get\n  operationId: getCountry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchange-rate\n  method: get\n  operationId: getExchangeRate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contracts/{id}/payments\n  method: post\n  operationId: createPayment\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/{id}/pay-partial-early\n  method: post\n  operationId: payPartialEarly\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/{id}/process\n  method: post\n  operationId: processPayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n  \
  \  escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/{id}/retry\n  method: post\n  operationId: retryPayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/{id}/cancel\n  method: post\n  operationId: cancelPayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/{id}/notes\n  method: post\n  operationId:\
  \ updatePaymentNotes\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment-requests/{id}/approve\n  method: post\n  operationId: approvePaymentRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment-requests/{id}/deny\n  method: post\n  operationId: denyPaymentRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n  \
  \    max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contracts/{id}/job-info\n  method: post\n  operationId: updateEmployeeJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contracts/{id}/amendments/update\n  method: post\n  operationId: updateAmendment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contracts/{id}/amendments/cancel\n  method: post\n  operationId:\
  \ cancelAmendment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contracts/{id}/offboarding/start\n  method: post\n  operationId: startOffboarding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contracts/{id}/offboarding/cancel\n  method: post\n  operationId: cancelOffboarding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n    \
  \  - high-value\n    audit: required\n- path: /contracts/{id}/offboarding/reschedule\n  method: post\n  operationId: rescheduleOffboarding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contracts/{id}/duplicate\n  method: post\n  operationId: duplicateContract\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contracts/{id}/edit-draft\n  method: post\n  operationId: editContractDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /contracts/{id}/delete-draft\n  method: post\n  operationId: deleteContractDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /attachments/{id}/remove\n  method: post\n  operationId: removePaymentAttachment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/shor/agentic-access/shor-agentic-access.yml
summary_line: 76 operations · 33 acting
tags:
- Company
- Payroll
- Employer of Record
- Contractors
- Global Hiring
- Payments
- Human Resources
- MCP
---
