---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 29
api_specs:
- filename: tarabut-access-token-api-openapi.yml
  format: yaml
  label: Tarabut Access Token API
  slug: tarabut-access-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tarabut/openapi/tarabut-access-token-api-openapi.yml
- filename: tarabut-balance-insights-api-openapi.yml
  format: yaml
  label: Tarabut Balance Insights API
  slug: tarabut-balance-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tarabut/openapi/tarabut-balance-insights-api-openapi.yml
- filename: tarabut-categorisation-api-openapi.yml
  format: yaml
  label: Tarabut Categorisation API
  slug: tarabut-categorisation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tarabut/openapi/tarabut-categorisation-api-openapi.yml
- filename: tarabut-connect-api-openapi.yml
  format: yaml
  label: Tarabut Connect API
  slug: tarabut-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tarabut/openapi/tarabut-connect-api-openapi.yml
- filename: tarabut-default-api-openapi.yml
  format: yaml
  label: Tarabut Default API
  slug: tarabut-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tarabut/openapi/tarabut-default-api-openapi.yml
- filename: tarabut-income-insights-api-openapi.yml
  format: yaml
  label: Tarabut Income Insights API
  slug: tarabut-income-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tarabut/openapi/tarabut-income-insights-api-openapi.yml
- filename: tarabut-risk-api-openapi.yml
  format: yaml
  label: Tarabut Risk API
  slug: tarabut-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tarabut/openapi/tarabut-risk-api-openapi.yml
- filename: tarabut-salary-check-api-openapi.yml
  format: yaml
  label: Tarabut Salary Check API
  slug: tarabut-salary-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tarabut/openapi/tarabut-salary-check-api-openapi.yml
- filename: tarabut-spending-insights-api-openapi.yml
  format: yaml
  label: Tarabut Spending Insights API
  slug: tarabut-spending-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tarabut/openapi/tarabut-spending-insights-api-openapi.yml
- filename: tarabut-transaction-insights-api-openapi.yml
  format: yaml
  label: Tarabut Transaction Insights API
  slug: tarabut-transaction-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tarabut/openapi/tarabut-transaction-insights-api-openapi.yml
- filename: tarabut-verification-api-openapi.yml
  format: yaml
  label: Tarabut Verification API
  slug: tarabut-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tarabut/openapi/tarabut-verification-api-openapi.yml
consequence_counts:
  read: 29
  safety-critical: 1
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Tarabut Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /consentInformation/v1/consents/{consentId}
operation_count: 37
overview: 'Tarabut exposes 37 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 29 read, 7 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tarabut
provider_slug: tarabut
slug: tarabut-agentic-access
source_filename: tarabut-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: generated\nsource: openapi/tarabut-account-verification-api-openapi.yml, openapi/tarabut-balance-insights-api-openapi.yml,\n  openapi/tarabut-categorisation-api-openapi.yml, openapi/tarabut-connect-api-openapi.yml, openapi/tarabut-connect-revoke-consent-api-openapi.yml,\n  openapi/tarabut-income-insights-api-openapi.yml, openapi/tarabut-oath-token-api-openapi.yml,\n  openapi/tarabut-risk-api-openapi.yml, openapi/tarabut-salary-check-api-openapi.yml, openapi/tarabut-saudi-arabia-api-openapi.yml,\n  openapi/tarabut-spending-insights-api-openapi.yml, openapi/tarabut-transaction-insight-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 37\n  by_action_class:\n    acting: 8\n    connected: 29\n  by_consequence:\n\
  \    write: 7\n    read: 29\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /accountVerification/v1/matchIdentifier\n  method: post\n  operationId: postIbanMatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accountverification/v1/verify\n  method: post\n  operationId: postAccountVerification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /insights/v1/balance-history/{accountId}\n  method: get\n  operationId: getBalanceHistory\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /insights/v1/balance-insights\n  method: get\n  operationId: getBalanceInsights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /insights/v2/balance-history\n  method: get\n  operationId: getBalanceHistoryV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ingest/v1/categorise-transactions\n  method: post\n  operationId: categoriseTransactions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accountInformation/v1/intent\n  method: post\n  operationId: createIntent\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accountInformation/v1/intent/{intentId}\n  method: get\n  operationId: getIntent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accountInformation/v2/accounts\n  method: get\n  operationId: getAccountsV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accountInformation/v2/accounts/{accountId}\n  method: get\n  operationId: getAccountDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /accountInformation/v2/accounts/{accountId}/balances\n  method: get\n  operationId: getAccountBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accountInformation/v2/accounts/{accountId}/balances/refresh\n  method: get\n  operationId: refreshAccountBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accountInformation/v2/accounts/{accountId}/beneficiaries\n  method: get\n  operationId: getBeneficiaries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accountInformation/v2/accounts/{accountId}/beneficiaries/refresh\n  method: get\n  operationId: getBeneficiariesRefresh\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /accountInformation/v2/accounts/{accountId}/direct-debits\n  method: get\n  operationId: getDirectDebits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accountInformation/v2/accounts/{accountId}/parties\n  method: get\n  operationId: getParties\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accountInformation/v2/accounts/{accountId}/rawtransactions\n  method: get\n  operationId: getRawTransactionsV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accountInformation/v2/accounts/{accountId}/rawtransactions/refresh\n  method: get\n  operationId: getRawTransactionsV2Refresh\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accountInformation/v2/accounts/{accountId}/scheduled-payments\n  method: get\n  operationId: getScheduledPayments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accountInformation/v2/accounts/{accountId}/standing-orders\n  method: get\n  operationId: getStandingOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accountInformation/v2/accounts/{accountId}/transactions\n  method: get\n  operationId: getTransactionsV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /consentInformation/v1/consents\n  method: get\n  operationId: getAllConsents\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /consentInformation/v1/consents/{consentId}\n  method: get\n  operationId: getConsentsDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /consentInformation/v1/dashboard\n  method: post\n  operationId: createConsentDashboard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /consentInformation/v1/consents/{consentId}\n  method: delete\n  operationId: revokeConsent\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /insights/v1/income\n  method: get\n  operationId: getIncomeInsights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /insights/v1/income/details\n  method: get\n  operationId: getIncomeInsightsDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /insights/v1/income/salary\n  method: get\n  operationId: getIncomeInsightsSalary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /token\n  method: post\n  operationId: createAccessTokenV2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /insights/v1/risk-flags/{accountId}\n  method: get\n  operationId: getRiskFlags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ingest/v1/salary\n  method: post\n  operationId: postSalary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /insights/v1/salary\n  method: get\n  operationId: getSalary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/providers\n  method: get\n  operationId: getProviders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /insights/v1/merchant-summaries\n  method: get\n  operationId: getMerchantSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /insights/v1/spending\n  method: get\n  operationId: getSpendingInsights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /insights/v1/transaction-insights\n  method: get\n  operationId: getTransactionInsights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /insights/v1/transaction-insights/details\n  method: get\n  operationId:\
  \ getTransactionsInsightDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tarabut/agentic-access/tarabut-agentic-access.yml
summary_line: 37 operations · 8 acting · 1 human-in-the-loop
tags:
- Company
---
