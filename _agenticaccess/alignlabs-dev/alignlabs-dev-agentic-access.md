---
acting_count: 29
action_class_counts:
  acting: 29
  connected: 25
api_specs:
- filename: alignlabs-dev-accounts-api-api-openapi.yml
  format: yaml
  label: Align Accounts API
  slug: alignlabs-dev-accounts-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-accounts-api-api-openapi.yml
- filename: alignlabs-dev-cross-chain-transfers-api-api-openapi.yml
  format: yaml
  label: Align Cross Chain Transfers API
  slug: alignlabs-dev-cross-chain-transfers-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-cross-chain-transfers-api-api-openapi.yml
- filename: alignlabs-dev-customers-api-api-openapi.yml
  format: yaml
  label: Align Customers API
  slug: alignlabs-dev-customers-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-customers-api-api-openapi.yml
- filename: alignlabs-dev-developer-api-api-openapi.yml
  format: yaml
  label: Align Developer API
  slug: alignlabs-dev-developer-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-developer-api-api-openapi.yml
- filename: alignlabs-dev-eligibility-api-openapi.yml
  format: yaml
  label: Align Eligibility API
  slug: alignlabs-dev-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-eligibility-api-openapi.yml
- filename: alignlabs-dev-external-accounts-api-api-openapi.yml
  format: yaml
  label: Align External Accounts API
  slug: alignlabs-dev-external-accounts-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-external-accounts-api-api-openapi.yml
- filename: alignlabs-dev-files-api-api-openapi.yml
  format: yaml
  label: Align Files API
  slug: alignlabs-dev-files-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-files-api-api-openapi.yml
- filename: alignlabs-dev-offramp-api-api-openapi.yml
  format: yaml
  label: Align Offramp API
  slug: alignlabs-dev-offramp-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-offramp-api-api-openapi.yml
- filename: alignlabs-dev-onramp-api-api-openapi.yml
  format: yaml
  label: Align Onramp API
  slug: alignlabs-dev-onramp-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-onramp-api-api-openapi.yml
- filename: alignlabs-dev-stablecoin-cost-index-api-openapi.yml
  format: yaml
  label: Align Stablecoin Cost Index API
  slug: alignlabs-dev-stablecoin-cost-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-stablecoin-cost-index-api-openapi.yml
- filename: alignlabs-dev-stablecoin-fees-api-openapi.yml
  format: yaml
  label: Align Stablecoin Fees API
  slug: alignlabs-dev-stablecoin-fees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-stablecoin-fees-api-openapi.yml
- filename: alignlabs-dev-virtual-accounts-api-api-openapi.yml
  format: yaml
  label: Align Virtual Accounts API
  slug: alignlabs-dev-virtual-accounts-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-virtual-accounts-api-api-openapi.yml
