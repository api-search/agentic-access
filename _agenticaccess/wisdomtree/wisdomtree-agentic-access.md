---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 31
api_specs:
- filename: wisdomtree-accruals-api-openapi.yml
  format: yaml
  label: WisdomTree Accruals API
  slug: wisdomtree-accruals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wisdomtree/openapi/wisdomtree-accruals-api-openapi.yml
- filename: wisdomtree-dividend-payment-preferences-api-openapi.yml
  format: yaml
  label: WisdomTree Dividend Payment Preferences API
  slug: wisdomtree-dividend-payment-preferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wisdomtree/openapi/wisdomtree-dividend-payment-preferences-api-openapi.yml
- filename: wisdomtree-fund-data-api-openapi.yml
  format: yaml
  label: WisdomTree Fund Data API
  slug: wisdomtree-fund-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wisdomtree/openapi/wisdomtree-fund-data-api-openapi.yml
- filename: wisdomtree-orders-api-openapi.yml
  format: yaml
  label: WisdomTree Orders API
  slug: wisdomtree-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wisdomtree/openapi/wisdomtree-orders-api-openapi.yml
- filename: wisdomtree-organizations-api-openapi.yml
  format: yaml
  label: WisdomTree Organizations API
  slug: wisdomtree-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wisdomtree/openapi/wisdomtree-organizations-api-openapi.yml
- filename: wisdomtree-statements-api-openapi.yml
  format: yaml
  label: WisdomTree Statements API
  slug: wisdomtree-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wisdomtree/openapi/wisdomtree-statements-api-openapi.yml
- filename: wisdomtree-users-api-openapi.yml
  format: yaml
  label: WisdomTree Users API
  slug: wisdomtree-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wisdomtree/openapi/wisdomtree-users-api-openapi.yml
- filename: wisdomtree-wallets-api-openapi.yml
  format: yaml
  label: WisdomTree Wallets API
  slug: wisdomtree-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wisdomtree/openapi/wisdomtree-wallets-api-openapi.yml
consequence_counts:
  physical: 4
  read: 31
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: WisdomTree Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/dividend-payment-preferences/{dpp_guid}/edit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/orders/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/orders/review
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/orders/{order_reference}/notes
operation_count: 40
overview: 'WisdomTree exposes 40 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 31 read, 5 write, and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: WisdomTree
provider_slug: wisdomtree
slug: wisdomtree-agentic-access
source_filename: wisdomtree-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/wisdomtree-accruals-api-openapi.yml, openapi/wisdomtree-dividend-payment-preferences-api-openapi.yml,\n  openapi/wisdomtree-fund-data-api-openapi.yml, openapi/wisdomtree-orders-api-openapi.yml, openapi/wisdomtree-organizations-api-openapi.yml,\n  openapi/wisdomtree-statements-api-openapi.yml, openapi/wisdomtree-users-api-openapi.yml, openapi/wisdomtree-wallets-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 40\n  by_action_class:\n    connected: 31\n    acting: 9\n  by_consequence:\n    read: 31\n    physical: 4\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/accruals/\n  method: get\n  operationId: RetrievesOpenAccruals\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/dividend-payment-preferences/\n  method: get\n  operationId: RetrievesAllDividendPaymentPreferences\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/dividend-payment-preferences/{dpp_guid}\n  method: get\n  operationId: RetrieveDividendPaymentPreferenceDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/dividend-payment-preferences/{dpp_guid}/edit\n  method: post\n  operationId: UpdateDividendPaymentPreferences\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - write\n    audience: null\n   \
  \ token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/dividend-payment-preferences/export\n  method: get\n  operationId: DownloadDividendPaymentPreferencesWorkbook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /funddetails/nav/\n  method: get\n  operationId: getNav\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /funddetails/daily_aggregates/\n  method: get\n  operationId: getDailyAggregates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /funddetails/open_accruals/\n  method:\
  \ get\n  operationId: getOpenAccruals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /funddetails/shares_outstanding/\n  method: get\n  operationId: getSharesOutstanding\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /funddetails/aggregates/\n  method: get\n  operationId: getAggregates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orders/\n  method: post\n  operationId: CreateOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n  \
  \    triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orders/{order_reference}\n  method: get\n  operationId: RetrievesOrderDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orders/{order_reference}/fetch-hash\n  method: post\n  operationId: FetchMissingOrderHashes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - write\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orders/{order_reference}/notes\n  method: post\n  operationId: CreateOrderNote\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/orders/{order_reference}/status\n  method: get\n  operationId: RetrievesOrderStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orders/all\n  method: get\n  operationId: RetrievesAllOrdersForOrg\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orders/deposit_address\n  method: get\n  operationId: RetrievesWisdomTreeDepositAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orders/details/batch\n  method: get\n  operationId: RetrieveMultipleOrderDetails\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orders/export\n  method: get\n  operationId: DownloadOrdersWorkbook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orders/hash/{hash}\n  method: get\n  operationId: RetrieveOrderDetailsByHash\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orders/latest\n  method: get\n  operationId: RetrievesLatestAccessibleOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orders/on-receipt-wallet/\n  method: get\n  operationId: RetrievesWalletAddressForOnReceiptOrder\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orders/order-mapping\n  method: get\n  operationId: RetrieveOrderMapping\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orders/portfolio\n  method: get\n  operationId: RetrieveConnectPortfolioPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orders/portfolio/download\n  method: get\n  operationId: DownloadConnectPortfolioWorkbook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orders/products\n  method:\
  \ get\n  operationId: RetrieveUserInitiatedOrderProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orders/review\n  method: post\n  operationId: ReviewOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/organizations/me\n  method: get\n  operationId: RetrievesCurrentUser'sOrganizationDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/statements/{statement_id}/download\n  method: get\n  operationId:\
  \ DownloadStatementFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/statements/list\n  method: get\n  operationId: RetrieveStatements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/users/me/api-keys\n  method: get\n  operationId: ListCurrentUserAPIKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/users/me/api-keys\n  method: post\n  operationId: CreateCurrentUserAPIKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/users/me/api-keys/{application_id}\n  method: delete\n  operationId: DeleteCurrentUserAPIKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/organizations/{organization_guid}/wallets\n  method: get\n  operationId: RetrievesOrganizationWalletDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/{organization_guid}/wallets\n  method: post\n  operationId: CreatesWallet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n\
  \    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/organizations/{organization_guid}/wallets/{wallet_guid}\n  method: patch\n  operationId: ApprovesWallet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/organizations/me/wallets\n  method: get\n  operationId: RetrievesCurrentUser'sOrganizationWallets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/me/wallets/{wallet_guid}/details\n  method: get\n  operationId: RetrievesCurrentUser'sOrganizationWalletEditDetails\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations/me/wallets/{wallet_guid}/details\n  method: patch\n  operationId: UpdatesCurrentUser'sOrganizationWalletNickname\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/organizations/me/wallets/chains\n  method: get\n  operationId: RetrievesCurrentUser'sOrganizationWalletChains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/wisdomtree/agentic-access/wisdomtree-agentic-access.yml
summary_line: 40 operations · 9 acting
tags:
- Company
- Asset Management
- ETFs
- Tokenization
- Tokenized Funds
- Financial Services
- Fund Data
---
