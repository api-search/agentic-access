---
acting_count: 41
action_class_counts:
  acting: 41
  connected: 54
api_specs:
- filename: sivo-accounts-api-openapi.yml
  format: yaml
  label: Sivo Accounts API
  slug: sivo-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-accounts-api-openapi.yml
- filename: sivo-api-authentication-api-openapi.yml
  format: yaml
  label: Sivo API authentication API
  slug: sivo-api-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-api-authentication-api-openapi.yml
- filename: sivo-balances-api-openapi.yml
  format: yaml
  label: Sivo Balances API
  slug: sivo-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-balances-api-openapi.yml
- filename: sivo-beneficiaries-api-openapi.yml
  format: yaml
  label: Sivo Beneficiaries API
  slug: sivo-beneficiaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-beneficiaries-api-openapi.yml
- filename: sivo-borrowers-api-openapi.yml
  format: yaml
  label: Sivo Borrowers API
  slug: sivo-borrowers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-borrowers-api-openapi.yml
- filename: sivo-capital-api-openapi.yml
  format: yaml
  label: Sivo Capital API
  slug: sivo-capital-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-capital-api-openapi.yml
- filename: sivo-core-resources-api-openapi.yml
  format: yaml
  label: Sivo Core resources API
  slug: sivo-core-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-core-resources-api-openapi.yml
- filename: sivo-debt-line-management-api-openapi.yml
  format: yaml
  label: Sivo Debt Line Management API
  slug: sivo-debt-line-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-debt-line-management-api-openapi.yml
- filename: sivo-debt-lines-api-openapi.yml
  format: yaml
  label: Sivo Debt Lines API
  slug: sivo-debt-lines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-debt-lines-api-openapi.yml
- filename: sivo-loans-and-cards-api-openapi.yml
  format: yaml
  label: Sivo Loans and Cards API
  slug: sivo-loans-and-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-loans-and-cards-api-openapi.yml
- filename: sivo-oauth2-api-openapi.yml
  format: yaml
  label: Sivo Oauth2 API
  slug: sivo-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-oauth2-api-openapi.yml
- filename: sivo-payment-api-openapi.yml
  format: yaml
  label: Sivo Payment API
  slug: sivo-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-payment-api-openapi.yml
- filename: sivo-payments-and-disbursements-api-openapi.yml
  format: yaml
  label: Sivo Payments and Disbursements API
  slug: sivo-payments-and-disbursements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-payments-and-disbursements-api-openapi.yml
- filename: sivo-payments-api-openapi.yml
  format: yaml
  label: Sivo Payments API
  slug: sivo-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-payments-api-openapi.yml
- filename: sivo-receivables-api-openapi.yml
  format: yaml
  label: Sivo Receivables API
  slug: sivo-receivables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-receivables-api-openapi.yml
- filename: sivo-snbx-api-openapi.yml
  format: yaml
  label: Sivo Snbx API
  slug: sivo-snbx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-snbx-api-openapi.yml
- filename: sivo-transactions-api-openapi.yml
  format: yaml
  label: Sivo Transactions API
  slug: sivo-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-transactions-api-openapi.yml
- filename: sivo-yield-management-api-openapi.yml
  format: yaml
  label: Sivo Yield Management API
  slug: sivo-yield-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sivo/openapi/sivo-yield-management-api-openapi.yml