consequence_counts:
  physical: 12
  read: 25
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Align Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0/customers/{customer_id}/accounts/{account_id}/transactions/quote
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0/customers/{customer_id}/cross-chain-transfer/permanent-route-address
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0/customers/{customer_id}/cross-chain-transfer/quote
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0/customers/{customer_id}/cross-chain-transfer/quote/{quote_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0/customers/{customer_id}/cross-chain-transfer/{transfer_id}/complete
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0/customers/{customer_id}/offramp-transfer/quote
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0/customers/{customer_id}/offramp-transfer/quote/{quote_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0/customers/{customer_id}/offramp-transfer/simulate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0/customers/{customer_id}/offramp-transfer/{transfer_id}/complete
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0/customers/{customer_id}/onramp-transfer/quote
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0/customers/{customer_id}/onramp-transfer/quote/{quote_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0/customers/{customer_id}/onramp-transfer/simulate
operation_count: 54
overview: 'Align exposes 54 API operations that an AI agent could call, of which 29 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read, 17 write, and 12 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Align
provider_slug: alignlabs-dev
slug: alignlabs-dev-agentic-access
source_filename: alignlabs-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/alignlabs-dev-align-api-openapi.yml, openapi/alignlabs-dev-open-data-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 54\n  by_action_class:\n    acting: 29\n    connected: 25\n  by_consequence:\n    write: 17\n    read: 25\n    physical: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /v0/customers/{customer_id}/accounts\n  method: post\n  operationId: createAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/customers/{customer_id}/accounts\n\
  \  method: get\n  operationId: getAllAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/customers/{customer_id}/accounts/{account_id}/transactions/quote\n  method: post\n  operationId: createTransactionQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/customers/{customer_id}/accounts/{account_id}/transactions\n  method: post\n  operationId: createTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n \
  \     - abnormal\n      - high-value\n    audit: required\n- path: /v0/customers/{customer_id}/accounts/{account_id}/transactions\n  method: get\n  operationId: getAccountTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/customers/{customer_id}/accounts/{account_id}\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/customers/{customer_id}/accounts/transactions\n  method: get\n  operationId: getAllTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/customers/{customer_id}/accounts/{account_id}/transactions/{transaction_id}\n  method: get\n  operationId: getTransaction\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/customers/{customer_id}/accounts/simulate\n  method: post\n  operationId: simulateSandboxAccounts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/cases/{case_id}/comments\n  method: post\n  operationId: addCaseComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/cases\n  method: get\n  operationId: getAllCases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/cases/{case_id}\n  method: get\n  operationId: getCase\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/customers/{customer_id}/cross-chain-transfer/{transfer_id}/complete\n  method: post\n  operationId: completeCrossChainTransfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/customers/{customer_id}/cross-chain-transfer/quote/{quote_id}\n  method: post\n  operationId: createCrossChainTransferFromQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/customers/{customer_id}/cross-chain-transfer/permanent-route-address\n  method: post\n  operationId: createPermanentRouteAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/customers/{customer_id}/cross-chain-transfer/quote\n  method: post\n  operationId: createQuoteCrossChainTransfers\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n    \
  \  purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/customers/{customer_id}/cross-chain-transfer/permanent-route-address/list\n  method: get\n  operationId: getAllPermanentRouteAddresses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/customers/{customer_id}/cross-chain-transfer/{transfer_id}\n  method: get\n  operationId: getCrossChainTransfer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/customers/{customer_id}/cross-chain-transfer/permanent-route-address/{address_id}\n  method: get\n  operationId: getPermanentRouteAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v0/customers\n  method: post\n  operationId: createCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/customers\n  method: get\n  operationId: fetchCustomers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/customers/{customer_id}/kycs\n  method: post\n  operationId: createKycSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/customers/{customer_id}/wallet-ownership\n\
  \  method: post\n  operationId: createWalletOwnershipVerificationLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/customers/{customer_id}\n  method: get\n  operationId: getCustomer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/customers/{customer_id}\n  method: put\n  operationId: updateCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/customers/simulate\n  method: post\n  operationId: simulateSandboxCustomers\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/developer/fees\n  method: get\n  operationId: getDeveloperFees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/developer/fees\n  method: put\n  operationId: updateDeveloperFees\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/customers/{customer_id}/external-accounts\n  method: post\n  operationId: createExternalAccount\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/customers/{customer_id}/external-accounts\n  method: get\n  operationId: getAllExternalAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/files\n  method: post\n  operationId: uploadFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/customers/{customer_id}/offramp-transfer/{transfer_id}/complete\n  method: post\n  operationId: completeOfframpTransfer\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/customers/{customer_id}/offramp-transfer/quote\n  method: post\n  operationId: createQuoteOfframpTransfers\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/customers/{customer_id}/offramp-transfer/quote/{quote_id}\n  method: post\n  operationId: createTransferFromQuoteOfframpTransfers\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/customers/{customer_id}/offramp-transfer\n  method: get\n  operationId: getAllOfframpTransfers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/customers/{customer_id}/offramp-transfer/{transfer_id}\n  method: get\n  operationId: getOfframpTransfer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/customers/{customer_id}/offramp-transfer/simulate\n  method: post\n  operationId: simulateSandboxOfframpTransfers\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n  \
  \    max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/customers/{customer_id}/onramp-transfer/quote\n  method: post\n  operationId: createQuoteOnrampTransfers\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/customers/{customer_id}/onramp-transfer/quote/{quote_id}\n  method: post\n  operationId: createTransferFromQuoteOnrampTransfers\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/customers/{customer_id}/onramp-transfer\n  method: get\n  operationId: getAllOnrampTransfers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/customers/{customer_id}/onramp-transfer/{transfer_id}\n  method: get\n  operationId: getOnrampTransfer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/customers/{customer_id}/onramp-transfer/simulate\n  method: post\n  operationId: simulateSandboxOnrampTransfers\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/customers/{customer_id}/virtual-account\n  method: post\n  operationId: createVirtualAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/customers/{customer_id}/virtual-account\n  method: get\n  operationId: getAllVirtualAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/customers/{customer_id}/virtual-account/{virtual_account_id}/history\n  method: get\n  operationId: getVirtualAccountHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v0/customers/{customer_id}/virtual-account/{virtual_account_id}\n  method: get\n  operationId: getVirtualAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/customers/{customer_id}/virtual-account/{virtual_account_id}\n  method: put\n  operationId: updateVirtualAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/customers/{customerId}/virtual-account/simulate\n  method: post\n  operationId: simulateSandboxVirtualAccounts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v0/webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/webhooks\n  method: get\n  operationId: getAllWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/webhooks/{webhookId}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/stablecoin-fees\n\
  \  method: get\n  operationId: getStablecoinFees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stablecoin-cost-index\n  method: get\n  operationId: getStablecoinCostIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/eligibility\n  method: get\n  operationId: checkEligibility\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/alignlabs-dev/agentic-access/alignlabs-dev-agentic-access.yml
summary_line: 54 operations · 29 acting
tags:
- Company
- Payments
- Stablecoins
- Cross-Border Payments
- Virtual Accounts
- On-Ramp
- Off-Ramp
- Fintech
- MCP
---
