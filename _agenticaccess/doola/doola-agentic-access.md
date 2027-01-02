---
acting_count: 19
action_class_counts:
  acting: 19
  connected: 24
api_specs:
- filename: doola-annual-report-filing-api-openapi.yml
  format: yaml
  label: Doola Annual Report Filing API
  slug: doola-annual-report-filing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doola/openapi/doola-annual-report-filing-api-openapi.yml
- filename: doola-companies-api-openapi.yml
  format: yaml
  label: Doola Companies API
  slug: doola-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doola/openapi/doola-companies-api-openapi.yml
- filename: doola-compliance-api-openapi.yml
  format: yaml
  label: Doola Compliance API
  slug: doola-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doola/openapi/doola-compliance-api-openapi.yml
- filename: doola-customer-sessions-api-openapi.yml
  format: yaml
  label: Doola Customer sessions API
  slug: doola-customer-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doola/openapi/doola-customer-sessions-api-openapi.yml
- filename: doola-customers-api-openapi.yml
  format: yaml
  label: Doola Customers API
  slug: doola-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doola/openapi/doola-customers-api-openapi.yml
- filename: doola-documents-api-openapi.yml
  format: yaml
  label: Doola Documents API
  slug: doola-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doola/openapi/doola-documents-api-openapi.yml
- filename: doola-itin-api-openapi.yml
  format: yaml
  label: Doola ITIN API
  slug: doola-itin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doola/openapi/doola-itin-api-openapi.yml
- filename: doola-playground-sandbox-only-api-openapi.yml
  format: yaml
  label: Doola Playground (sandbox only) API
  slug: doola-playground-sandbox-only-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doola/openapi/doola-playground-sandbox-only-api-openapi.yml
- filename: doola-reference-data-api-openapi.yml
  format: yaml
  label: Doola Reference data API
  slug: doola-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doola/openapi/doola-reference-data-api-openapi.yml
- filename: doola-required-actions-api-openapi.yml
  format: yaml
  label: Doola Required Actions API
  slug: doola-required-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doola/openapi/doola-required-actions-api-openapi.yml
- filename: doola-sdk-api-openapi.yml
  format: yaml
  label: Doola SDK API
  slug: doola-sdk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doola/openapi/doola-sdk-api-openapi.yml
- filename: doola-signatures-api-openapi.yml
  format: yaml
  label: Doola Signatures API
  slug: doola-signatures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doola/openapi/doola-signatures-api-openapi.yml
- filename: doola-tax-filing-api-openapi.yml
  format: yaml
  label: Doola Tax Filing API
  slug: doola-tax-filing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doola/openapi/doola-tax-filing-api-openapi.yml
consequence_counts:
  physical: 1
  read: 24
  write: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Doola Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/partner/companies/{companyId}/payment-confirmed
operation_count: 43
overview: 'Doola exposes 43 API operations that an AI agent could call, of which 19 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read, 18 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Doola
provider_slug: doola
slug: doola-agentic-access
source_filename: doola-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: generated\nsource: openapi/doola-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 43\n  by_action_class:\n    acting: 19\n    connected: 24\n  by_consequence:\n    write: 18\n    read: 24\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/partner/playground/companies/{companyId}/itin/{itinSubmissionId}/stage\n  method: post\n  operationId: moveItinStage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/playground/companies/{companyId}/formation/complete\n\
  \  method: post\n  operationId: completeFormation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/playground/companies/{companyId}/eincreation/complete\n  method: post\n  operationId: completeEinCreation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/customers\n  method: get\n  operationId: listCustomers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/customers\n  method: post\n\
  \  operationId: createCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/customer-sessions\n  method: post\n  operationId: createSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/companies\n  method: get\n  operationId: listCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/companies\n  method: post\n  operationId: createCompany\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/companies/{doolaCompanyId}/documents\n  method: get\n  operationId: listDocuments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/companies/{doolaCompanyId}/documents\n  method: post\n  operationId: uploadDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/companies/{doolaCompanyId}/compliance/itin\n  method: post\n  operationId: createItinRequest\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/companies/{doolaCompanyId}/compliance/itin/{itinSubmissionId}/submit\n  method: post\n  operationId: submitItinRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/companies/{doolaCompanyId}/compliance/itin/{itinSubmissionId}/signed-documents\n  method: post\n  operationId: uploadItinSignedDocuments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/companies/{doolaCompanyId}/compliance/itin/{itinSubmissionId}/passport\n  method: post\n  operationId: uploadItinPassport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/companies/{companyId}/tax/confirm\n  method: post\n  operationId: confirmTaxYear\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/companies/{companyId}/signatures\n  method: post\n  operationId: createSignatureSession\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/companies/{companyId}/services\n  method: post\n  operationId: addServices\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/companies/{companyId}/required-actions/{requiredActionId}/resolution\n  method: post\n  operationId: submitRequiredActionResolution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/companies/{companyId}/payment-confirmed\n  method: post\n  operationId: confirmPayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/companies/{companyId}/compliance/annual-reports\n  method: get\n  operationId: listAnnualReports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/companies/{companyId}/compliance/annual-reports\n  method: post\n  operationId: submitAnnualReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/companies/{companyId}/compliance/annual-reports/{annualReportId}/confirm\n  method: post\n  operationId: confirm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/companies/import\n  method: post\n  operationId: importCompany\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/sdk/keys\n  method: get\n  operationId:\
  \ getPublishableKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/required-actions\n  method: get\n  operationId: listOpenRequiredActions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/references/states\n  method: get\n  operationId: states\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/references/state-fees\n  method: get\n  operationId: stateFees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/references/naics-codes\n  method: get\n  operationId: naicsCodes\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/references/countries\n  method: get\n  operationId: countries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/customers/{customerId}\n  method: get\n  operationId: getCustomerById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/companies/{doolaCompanyId}/documents/{documentId}\n  method: get\n  operationId: getDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/companies/{doolaCompanyId}/compliance/itin/{itinSubmissionId}\n  method: get\n  operationId: getItinRequest\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/companies/{doolaCompanyId}/compliance/itin/price\n  method: get\n  operationId: getItinPrice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/companies/{doolaCompanyId}/compliance/itin/eligibility\n  method: get\n  operationId: getItinEligibility\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/companies/{companyId}\n  method: get\n  operationId: getCompanyById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/companies/{companyId}/tax-filings/years\n  method: get\n  operationId: listTaxFilingYears\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/companies/{companyId}/tax-filings/years/{taxYear}\n  method: get\n  operationId: getTaxFilingYear\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/companies/{companyId}/required-actions\n  method: get\n  operationId: listRequiredActions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/companies/{companyId}/required-actions/{requiredActionId}\n  method: get\n  operationId: getRequiredAction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/companies/{companyId}/compliance/calendar\n  method: get\n  operationId: getComplianceCalendar\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/companies/{companyId}/compliance/annual-reports/{annualReportId}\n  method: get\n  operationId: getAnnualReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/companies/{companyId}/compliance/annual-reports/state-fees\n  method: get\n  operationId: getStateFees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/companies/{companyId}/compliance/annual-reports/requirements\n  method: get\n  operationId: getRequirements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/doola/agentic-access/doola-agentic-access.yml
summary_line: 43 operations · 19 acting
tags:
- Formation
- Tax
- Bookkeeping
- Analytics
- AI Co‑founder
- Compliance
- Business Services
- US Business
---
