---
acting_count: 34
action_class_counts:
  acting: 34
  connected: 15
api_specs:
- filename: receeve-account-api-openapi.yml
  format: yaml
  label: Receeve Account API
  slug: receeve-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receeve/openapi/receeve-account-api-openapi.yml
- filename: receeve-accountmandate-api-openapi.yml
  format: yaml
  label: Receeve AccountMandate API
  slug: receeve-accountmandate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receeve/openapi/receeve-accountmandate-api-openapi.yml
- filename: receeve-claim-api-openapi.yml
  format: yaml
  label: Receeve Claim API
  slug: receeve-claim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receeve/openapi/receeve-claim-api-openapi.yml
- filename: receeve-customtriggers-api-openapi.yml
  format: yaml
  label: Receeve CustomTriggers API
  slug: receeve-customtriggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receeve/openapi/receeve-customtriggers-api-openapi.yml
- filename: receeve-debtor-api-openapi.yml
  format: yaml
  label: Receeve Debtor API
  slug: receeve-debtor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receeve/openapi/receeve-debtor-api-openapi.yml
- filename: receeve-event-api-openapi.yml
  format: yaml
  label: Receeve Event API
  slug: receeve-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receeve/openapi/receeve-event-api-openapi.yml
- filename: receeve-files-api-openapi.yml
  format: yaml
  label: Receeve Files API
  slug: receeve-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receeve/openapi/receeve-files-api-openapi.yml
- filename: receeve-finance-instalments-v2-api-openapi.yml
  format: yaml
  label: Receeve Finance Instalments V2 API
  slug: receeve-finance-instalments-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receeve/openapi/receeve-finance-instalments-v2-api-openapi.yml
- filename: receeve-finance-settlements-api-openapi.yml
  format: yaml
  label: Receeve Finance Settlements API
  slug: receeve-finance-settlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receeve/openapi/receeve-finance-settlements-api-openapi.yml
- filename: receeve-journey-api-openapi.yml
  format: yaml
  label: Receeve Journey API
  slug: receeve-journey-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receeve/openapi/receeve-journey-api-openapi.yml
- filename: receeve-message-api-openapi.yml
  format: yaml
  label: Receeve Message API
  slug: receeve-message-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receeve/openapi/receeve-message-api-openapi.yml
- filename: receeve-promisetopay-api-openapi.yml
  format: yaml
  label: Receeve PromiseToPay API
  slug: receeve-promisetopay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receeve/openapi/receeve-promisetopay-api-openapi.yml
- filename: receeve-security-api-openapi.yml
  format: yaml
  label: Receeve Security API
  slug: receeve-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receeve/openapi/receeve-security-api-openapi.yml
- filename: receeve-landing-page-api-openapi.yml
  format: yaml
  label: Receeve Landing Page API
  slug: receeve-landing-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receeve/openapi/receeve-landing-page-api-openapi.yml
