---
acting_count: 29
action_class_counts:
  acting: 29
  connected: 63
api_specs:
- filename: stable-sea-accounts-api-openapi.yml
  format: yaml
  label: Stable Sea Accounts API
  slug: stable-sea-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-accounts-api-openapi.yml
- filename: stable-sea-automations-api-openapi.yml
  format: yaml
  label: Stable Sea Automations API
  slug: stable-sea-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-automations-api-openapi.yml
- filename: stable-sea-balances-and-portfolio-api-openapi.yml
  format: yaml
  label: Stable Sea Balances and portfolio API
  slug: stable-sea-balances-and-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-balances-and-portfolio-api-openapi.yml
- filename: stable-sea-bank-accounts-api-openapi.yml
  format: yaml
  label: Stable Sea Bank accounts API
  slug: stable-sea-bank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-bank-accounts-api-openapi.yml
- filename: stable-sea-controls-api-openapi.yml
  format: yaml
  label: Stable Sea Controls API
  slug: stable-sea-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-controls-api-openapi.yml
- filename: stable-sea-deposits-and-funding-api-openapi.yml
  format: yaml
  label: Stable Sea Deposits and funding API
  slug: stable-sea-deposits-and-funding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-deposits-and-funding-api-openapi.yml
- filename: stable-sea-destination-changes-api-openapi.yml
  format: yaml
  label: Stable Sea Destination changes API
  slug: stable-sea-destination-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-destination-changes-api-openapi.yml
- filename: stable-sea-events-and-webhooks-api-openapi.yml
  format: yaml
  label: Stable Sea Events and webhooks API
  slug: stable-sea-events-and-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-events-and-webhooks-api-openapi.yml
- filename: stable-sea-external-wallets-api-openapi.yml
  format: yaml
  label: Stable Sea External wallets API
  slug: stable-sea-external-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-external-wallets-api-openapi.yml
- filename: stable-sea-notifications-api-openapi.yml
  format: yaml
  label: Stable Sea Notifications API
  slug: stable-sea-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-notifications-api-openapi.yml
- filename: stable-sea-statements-api-openapi.yml
  format: yaml
  label: Stable Sea Statements API
  slug: stable-sea-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-statements-api-openapi.yml
- filename: stable-sea-swaps-api-openapi.yml
  format: yaml
  label: Stable Sea Swaps API
  slug: stable-sea-swaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-swaps-api-openapi.yml
- filename: stable-sea-trading-api-openapi.yml
  format: yaml
  label: Stable Sea Trading API
  slug: stable-sea-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-trading-api-openapi.yml
- filename: stable-sea-transactions-api-openapi.yml
  format: yaml
  label: Stable Sea Transactions API
  slug: stable-sea-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-transactions-api-openapi.yml
- filename: stable-sea-withdrawals-api-openapi.yml
  format: yaml
  label: Stable Sea Withdrawals API
  slug: stable-sea-withdrawals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stable-sea/openapi/stable-sea-withdrawals-api-openapi.yml
