---
acting_count: 36
action_class_counts:
  acting: 36
  connected: 32
api_specs:
- filename: augustus-account-programs-api-openapi.yml
  format: yaml
  label: Augustus Account Programs API
  slug: augustus-account-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-account-programs-api-openapi.yml
- filename: augustus-accounts-api-openapi.yml
  format: yaml
  label: Augustus Accounts API
  slug: augustus-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-accounts-api-openapi.yml
- filename: augustus-api-key-api-openapi.yml
  format: yaml
  label: Augustus API Key API
  slug: augustus-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-api-key-api-openapi.yml
- filename: augustus-api-versions-api-openapi.yml
  format: yaml
  label: Augustus API Versions API
  slug: augustus-api-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-api-versions-api-openapi.yml
- filename: augustus-conversions-api-openapi.yml
  format: yaml
  label: Augustus Conversions API
  slug: augustus-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-conversions-api-openapi.yml
- filename: augustus-deposits-api-openapi.yml
  format: yaml
  label: Augustus Deposits API
  slug: augustus-deposits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-deposits-api-openapi.yml
- filename: augustus-events-api-openapi.yml
  format: yaml
  label: Augustus Events API
  slug: augustus-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-events-api-openapi.yml
- filename: augustus-payouts-api-openapi.yml
  format: yaml
  label: Augustus Payouts API
  slug: augustus-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-payouts-api-openapi.yml
- filename: augustus-quotes-api-openapi.yml
  format: yaml
  label: Augustus Quotes API
  slug: augustus-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-quotes-api-openapi.yml
- filename: augustus-returns-api-openapi.yml
  format: yaml
  label: Augustus Returns API
  slug: augustus-returns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-returns-api-openapi.yml
- filename: augustus-scopes-api-openapi.yml
  format: yaml
  label: Augustus Scopes API
  slug: augustus-scopes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-scopes-api-openapi.yml
- filename: augustus-webhook-deliveries-api-openapi.yml
  format: yaml
  label: Augustus Webhook Deliveries API
  slug: augustus-webhook-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-webhook-deliveries-api-openapi.yml
- filename: augustus-webhook-subscriptions-api-openapi.yml
  format: yaml
  label: Augustus Webhook Subscriptions API
  slug: augustus-webhook-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-webhook-subscriptions-api-openapi.yml
- filename: augustus-webhook-events-api-openapi.yml
  format: yaml
  label: Augustus Webhook Events API
  slug: augustus-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-webhook-events-api-openapi.yml
- filename: augustus-account-holders-api-openapi.yml
  format: yaml
  label: Augustus Account Holders API
  slug: augustus-account-holders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-account-holders-api-openapi.yml
- filename: augustus-counterparties-api-openapi.yml
  format: yaml
  label: Augustus Counterparties API
  slug: augustus-counterparties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-counterparties-api-openapi.yml
- filename: augustus-payout-tracking-events-api-openapi.yml
  format: yaml
  label: Augustus Payout Tracking Events API
  slug: augustus-payout-tracking-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-payout-tracking-events-api-openapi.yml
- filename: augustus-simulations-api-openapi.yml
  format: yaml
  label: Augustus Simulations API
  slug: augustus-simulations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-simulations-api-openapi.yml
- filename: augustus-transactions-api-openapi.yml
  format: yaml
  label: Augustus Transactions API
  slug: augustus-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/augustus/openapi/augustus-transactions-api-openapi.yml