consequence_counts:
  physical: 5
  read: 54
  safety-critical: 3
  write: 33
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: Sivo Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /oauth/register/{id}/reset-secret
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /oauth2/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /users/{id}/disable
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /banking/payments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /debt-lines/{id}/draw
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /lending/yield-accounts/{id}/withdraw
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /reports
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /simulate/deposit
operation_count: 95
overview: 'Sivo exposes 95 API operations that an AI agent could call, of which 41 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 54 read, 33 write, 5 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Sivo
provider_slug: sivo
slug: sivo-agentic-access
source_filename: sivo-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/sivo-advance-api-openapi.yml, openapi/sivo-authentication-api-openapi.yml, openapi/sivo-banking-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 95\n  by_action_class:\n    connected: 54\n    acting: 41\n  by_consequence:\n    read: 54\n    write: 33\n    physical: 5\n    safety-critical: 3\n  human_in_the_loop_required: 3\noperations:\n- path: /accounts\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /debt-lines/{id}/balances\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /debt-lines/{id}/cohorts/summary\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /debt-lines/{id}/debit/{ledger}\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /debt-lines/{id}/draw\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /debt-lines/{id}/draw/estimate\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /debt-lines/{id}/eligibility\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /debt-lines/{id}/metrics\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /debt-lines/{id}/metrics/{metric_id}/cohorts\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /debt-lines/{id}/metrics/{metric_id}/cohorts/summary\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /debt-lines/{id}/position\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /debt-lines/{id}/receivables\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /debt-lines/{id}/receivables/summary\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /debt-lines/{id}/statements\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /debt-lines/{id}/statements/{period}/document\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /debt-lines/{id}/status\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /debt-lines/{id}/transactions\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /debt-lines/{id}/transactions/{period}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/authorize\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/authorize\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /oauth/authorize/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/consent\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/register\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/register\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/register/{id}\n  method: get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/register/{id}\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/register/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/register/{id}/reset-secret\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange:\
  \ true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /oauth/token\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/token\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/token/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/token/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /organizations/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /organizations/{id}\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/deposit-accounts\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /receivable-metrics\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /receivables\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /receivables\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /receivables/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /receivables/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /receivables/{id}/documents\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /receivables/{id}/documents\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /receivables/{id}/documents/{document_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /receivables/{id}/documents/{document_id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /receivables/{id}/documents/{document_id}/confirm\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /receivables/{id}/documents/{document_id}/download\n\
  \  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /receivables/{id}/entries\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /receivables/{id}/entries\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /receivables/{id}/entries/{entry_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /receivables/{id}/entries/{entry_id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /receivables/{id}/metric\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /receivables/{id}/review\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /simulate/deposit\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /users\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{id}\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/{id}/disable\n\
  \  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /users/{id}/enable\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /webhooks/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth2/revoke\n  method: post\n  operationId: revoke-a-refresh-token\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /oauth2/token\n  method: post\n  operationId: refresh-an-access-token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /banking/balances/{currency}\n  method: get\n  operationId: getByIdBankingBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - aws.cognito.signin.user.admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /banking/beneficiaries\n  method: post\n  operationId: postBankingBeneficiary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - aws.cognito.signin.user.admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /banking/beneficiaries\n  method: get\n  operationId: getBankingBeneficiary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - aws.cognito.signin.user.admin\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /banking/beneficiaries/{id}\n  method: get\n  operationId: getByIdBankingBeneficiary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - aws.cognito.signin.user.admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /banking/beneficiaries/{id}\n  method: patch\n  operationId: patchBankingBeneficiary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - aws.cognito.signin.user.admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /banking/payments\n  method: post\n  operationId: postBankingPayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - aws.cognito.signin.user.admin\n    audience: null\n\
  \    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /banking/transactions\n  method: get\n  operationId: getBankingTransaction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - aws.cognito.signin.user.admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /banking/transactions/{id}\n  method: get\n  operationId: getByIdBankingTransaction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - aws.cognito.signin.user.admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /borrowers/businesses\n  method: post\n  operationId: postBorrowersBusiness\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - aws.cognito.signin.user.admin\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /borrowers/consumers\n  method: post\n  operationId: postBorrowersConsumer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - aws.cognito.signin.user.admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /lending/debt-lines\n  method: get\n  operationId: getLendingDebtLine\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - aws.cognito.signin.user.admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lending/debt-lines/{id}\n  method: get\n  operationId: getByIdLendingDebtLine\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    scope:\n    - aws.cognito.signin.user.admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lending/debt-lines/{id}/draw\n  method: post\n  operationId: postLendingDebtLinesDraw\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - aws.cognito.signin.user.admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /lending/debt-lines/{id}/ledger\n  method: get\n  operationId: getLendingDebtLinesLedger\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - aws.cognito.signin.user.admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lending/debt-lines/{id}/pay\n  method: post\n  operationId: postLendingDebtLinesPay\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    scope:\n    - aws.cognito.signin.user.admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /lending/yield-accounts\n  method: post\n  operationId: postLendingYieldAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - aws.cognito.signin.user.admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /lending/yield-accounts\n  method: get\n  operationId: getLendingYieldAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - aws.cognito.signin.user.admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lending/yield-accounts/{id}\n\
  \  method: get\n  operationId: getByIdLendingYieldAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - aws.cognito.signin.user.admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lending/yield-accounts/{id}\n  method: put\n  operationId: putLendingYieldAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - aws.cognito.signin.user.admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /lending/yield-accounts/{id}\n  method: patch\n  operationId: patchLendingYieldAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - aws.cognito.signin.user.admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /lending/yield-accounts/{id}/ledger\n  method: get\n  operationId: getLendingYieldAccountsLedger\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - aws.cognito.signin.user.admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lending/yield-accounts/{id}/ledger/{transactionId}\n  method: get\n  operationId: getByIdLendingYieldAccountsLedger\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - aws.cognito.signin.user.admin\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lending/yield-accounts/{id}/withdraw\n  method: post\n  operationId: postLendingYieldAccountsWithdraw\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - aws.cognito.signin.user.admin\n    audience: null\n    token:\n\
  \      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /loans\n  method: post\n  operationId: postLoan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - aws.cognito.signin.user.admin\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reports\n  method: post\n  operationId: postReport\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - aws.cognito.signin.user.admin\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n"
source_yaml_url: https://artifacts.apis.io/sivo/agentic-access/sivo-agentic-access.yml
summary_line: 95 operations · 41 acting · 3 human-in-the-loop
tags:
- Company
- Fintech
- Embedded Finance
- Lending
- Debt Capital
- Payouts
- Debt as a Service
- Receivables
---
