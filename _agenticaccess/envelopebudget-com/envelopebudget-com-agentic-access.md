---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 5
api_specs:
- filename: envelopebudget-com-accounts-api-openapi.yml
  format: yaml
  label: EnvelopeBudget Accounts API
  slug: envelopebudget-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envelopebudget-com/openapi/envelopebudget-com-accounts-api-openapi.yml
- filename: envelopebudget-com-auth-api-openapi.yml
  format: yaml
  label: EnvelopeBudget Auth API
  slug: envelopebudget-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envelopebudget-com/openapi/envelopebudget-com-auth-api-openapi.yml
- filename: envelopebudget-com-envelopes-api-openapi.yml
  format: yaml
  label: EnvelopeBudget Envelopes API
  slug: envelopebudget-com-envelopes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envelopebudget-com/openapi/envelopebudget-com-envelopes-api-openapi.yml
- filename: envelopebudget-com-transactions-api-openapi.yml
  format: yaml
  label: EnvelopeBudget Transactions API
  slug: envelopebudget-com-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envelopebudget-com/openapi/envelopebudget-com-transactions-api-openapi.yml
consequence_counts:
  read: 5
  safety-critical: 2
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: EnvelopeBudget Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /reset-password/{token}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /reset-token-test/{token}
operation_count: 13
overview: 'EnvelopeBudget exposes 13 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 6 write, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: EnvelopeBudget
provider_slug: envelopebudget-com
slug: envelopebudget-com-agentic-access
source_filename: envelopebudget-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-07'\nmethod: generated\nsource: openapi/envelopebudget-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    acting: 8\n    connected: 5\n  by_consequence:\n    write: 6\n    read: 5\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /token\n  method: post\n  operationId: login_for_access_token_token_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/me\n  method: get\n  operationId: read_users_me_users_me_get\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /forgot-password\n  method: post\n  operationId: forgot_password_forgot_password_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reset-token-test/{token}\n  method: post\n  operationId: reset_password_reset_token_test__token__post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /reset-password/{token}\n  method: post\n  operationId:\
  \ reset_password_reset_password__token__post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /accounts/\n  method: get\n  operationId: get_accounts_accounts__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/import/ynab/\n  method: post\n  operationId: import_ynab_accounts_import_ynab__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /category/envelopes/\n  method:\
  \ get\n  operationId: get_category_envelopes_category_envelopes__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transactions/\n  method: get\n  operationId: get_transactions_transactions__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transactions/\n  method: post\n  operationId: create_transactions_transactions__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transactions/stream/\n  method: get\n  operationId: stream_transactions_transactions_stream__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transaction/\n  method: post\n  operationId: create_transaction_transaction__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transaction/{transaction_id}\n  method: delete\n  operationId: delete_transaction_transaction__transaction_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/envelopebudget-com/agentic-access/envelopebudget-com-agentic-access.yml
summary_line: 13 operations · 8 acting · 2 human-in-the-loop
tags:
- Finance
- Budgeting
- Personal Finance
- Couples
- Families
---