consequence_counts:
  physical: 7
  read: 32
  safety-critical: 2
  write: 27
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Augustus Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/simulations/conversions/{id}/complete
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/simulations/conversions/{id}/fail
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/payouts
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/simulations/deposits
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/simulations/payouts/{id}/reject
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/simulations/payouts/{id}/return
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/simulations/payouts/{id}/send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/simulations/returns/{id}/send
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/webhook_subscriptions/{id}/send_test_event
operation_count: 68
overview: 'Augustus exposes 68 API operations that an AI agent could call, of which 36 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 32 read, 27 write, 7 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Augustus
provider_slug: augustus
slug: augustus-agentic-access
source_filename: augustus-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/augustus-account-holders-api-openapi.yml, openapi/augustus-account-programs-api-openapi.yml,\n  openapi/augustus-accounts-api-openapi.yml, openapi/augustus-api-key-api-openapi.yml, openapi/augustus-api-versions-api-openapi.yml,\n  openapi/augustus-conversions-api-openapi.yml, openapi/augustus-counterparties-api-openapi.yml,\n  openapi/augustus-deposits-api-openapi.yml, openapi/augustus-events-api-openapi.yml, openapi/augustus-payout-tracking-events-api-openapi.yml,\n  openapi/augustus-payouts-api-openapi.yml, openapi/augustus-quotes-api-openapi.yml, openapi/augustus-returns-api-openapi.yml,\n  openapi/augustus-scopes-api-openapi.yml, openapi/augustus-simulations-api-openapi.yml, openapi/augustus-transactions-api-openapi.yml,\n  openapi/augustus-webhook-deliveries-api-openapi.yml, openapi/augustus-webhook-subscriptions-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically\
  \ from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 68\n  by_action_class:\n    connected: 32\n    acting: 36\n  by_consequence:\n    read: 32\n    write: 27\n    physical: 7\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /v1/account_holders\n  method: get\n  operationId: AccountHoldersController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account_holders\n  method: post\n  operationId: AccountHoldersController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n-\
  \ path: /v1/account_holders/{id}\n  method: get\n  operationId: AccountHoldersController_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account_holders/{id}\n  method: post\n  operationId: AccountHoldersController_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account_programs\n  method: get\n  operationId: AccountProgramsController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account_programs/{id}/balance\n  method: get\n  operationId: AccountProgramsController_retrieveBalance\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account_programs/{id}\n  method: get\n  operationId: AccountProgramsController_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts\n  method: get\n  operationId: AccountsController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts\n  method: post\n  operationId: AccountsController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/{id}\n  method: get\n  operationId: AccountsController_retrieve\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/{id}/balance\n  method: get\n  operationId: AccountsController_balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/{id}/freeze\n  method: post\n  operationId: AccountsController_freeze\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/{id}/close\n  method: post\n  operationId: AccountsController_close\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/{id}/unfreeze\n  method: post\n  operationId: AccountsController_unfreeze\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api_key\n  method: get\n  operationId: ApiKeyController_introspect\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api_versions\n  method: get\n  operationId: ApiVersionsController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/conversions\n  method: get\n  operationId: ConversionsController_list\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/conversions\n  method: post\n  operationId: ConversionsController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/conversions/{id}\n  method: get\n  operationId: ConversionsController_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/counterparties\n  method: post\n  operationId: CounterpartiesController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/counterparties\n  method: get\n  operationId: CounterpartiesController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/counterparties/{id}\n  method: post\n  operationId: CounterpartiesController_update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/counterparties/{id}\n  method: get\n  operationId: CounterpartiesController_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/deposits/{id}\n  method:\
  \ get\n  operationId: DepositsController_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/deposits\n  method: get\n  operationId: DepositsController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/{id}\n  method: get\n  operationId: EventsController_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events\n  method: get\n  operationId: EventsController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payout_tracking_events\n  method: get\n  operationId: PayoutTrackingEventsController_list\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payout_tracking_events/{id}\n  method: get\n  operationId: PayoutTrackingEventsController_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payouts\n  method: get\n  operationId: PayoutsController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payouts\n  method: post\n  operationId: PayoutsController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n-\
  \ path: /v1/payouts/{id}\n  method: get\n  operationId: PayoutsController_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quotes/indicative\n  method: get\n  operationId: QuotesController_getIndicativeQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/returns\n  method: get\n  operationId: ReturnsController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/returns\n  method: post\n  operationId: ReturnsController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/returns/{id}\n  method: get\n  operationId: ReturnsController_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/scopes\n  method: get\n  operationId: ScopesController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/simulations/deposits\n  method: post\n  operationId: DepositSimulationsController_createDeposit\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/simulations/payouts/{id}/send\n  method: post\n  operationId:\
  \ PayoutSimulationsController_send\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/simulations/payouts/{id}/reject\n  method: post\n  operationId: PayoutSimulationsController_reject\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/simulations/payouts/{id}/return\n  method: post\n  operationId: PayoutSimulationsController_return\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n \
  \   subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/simulations/returns/{id}/send\n  method: post\n  operationId: ReturnSimulationsController_send\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/simulations/returns/{id}/reject\n  method: post\n  operationId: ReturnSimulationsController_reject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/simulations/returns/{id}/return\n  method: post\n  operationId: ReturnSimulationsController_return\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/simulations/account_programs\n  method: post\n  operationId: AccountProgramSimulationsController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/simulations/account_programs/{id}/freeze\n  method: post\n  operationId: AccountProgramSimulationsController_freeze\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/simulations/account_programs/{id}/unfreeze\n  method: post\n  operationId: AccountProgramSimulationsController_unfreeze\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/simulations/account_programs/{id}/close\n  method: post\n  operationId: AccountProgramSimulationsController_close\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n    \
  \  triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/simulations/account_programs/{id}/drain\n  method: post\n  operationId: AccountProgramSimulationsController_drain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/simulations/accounts\n  method: post\n  operationId: AccountSimulationsController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/simulations/accounts/{id}/freeze\n  method: post\n  operationId: AccountSimulationsController_freeze\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/simulations/accounts/{id}/unfreeze\n  method: post\n  operationId: AccountSimulationsController_unfreeze\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/simulations/accounts/{id}/close\n  method: post\n  operationId: AccountSimulationsController_close\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/simulations/accounts/{id}/drain\n  method: post\n  operationId: AccountSimulationsController_drain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/simulations/conversions/{id}/fail\n  method: post\n  operationId: ConversionSimulationsController_fail\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/simulations/conversions/{id}/complete\n  method: post\n  operationId: ConversionSimulationsController_complete\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/simulations/counterparties/{id}/reject\n  method: post\n  operationId: CounterpartySimulationsController_reject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transactions/{id}\n  method: get\n  operationId: TransactionsController_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transactions\n  method: get\n  operationId: TransactionsController_list\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhook_deliveries/{id}\n  method: get\n  operationId: WebhookDeliveriesController_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhook_deliveries\n  method: get\n  operationId: WebhookDeliveriesController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhook_deliveries/{id}/redeliver\n  method: post\n  operationId: WebhookDeliveriesController_redeliver\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /v1/webhook_subscriptions\n  method: post\n  operationId: WebhookSubscriptionsController_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook_subscriptions\n  method: get\n  operationId: WebhookSubscriptionsController_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhook_subscriptions/{id}\n  method: get\n  operationId: WebhookSubscriptionsController_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhook_subscriptions/{id}\n  method: post\n  operationId: WebhookSubscriptionsController_update\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook_subscriptions/{id}\n  method: delete\n  operationId: WebhookSubscriptionsController_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook_subscriptions/{id}/send_test_event\n  method: post\n  operationId: WebhookSubscriptionsController_sendTestEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/augustus/agentic-access/augustus-agentic-access.yml
summary_line: 68 operations · 36 acting · 2 human-in-the-loop
tags:
- Company
- Fintech
- Payments
- Banking
- Open Banking
- Stablecoins
- Payouts
- Foreign Exchange
- Webhook
---