consequence_counts:
  physical: 3
  read: 15
  safety-critical: 1
  write: 30
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Receeve Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/{clientId}/stop_journeys
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /finance/v1/{clientId}/withdraw_settlement
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/{clientId}/allocate_account_payment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/{clientId}/match_account_payment
operation_count: 49
overview: 'Receeve exposes 49 API operations that an AI agent could call, of which 34 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read, 30 write, 3 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Receeve
provider_slug: receeve
slug: receeve-agentic-access
source_filename: receeve-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/receeve-account-api-openapi.yml, openapi/receeve-accountmandate-api-openapi.yml,\n  openapi/receeve-claim-api-openapi.yml, openapi/receeve-customtriggers-api-openapi.yml, openapi/receeve-debtor-api-openapi.yml,\n  openapi/receeve-event-api-openapi.yml, openapi/receeve-files-api-openapi.yml, openapi/receeve-finance-instalments-v2-api-openapi.yml,\n  openapi/receeve-finance-settlements-api-openapi.yml, openapi/receeve-journey-api-openapi.yml,\n  openapi/receeve-landing-page-api-openapi.yml, openapi/receeve-message-api-openapi.yml, openapi/receeve-promisetopay-api-openapi.yml,\n  openapi/receeve-security-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 49\n  by_action_class:\n\
  \    connected: 15\n    acting: 34\n  by_consequence:\n    read: 15\n    write: 30\n    physical: 3\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/{clientId}/get_account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{clientId}/create_accounts\n  method: post\n  operationId: createAccounts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{clientId}/update_account_meta\n  method: post\n  operationId: updateAccountMeta\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{clientId}/add_account_ledger_entries\n  method: post\n  operationId: addAccountLedgerEntries\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{clientId}/add_account_products\n  method: post\n  operationId: addAccountProducts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{clientId}/update_account_products\n  method: post\n  operationId: updateAccountProducts\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{clientId}/add_account_debtors\n  method: post\n  operationId: addAccountDebtors\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{clientId}/update_account_debtors\n  method: post\n  operationId: updateAccountDebtors\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/{clientId}/get_account_claims\n  method: get\n  operationId: getAccountClaims\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{clientId}/set_account_scores\n  method: post\n  operationId: SetAccountScores\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{clientId}/match_account_payment\n  method: post\n  operationId: MatchAccountPayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n    \
  \  - high-value\n    audit: required\n- path: /v1/{clientId}/allocate_account_payment\n  method: post\n  operationId: AllocateAccountPayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{clientId}/update_account_ledger_entries_amounts\n  method: post\n  operationId: updateAccountLedgerEntriesAmounts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{clientId}/get_debtor_accounts_and_claims\n  method: get\n  operationId: getDebtorAccountsAndClaims\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{clientId}/create_account_mandates\n  method: post\n  operationId: createAccountMandates\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{clientId}/delete_account_mandates\n  method: post\n  operationId: deleteAccountMandates\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{clientId}/get_account_mandates\n  method: get\n  operationId: getAccountMandates\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{clientId}/get_account_claims\n  method: get\n  operationId: getAccountClaims\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{clientId}/get_debtor_accounts_and_claims\n  method: get\n  operationId: getDebtorAccountsAndClaims\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{clientId}/create_claims\n  method: post\n  operationId: createClaims\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{clientId}/recreate_claims\n\
  \  method: post\n  operationId: recreateClaims\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{clientId}/update_claims\n  method: post\n  operationId: updateClaims\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{clientId}/import_claims\n  method: post\n  operationId: importClaims\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/{clientId}/resolve_claims\n  method: post\n  operationId: resolveClaims\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{clientId}/credit_claims\n  method: post\n  operationId: creditClaims\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{clientId}/debit_claims\n  method: post\n  operationId: debitClaims\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{clientId}/set_link_claims\n  method: post\n  operationId: setLinkClaims\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{clientId}/execute_custom_triggers\n  method: post\n  operationId: executeCustomTriggers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{clientId}/get_debtor_accounts_and_claims\n  method: get\n  operationId: getDebtorAccountsAndClaims\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{clientId}/get_events\n  method: get\n  operationId: getEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /files/v1/{clientId}/upload_files\n  method: post\n  operationId: uploadFiles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finance/v1/{clientId}/instalment_plan_definitions\n  method: get\n  operationId: getInstalmentPlanDefinitions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /finance/v1/{clientId}/compute_instalment_plan_definition\n\
  \  method: post\n  operationId: computeInstalmentPlanDefinition\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finance/v1/{clientId}/create_instalment_plan\n  method: post\n  operationId: createInstalmentPlan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finance/v1/{clientId}/update_instalment_plan\n  method: post\n  operationId: updateInstalmentPlan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n \
  \     human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finance/v1/{clientId}/instalment_plans\n  method: get\n  operationId: getInstalmentPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /finance/v1/{clientId}/set_settlement_definition\n  method: post\n  operationId: setSettlementDefinition\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finance/v1/{clientId}/apply_settlement\n  method: post\n  operationId: applySettlement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finance/v1/{clientId}/withdraw_settlement\n  method: post\n  operationId: withdrawSettlement\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finance/v1/{clientId}/settlement\n  method: get\n  operationId: getSettlement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /finance/v1/{clientId}/settlements\n  method: get\n  operationId: getSettlements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/{clientId}/pause_journeys\n  method: post\n  operationId: pauseJourneys\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{clientId}/resume_journeys\n  method: post\n  operationId: resumeJourneys\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/{clientId}/stop_journeys\n  method: post\n  operationId: stopJourneys\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n\
  \      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/{clientId}/get_landing_page_url\n  method: get\n  operationId: getLandingPageURL\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{clientId}/get_message\n  method: get\n  operationId: getMessage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{clientId}/get_communication_message_urls\n  method: get\n  operationId: getCommunicationMessageURLs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{clientId}/create_promises_to_pay\n  method: post\n  operationId: createPromisesToPay\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/oauth2/token\n  method: post\n  operationId: getOauth2Token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/receeve/agentic-access/receeve-agentic-access.yml
summary_line: 49 operations · 34 acting · 1 human-in-the-loop
tags:
- Company
- Debt Collection
- Receivables Management
- Debt Servicing
- Collection
- Fintech
- Payments
- Webhook
- Financial Services
- Dunning
---
