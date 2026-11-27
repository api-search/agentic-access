---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 10
api_specs:
- filename: microservices-sh-accounts-api-openapi.yml
  format: yaml
  label: Microservices.sh Accounts API
  slug: microservices-sh-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microservices-sh/openapi/microservices-sh-accounts-api-openapi.yml
- filename: microservices-sh-balance-sheet-api-openapi.yml
  format: yaml
  label: Microservices.sh Balance Sheet API
  slug: microservices-sh-balance-sheet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microservices-sh/openapi/microservices-sh-balance-sheet-api-openapi.yml
- filename: microservices-sh-cash-flow-statement-api-openapi.yml
  format: yaml
  label: Microservices.sh Cash Flow Statement API
  slug: microservices-sh-cash-flow-statement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microservices-sh/openapi/microservices-sh-cash-flow-statement-api-openapi.yml
- filename: microservices-sh-fiscal-periods-api-openapi.yml
  format: yaml
  label: Microservices.sh Fiscal Periods API
  slug: microservices-sh-fiscal-periods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microservices-sh/openapi/microservices-sh-fiscal-periods-api-openapi.yml
- filename: microservices-sh-general-ledger-api-openapi.yml
  format: yaml
  label: Microservices.sh General Ledger API
  slug: microservices-sh-general-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microservices-sh/openapi/microservices-sh-general-ledger-api-openapi.yml
- filename: microservices-sh-income-statement-api-openapi.yml
  format: yaml
  label: Microservices.sh Income Statement API
  slug: microservices-sh-income-statement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microservices-sh/openapi/microservices-sh-income-statement-api-openapi.yml
- filename: microservices-sh-journal-entries-api-openapi.yml
  format: yaml
  label: Microservices.sh Journal Entries API
  slug: microservices-sh-journal-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microservices-sh/openapi/microservices-sh-journal-entries-api-openapi.yml
- filename: microservices-sh-settings-api-openapi.yml
  format: yaml
  label: Microservices.sh Settings API
  slug: microservices-sh-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microservices-sh/openapi/microservices-sh-settings-api-openapi.yml
- filename: microservices-sh-setup-api-openapi.yml
  format: yaml
  label: Microservices.sh Setup API
  slug: microservices-sh-setup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microservices-sh/openapi/microservices-sh-setup-api-openapi.yml
- filename: microservices-sh-trial-balance-api-openapi.yml
  format: yaml
  label: Microservices.sh Trial Balance API
  slug: microservices-sh-trial-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microservices-sh/openapi/microservices-sh-trial-balance-api-openapi.yml
consequence_counts:
  read: 10
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Microservices.sh Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 23
overview: 'Microservices.sh exposes 23 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 13 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Microservices.sh
provider_slug: microservices-sh
slug: microservices-sh-agentic-access
source_filename: microservices-sh-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/accounting-core-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 10\n    acting: 13\n  by_consequence:\n    read: 10\n    write: 13\n  human_in_the_loop_required: 0\noperations:\n- path: /setup/status\n  method: get\n  operationId: getAccountingSetupStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /setup/chart-of-accounts\n  method: post\n  operationId: seedChartOfAccounts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n   \
  \ escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /setup/fiscal-periods/monthly\n  method: post\n  operationId: seedMonthlyFiscalPeriods\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /settings\n  method: patch\n  operationId: updateAccountingSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts\n  method: get\n  operationId: listAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts\n  method: post\n  operationId: createAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{id}\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fiscal-periods\n  method: get\n  operationId: listFiscalPeriods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fiscal-periods\n  method: post\n  operationId: createFiscalPeriod\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fiscal-periods/{id}\n  method: get\n  operationId: getFiscalPeriod\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fiscal-periods/{id}/status\n  method: post\n  operationId: updateFiscalPeriodStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fiscal-periods/{id}/close\n  method: post\n  operationId: closeFiscalPeriod\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fiscal-periods/{id}/reopen\n  method: post\n  operationId: reopenFiscalPeriod\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fiscal-periods/{id}/lock\n  method: post\n  operationId: lockFiscalPeriod\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /journal-entries\n  method: post\n  operationId: createJournalEntry\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /journal-entries/{id}\n  method: patch\n  operationId: updateJournalEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /journal-entries/{id}/post\n  method: post\n  operationId: postJournalEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /journal-entries/{id}/void\n  method: post\n  operationId:\
  \ voidJournalEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /trial-balance\n  method: get\n  operationId: getTrialBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /general-ledger\n  method: get\n  operationId: getGeneralLedger\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /income-statement\n  method: get\n  operationId: getIncomeStatement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /balance-sheet\n  method: get\n  operationId:\
  \ getBalanceSheet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cash-flow-statement\n  method: get\n  operationId: getCashFlowStatement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/microservices-sh/agentic-access/microservices-sh-agentic-access.yml
summary_line: 23 operations · 13 acting
tags:
- Software-as-a-Service
- Cloudflare
- Modules
- Platform
---