consequence_counts:
  physical: 5
  read: 63
  safety-critical: 1
  write: 23
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Stable Sea Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/webhook_endpoints/{id}/disable
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/deposit_quotes
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/deposits
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/orders/{id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/source_wallet_declarations
operation_count: 92
overview: 'Stable Sea exposes 92 API operations that an AI agent could call, of which 29 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 63 read, 23 write, 5 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Stable Sea
provider_slug: stable-sea
slug: stable-sea-agentic-access
source_filename: stable-sea-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/stable-sea-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 92\n  by_action_class:\n    connected: 63\n    acting: 29\n  by_consequence:\n    read: 63\n    write: 23\n    physical: 5\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/accounts\n  method: get\n  operationId: accounts.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/{id}\n  method: get\n  operationId: accounts.retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/api_clients/current\n  method: get\n  operationId: api_clients.current.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/automation_runs\n  method: get\n  operationId: automation_runs.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/automation_runs/{id}\n  method: get\n  operationId: automation_runs.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/automations\n  method: get\n  operationId: automations.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/automations\n  method: post\n  operationId: automations.create\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/automations/{id}\n  method: delete\n  operationId: automations.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/automations/{id}\n  method: get\n  operationId: automations.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/automations/{id}\n  method: post\n  operationId: automations.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/balance_history\n  method: get\n  operationId: balance_history.snapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/balances\n  method: get\n  operationId: balances.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/balances/{id}\n  method: get\n  operationId: balances.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bank_account_operations/{id}\n  method: get\n  operationId: bank_account_operations.get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bank_accounts\n  method: get\n  operationId: bank_accounts.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bank_accounts\n  method: post\n  operationId: bank_accounts.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bank_accounts/{id}\n  method: delete\n  operationId: bank_accounts.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/bank_accounts/{id}\n  method: get\n  operationId: bank_accounts.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bank_connections/{bank_account_id}/link_tokens\n  method: post\n  operationId: bank_connections.create_link_token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bank_connections/{bank_account_id}/refresh\n  method: post\n  operationId: bank_connections.refresh\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bank_link_operations/{id}\n  method: get\n  operationId: bank_link_operations.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bank_link_tokens\n  method: post\n  operationId: bank_link_tokens.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bank_links\n  method: post\n  operationId: bank_links.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/bank_links/availability\n  method: get\n  operationId: bank_links.snapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bank_links/{id}\n  method: get\n  operationId: bank_links.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/deposit_quotes\n  method: post\n  operationId: deposit_quotes.create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/deposit_quotes/{id}\n  method: get\n  operationId: deposit_quotes.get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/deposits\n  method: post\n  operationId: deposits.create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/deposits/{id}\n  method: get\n  operationId: deposits.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/destination_changes\n  method: get\n  operationId: destination_changes.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/destination_changes/{id}\n\
  \  method: get\n  operationId: destination_changes.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/event_types\n  method: get\n  operationId: event_types.catalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events\n  method: get\n  operationId: events.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/{id}\n  method: get\n  operationId: events.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/external_wallet_operations/{id}\n  method: get\n  operationId: external_wallet_operations.get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/external_wallets\n  method: get\n  operationId: external_wallets.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/external_wallets\n  method: post\n  operationId: external_wallets.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/external_wallets/{id}\n  method: delete\n  operationId: external_wallets.delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/external_wallets/{id}\n  method: get\n  operationId: external_wallets.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/external_wallets/{id}\n  method: post\n  operationId: external_wallets.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/feature_availability\n  method: get\n  operationId: feature_availability.snapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/funding\n  method: get\n  operationId: funding.snapshot\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/investment_policy\n  method: get\n  operationId: investment_policy.snapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/investment_policy/compliance\n  method: get\n  operationId: investment_compliance.snapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/notifications\n  method: get\n  operationId: notifications.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/notifications/{id}\n  method: get\n  operationId: notifications.retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orders\n  method: get\n  operationId: orders.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orders\n  method: post\n  operationId: orders.create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/orders/{id}\n  method: get\n  operationId: orders.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orders/{id}/cancel\n  method: post\n  operationId: orders.cancel\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/own_wallet_orders\n  method: get\n  operationId: own_wallet_orders.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/own_wallet_orders/{id}\n  method: get\n  operationId: own_wallet_orders.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/policies\n  method: get\n  operationId: policies.snapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/portfolio\n  method: get\n\
  \  operationId: portfolio.snapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/price_history\n  method: get\n  operationId: price_history.snapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quotes\n  method: get\n  operationId: quotes.quote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/securities\n  method: get\n  operationId: securities.catalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/source_wallet_declarations\n  method: post\n  operationId: source_wallet_declarations.create\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/source_wallet_declarations/{id}\n  method: get\n  operationId: source_wallet_declarations.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/statement_generations\n  method: post\n  operationId: statement_generations.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/statement_generations/{id}\n  method: get\n  operationId: statement_generations.get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/statement_periods\n  method: get\n  operationId: statement_periods.catalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/statements\n  method: get\n  operationId: statements.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/statements/preview\n  method: get\n  operationId: statements.preview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/statements/{id}\n  method: get\n  operationId: statements.retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/swap_estimates\n  method: post\n  operationId: swap_estimates.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/swap_estimates/{id}\n  method: get\n  operationId: swap_estimates.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/swap_quotes\n  method: post\n  operationId: swap_quotes.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/swap_quotes/{id}\n  method:\
  \ get\n  operationId: swap_quotes.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/swap_routes\n  method: get\n  operationId: swap_routes.snapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/swap_submissions\n  method: get\n  operationId: swap_submissions.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/swaps\n  method: get\n  operationId: swaps.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/swaps\n  method: post\n  operationId: swaps.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/swaps/{id}\n  method: get\n  operationId: swaps.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trading_pathways\n  method: get\n  operationId: trading_pathways.snapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transactions\n  method: get\n  operationId: transactions.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transactions/{id}\n  method: get\n  operationId: transactions.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhook_endpoints\n  method: get\n  operationId: webhook_endpoints.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhook_endpoints\n  method: post\n  operationId: webhook_endpoints.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook_endpoints/{id}\n  method: get\n  operationId: webhook_endpoints.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhook_endpoints/{id}\n  method: post\n  operationId: webhook_endpoints.update\n \
  \ x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook_endpoints/{id}/deliveries\n  method: get\n  operationId: webhook_deliveries.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhook_endpoints/{id}/deliveries/{event_id}\n  method: get\n  operationId: webhook_deliveries.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhook_endpoints/{id}/deliveries/{event_id}/replay\n  method: post\n  operationId: webhook_deliveries.replay\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook_endpoints/{id}/disable\n  method: post\n  operationId: webhook_endpoints.disable\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/webhook_endpoints/{id}/rotate_secret\n  method: post\n  operationId: webhook_endpoints.rotate_secret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/withdrawal_quotes\n\
  \  method: post\n  operationId: withdrawal_quotes.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/withdrawal_quotes/{id}\n  method: get\n  operationId: withdrawal_quotes.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/withdrawals\n  method: get\n  operationId: withdrawals.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/withdrawals\n  method: post\n  operationId: withdrawals.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/withdrawals/{id}\n  method: get\n  operationId: withdrawals.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/withdrawals/{id}/cancel\n  method: post\n  operationId: withdrawals.cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/stable-sea/agentic-access/stable-sea-agentic-access.yml
summary_line: 92 operations · 29 acting · 1 human-in-the-loop
tags:
- Company
- Stablecoins
- Payments
- Treasury Management
- Cash Management
- Digital Assets
- Tokenized Funds
- Fintech
---
