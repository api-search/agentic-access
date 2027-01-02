---
acting_count: 22
action_class_counts:
  acting: 22
  connected: 7
api_specs:
- filename: butn-authentication-api-openapi.yml
  format: yaml
  label: Butn Authentication API
  slug: butn-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-authentication-api-openapi.yml
- filename: butn-bank-feed-api-openapi.yml
  format: yaml
  label: Butn Bank Feed API
  slug: butn-bank-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-bank-feed-api-openapi.yml
- filename: butn-debtor-history-summary-api-openapi.yml
  format: yaml
  label: Butn Debtor History Summary API
  slug: butn-debtor-history-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-debtor-history-summary-api-openapi.yml
- filename: butn-end-user-status-callback-webhook-api-openapi.yml
  format: yaml
  label: Butn End User Status - Callback/Webhook API
  slug: butn-end-user-status-callback-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-end-user-status-callback-webhook-api-openapi.yml
- filename: butn-end-user-status-get-api-openapi.yml
  format: yaml
  label: Butn End User Status (GET) API
  slug: butn-end-user-status-get-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-end-user-status-get-api-openapi.yml
- filename: butn-end-user-status-post-api-openapi.yml
  format: yaml
  label: Butn End User Status (POST) API
  slug: butn-end-user-status-post-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-end-user-status-post-api-openapi.yml
- filename: butn-payment-schedule-api-openapi.yml
  format: yaml
  label: Butn Payment Schedule API
  slug: butn-payment-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-payment-schedule-api-openapi.yml
- filename: butn-register-and-transact-api-openapi.yml
  format: yaml
  label: Butn Register and Transact API
  slug: butn-register-and-transact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-register-and-transact-api-openapi.yml
- filename: butn-register-api-openapi.yml
  format: yaml
  label: Butn Register API
  slug: butn-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-register-api-openapi.yml
- filename: butn-transaction-api-openapi.yml
  format: yaml
  label: Butn Transaction API
  slug: butn-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-transaction-api-openapi.yml
- filename: butn-transaction-reconciled-api-openapi.yml
  format: yaml
  label: Butn Transaction Reconciled API
  slug: butn-transaction-reconciled-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-transaction-reconciled-api-openapi.yml
- filename: butn-transaction-status-api-openapi.yml
  format: yaml
  label: Butn Transaction Status API
  slug: butn-transaction-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-transaction-status-api-openapi.yml
- filename: butn-transaction-status-callback-webhook-api-openapi.yml
  format: yaml
  label: Butn Transaction Status - Callback/Webhook API
  slug: butn-transaction-status-callback-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-transaction-status-callback-webhook-api-openapi.yml
- filename: butn-user-inactive-api-openapi.yml
  format: yaml
  label: Butn User Inactive API
  slug: butn-user-inactive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/butn/openapi/butn-user-inactive-api-openapi.yml
consequence_counts:
  physical: 2
  read: 7
  write: 20
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Butn Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /services/apexrest/v1/bank/feed
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /services/apexrest/v4/borrower/debtorHistory
operation_count: 29
overview: 'Butn exposes 29 API operations that an AI agent could call, of which 22 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read, 20 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Butn
provider_slug: butn
slug: butn-agentic-access
source_filename: butn-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: generated\nsource: openapi/butn-api-documentation-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 29\n  by_action_class:\n    acting: 22\n    connected: 7\n  by_consequence:\n    write: 20\n    physical: 2\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /<end-user-status-uri-provided-by-aggregator>\n  method: post\n  operationId: endUserStatusCallback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /<transaction-status-uri-provided-by-aggregator>\n\
  \  method: post\n  operationId: transactionStatusCallback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /services/apexrest/v1/bank/feed\n  method: post\n  operationId: bankFeedv1\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /services/apexrest/v1/borrower/registerTransact\n  method: post\n  operationId: registerTransactv1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /services/apexrest/v1/factor/schedule/\n  method: get\n  operationId: transactionSchedulev1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /services/apexrest/v1/userInactive\n  method: post\n  operationId: userInactivev1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /services/apexrest/v2/borrower/register\n  method: post\n  operationId: registerv2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /services/apexrest/v2/borrower/registerTransact\n  method: post\n  operationId: registerTransactv2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /services/apexrest/v2/borrower/status/\n  method: get\n  operationId: borrowerStatusv2g\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /services/apexrest/v2/borrower/status/\n  method: post\n  operationId: borrowerStatusv2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /services/apexrest/v2/factor/schedule/\n  method: get\n  operationId: transactionSchedulev2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /services/apexrest/v2/factor/transaction/status/\n  method: get\n  operationId: transactionStatusv2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /services/apexrest/v2/factor/transaction/transactionReconciled/\n  method: post\n  operationId: transactionReconciledv2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /services/apexrest/v2/userInactive\n  method: post\n  operationId: userInactivev2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /services/apexrest/v3/borrower/register\n  method: post\n  operationId: registerv3\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /services/apexrest/v3/borrower/registerTransact\n  method: post\n  operationId: registerTransactv3\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /services/apexrest/v3/borrower/status/\n  method: get\n  operationId: borrowerStatusv3g\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /services/apexrest/v3/borrower/status/\n  method: post\n  operationId: borrowerStatusv3\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /services/apexrest/v3/factor/schedule/\n  method: get\n  operationId: transactionSchedulev3\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /services/apexrest/v3/factor/transaction\n  method: post\n  operationId: transactionv3\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /services/apexrest/v3/factor/transaction/transactionReconciled/\n  method: post\n  operationId: transactionReconciledv3\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /services/apexrest/v4/borrower/debtorHistory\n  method: post\n  operationId: debtorHistorySummaryv1\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /services/apexrest/v4/borrower/register\n  method: post\n  operationId: registerv4\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /services/apexrest/v4/factor/transaction\n  method: post\n  operationId: transactionv4\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /services/apexrest/v4/factor/transaction/status/\n\
  \  method: get\n  operationId: transactionStatusv4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /services/apexrest/v5/borrower/register\n  method: post\n  operationId: registerv5\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /services/apexrest/v5/factor/transaction\n  method: post\n  operationId: transactionv5\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /services/apexrest/v6/factor/transaction\n  method:\
  \ post\n  operationId: transactionv6\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /services/oauth2/token\n  method: post\n  operationId: /services/oauth2/token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/butn/agentic-access/butn-agentic-access.yml
summary_line: 29 operations · 22 acting
tags:
- Payments
- Australia
- Embedded Finance
- Invoice Finance
- Accounts Receivable
- Accounts Payable
- B2B BNPL
- Business Lending
- Cash Flow
- Working Capital
---
