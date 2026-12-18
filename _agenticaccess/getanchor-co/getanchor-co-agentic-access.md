---
acting_count: 31
action_class_counts:
  acting: 31
  connected: 45
api_specs:
- filename: getanchor-co-accounts-api-openapi.yml
  format: yaml
  label: Anchor Accounts API
  slug: getanchor-co-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getanchor-co/openapi/getanchor-co-accounts-api-openapi.yml
- filename: getanchor-co-banks-api-openapi.yml
  format: yaml
  label: Anchor Banks API
  slug: getanchor-co-banks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getanchor-co/openapi/getanchor-co-banks-api-openapi.yml
- filename: getanchor-co-bills-payment-api-openapi.yml
  format: yaml
  label: Anchor Bills Payment API
  slug: getanchor-co-bills-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getanchor-co/openapi/getanchor-co-bills-payment-api-openapi.yml
- filename: getanchor-co-counterparty-api-openapi.yml
  format: yaml
  label: Anchor Counter Party API
  slug: getanchor-co-counterparty-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getanchor-co/openapi/getanchor-co-counterparty-api-openapi.yml
- filename: getanchor-co-customers-api-openapi.yml
  format: yaml
  label: Anchor Customers API
  slug: getanchor-co-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getanchor-co/openapi/getanchor-co-customers-api-openapi.yml
- filename: getanchor-co-events-api-openapi.yml
  format: yaml
  label: Anchor Events API
  slug: getanchor-co-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getanchor-co/openapi/getanchor-co-events-api-openapi.yml
- filename: getanchor-co-fees-api-openapi.yml
  format: yaml
  label: Anchor Fees API
  slug: getanchor-co-fees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getanchor-co/openapi/getanchor-co-fees-api-openapi.yml
- filename: getanchor-co-individual-customers-api-openapi.yml
  format: yaml
  label: Anchor Individual Customers API
  slug: getanchor-co-individual-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getanchor-co/openapi/getanchor-co-individual-customers-api-openapi.yml
- filename: getanchor-co-payment-api-openapi.yml
  format: yaml
  label: Anchor Payment API
  slug: getanchor-co-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getanchor-co/openapi/getanchor-co-payment-api-openapi.yml
- filename: getanchor-co-reports-api-openapi.yml
  format: yaml
  label: Anchor Reports API
  slug: getanchor-co-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getanchor-co/openapi/getanchor-co-reports-api-openapi.yml
- filename: getanchor-co-statements-api-openapi.yml
  format: yaml
  label: Anchor Statements API
  slug: getanchor-co-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getanchor-co/openapi/getanchor-co-statements-api-openapi.yml
- filename: getanchor-co-transactions-api-openapi.yml
  format: yaml
  label: Anchor Transactions API
  slug: getanchor-co-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getanchor-co/openapi/getanchor-co-transactions-api-openapi.yml
- filename: getanchor-co-transfers-api-openapi.yml
  format: yaml
  label: Anchor Transfers API
  slug: getanchor-co-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getanchor-co/openapi/getanchor-co-transfers-api-openapi.yml
- filename: getanchor-co-webhooks-api-openapi.yml
  format: yaml
  label: Anchor Webhooks API
  slug: getanchor-co-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getanchor-co/openapi/getanchor-co-webhooks-api-openapi.yml
- filename: getanchor-co-sub-account-api-openapi.yml
  format: yaml
  label: Anchor Sub Account API
  slug: getanchor-co-sub-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getanchor-co/openapi/getanchor-co-sub-account-api-openapi.yml
consequence_counts:
  physical: 7
  read: 45
  write: 24
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Anchor Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /api/v1/accounts/{accountId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/bills
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/fee/custom-fee
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/payments/verify-account/bulk
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/transfers
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/transfers/bulk
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/webhooks/verify/{webhookId}
operation_count: 76
overview: 'Anchor exposes 76 API operations that an AI agent could call, of which 31 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 45 read, 24 write, and 7 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Anchor
provider_slug: getanchor-co
slug: getanchor-co-agentic-access
source_filename: getanchor-co-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/getanchor-co-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 76\n  by_action_class:\n    acting: 31\n    connected: 45\n  by_consequence:\n    write: 24\n    read: 45\n    physical: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/accounts\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - Account.Write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/accounts\n  method: get\n  operationId: fetchAccounts\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Account.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/balance/{accountId}\n  method: get\n  operationId: getAccountBalance_1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Account.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/root-accounts\n  method: get\n  operationId: getRootAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Account.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/unfreeze\n  method: post\n  operationId: unfreezeAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - Account.Write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/accounts/{accountId}\n  method: patch\n  operationId: updateBankAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - Account.Write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/accounts/{accountId}\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Account.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{accountId}/freeze\n  method: post\n  operationId: freezeAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n\
  \    - Account.Write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/banks\n  method: get\n  operationId: fetchBanks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/bills\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - BillPayment.Read\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/bills\n  method: get\n  operationId: List Bill Payments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n\
  \    - BillPayment.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/bills/billers\n  method: get\n  operationId: List Billers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - BillPayment.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/bills/billers/{billerId}/products\n  method: get\n  operationId: List Biller Products\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - BillPayment.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/bills/customer-validation/{productSlug}/{customerId}\n  method: get\n  operationId: Enquiry customer name\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - BillPayment.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/bills/{billPaymentId}\n  method: get\n  operationId: Get Bill\
  \ Payment transaction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - BillPayment.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/counterparties\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - CounterParty.Write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/counterparties\n  method: get\n  operationId: fetchCounterParties\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - CounterParty.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/counterparties/bulk\n  method: post\n  operationId: createBulkCounterParty\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n  \
  \  subject: required\n    scope:\n    - CounterParty.Write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/counterparties/{counterPartyId}\n  method: patch\n  operationId: updateCounterparty\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - CounterParty.Write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/counterparties/{counterPartyId}\n  method: get\n  operationId: getCounterParty\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - CounterParty.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/counterparties/{counterPartyId}\n  method: delete\n\
  \  operationId: Delete Counterparty\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - CounterParty.Write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/customers\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - Customer.Write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/customers\n  method: get\n  operationId: List all Customer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Customer.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/customers/search\n  method:\
  \ get\n  operationId: Search customers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Customer.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/customers/update/{customerId}\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - Customer.Write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/customers/{customerId}\n  method: get\n  operationId: Fetch customer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Customer.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/customers/{customerId}\n  method: delete\n  operationId: Delete Customer\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    scope:\n    - Customer.Write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/customers/{customerId}/officers-requirement\n  method: get\n  operationId: Officers Requirement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Customer.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/customers/{customerId}/verification/business\n  method: post\n  operationId: Kyc Validation_1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - Customer.Write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/customers/{customerId}/verification/individual\n\
  \  method: post\n  operationId: Kyc Validation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - Customer.Write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/documents/download-document/{customerId}/{documentId}\n  method: get\n  operationId: Download Document\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Document.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/documents/upload-document/{customerId}/{documentId}\n  method: post\n  operationId: Upload Document\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - Document.Write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/documents/{customerId}\n  method: get\n  operationId: Fetch all documents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Document.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/documents/{customerId}/{documentId}\n  method: get\n  operationId: Fetch Document\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Document.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/events\n  method: get\n  operationId: List Events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Event.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/events/event-types\n  method: get\n  operationId: Event Types\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    scope:\n    - Event.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/events/{eventId}\n  method: get\n  operationId: Fetch Event\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Event.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/fee/charged-by-organization\n  method: get\n  operationId: getCustomerFees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Fee.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/fee/charged-by-organization/{feeId}\n  method: get\n  operationId: getCustomerFee\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Fee.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/fee/custom-fee\n  method: post\n  operationId: startCustomerFee\n \
  \ x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - Fee.Write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/fee/reverse/{feeId}\n  method: post\n  operationId: reverseFee\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - Fee.Read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/individuals/{customerId}/next-of-kin\n  method: post\n  operationId: Create Next Of Kin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - Customer.Write\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/individuals/{customerId}/next-of-kin\n  method: get\n  operationId: List Next Of Kin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Customer.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/individuals/{customerId}/next-of-kin/{nextOfKinId}\n  method: patch\n  operationId: Update Next Of Kin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - Customer.Write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/individuals/{customerId}/next-of-kin/{nextOfKinId}\n  method: get\n  operationId: Fetch Next Of Kin\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Customer.Write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/individuals/{customerId}/next-of-kin/{nextOfKinId}\n  method: delete\n  operationId: Delete Next Of Kin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - Customer.Write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/payments/verify-account/bulk\n  method: post\n  operationId: performBulkNameValidation\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/v1/payments/verify-account/{bankIdOrBankCode}/{accountNumber}\n  method: get\n  operationId: Fetch account details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports\n  method: get\n  operationId: List Reports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Report.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports\n  method: post\n  operationId: Create a Report\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - Report.Write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/reports/download/{reportId}\n  method: get\n  operationId:\
  \ Download a report document\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Document.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reports/{reportId}\n  method: get\n  operationId: Fetch a Report\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Report.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/statements\n  method: post\n  operationId: Generate Account Statement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - Statement.Write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/statements\n  method: get\n  operationId: List statements\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    scope:\n    - Statement.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/statements/download/{statementId}\n  method: get\n  operationId: Download a statement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Document.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/statements/{statementId}\n  method: get\n  operationId: Fetch a statement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Statement.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sub-accounts\n  method: post\n  operationId: Create a SubAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - SubAccount.Write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sub-accounts\n  method: get\n  operationId: List SubAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - SubAccount.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sub-accounts/balance/{subAccountId}\n  method: get\n  operationId: getAccountBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - SubAccount.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sub-accounts/transactions\n  method: get\n  operationId: List SubAccount Transactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Transaction.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sub-accounts/{subAccountId}\n  method: get\n  operationId: Fetch by SubAccount Id\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - SubAccount.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sub-accounts/{subAccountId}\n  method: patch\n  operationId: updateSubAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - SubAccount.Write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/transactions\n  method: get\n  operationId: List Transactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Transaction.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/transactions/{transactionId}\n  method: get\n  operationId: Fetch Transaction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    scope:\n    - Transaction.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/transfers\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - Transfer.Write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/transfers\n  method: get\n  operationId: List Transfers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Transfer.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/transfers/bulk\n  method: post\n  operationId: Bulk Transfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - Transfer.Write\n    audience: null\n\
  \    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/transfers/bulk/{bulkTransferId}\n  method: get\n  operationId: Get bulk transfer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Transfer.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/transfers/verify/{transferId}\n  method: get\n  operationId: Verify transfer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Transfer.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/transfers/{transferId}\n  method: get\n  operationId: Get transfer details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Transfer.Read\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks\n  method: post\n  operationId: Create a Webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - Webhook.Write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks\n  method: get\n  operationId: List Webhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Webhook.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/verify/{webhookId}\n  method: post\n  operationId: Verify a Webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - Webhook.Read\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{webhookId}\n  method: get\n  operationId: Fetch a Webhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - Webhook.Read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/{webhookId}\n  method: delete\n  operationId: Delete Webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - Webhook.Write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/{webhookId}\n  method: patch\n  operationId: Update a Webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - Webhook.Write\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/getanchor-co/agentic-access/getanchor-co-agentic-access.yml
summary_line: 76 operations · 31 acting
tags:
- Company
- Banking as a Service
- Embedded Finance
- Payments
- Card Issuing
- Virtual Accounts
- Lending
- KYC
- Fintech
- Nigeria
- Africa
---
