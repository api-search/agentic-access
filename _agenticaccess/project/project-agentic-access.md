---
acting_count: 27
action_class_counts:
  acting: 27
  connected: 17
api_specs:
- filename: project-account-api-openapi.yml
  format: yaml
  label: Project Ø Account API
  slug: project-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/project/openapi/project-account-api-openapi.yml
- filename: project-activity-api-openapi.yml
  format: yaml
  label: Project Ø Activity API
  slug: project-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/project/openapi/project-activity-api-openapi.yml
- filename: project-banks-api-openapi.yml
  format: yaml
  label: Project Ø Banks API
  slug: project-banks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/project/openapi/project-banks-api-openapi.yml
- filename: project-get-started-api-openapi.yml
  format: yaml
  label: Project Ø Get Started API
  slug: project-get-started-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/project/openapi/project-get-started-api-openapi.yml
- filename: project-health-api-openapi.yml
  format: yaml
  label: Project Ø Health API
  slug: project-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/project/openapi/project-health-api-openapi.yml
- filename: project-history-api-openapi.yml
  format: yaml
  label: Project Ø History API
  slug: project-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/project/openapi/project-history-api-openapi.yml
- filename: project-notifications-api-openapi.yml
  format: yaml
  label: Project Ø Notifications API
  slug: project-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/project/openapi/project-notifications-api-openapi.yml
- filename: project-strategies-api-openapi.yml
  format: yaml
  label: Project Ø Strategies API
  slug: project-strategies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/project/openapi/project-strategies-api-openapi.yml
- filename: project-summary-api-openapi.yml
  format: yaml
  label: Project Ø Summary API
  slug: project-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/project/openapi/project-summary-api-openapi.yml
- filename: project-tx-api-openapi.yml
  format: yaml
  label: Project Ø Tx API
  slug: project-tx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/project/openapi/project-tx-api-openapi.yml
- filename: project-vaults-api-openapi.yml
  format: yaml
  label: Project Ø Vaults API
  slug: project-vaults-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/project/openapi/project-vaults-api-openapi.yml
- filename: project-wallet-api-openapi.yml
  format: yaml
  label: Project Ø Wallet API
  slug: project-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/project/openapi/project-wallet-api-openapi.yml
consequence_counts:
  physical: 6
  read: 17
  safety-critical: 3
  write: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: Project Ø Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/notifications/alerts/{rule_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/notifications/alerts/{rule_id}/disable
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/tx/order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/notifications/delivery/telegram/link
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/tx/close-position
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/tx/deposit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/tx/loop
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/tx/vault
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/tx/withdraw
operation_count: 44
overview: 'Project Ø exposes 44 API operations that an AI agent could call, of which 27 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read, 18 write, 6 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Project Ø
provider_slug: project
slug: project-agentic-access
source_filename: project-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/project-agent-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 44\n  by_action_class:\n    connected: 17\n    acting: 27\n  by_consequence:\n    read: 17\n    write: 18\n    physical: 6\n    safety-critical: 3\n  human_in_the_loop_required: 3\noperations:\n- path: /v1/banks\n  method: get\n  operationId: getBanks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/get-started\n  method: get\n  operationId: getStarted\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/strategies\n  method: get\n  operationId: getStrategies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/wallet/{address}\n  method: get\n  operationId: getWallet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vaults\n  method: get\n  operationId: getVaults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/history/account/{address}\n  method: get\n  operationId: getAccountHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/history/market\n  method: get\n  operationId: getMarketHistory\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/history/strategy\n  method: get\n  operationId: getStrategyHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/{address}\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health/{account}\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/summary/{address}\n  method: get\n  operationId: getSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/activity/{authority}\n\
  \  method: get\n  operationId: getActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tx/create-account\n  method: post\n  operationId: buildCreateAccountTx\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tx/deposit\n  method: post\n  operationId: buildDepositTx\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tx/borrow\n  method: post\n  operationId:\
  \ buildBorrowTx\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tx/withdraw\n  method: post\n  operationId: buildWithdrawTx\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tx/repay\n  method: post\n  operationId: buildRepayTx\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/tx/loop\n  method: post\n  operationId: buildLoopTx\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tx/close-position\n  method: post\n  operationId: buildClosePositionTx\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tx/swap-collateral\n  method: post\n  operationId: buildSwapCollateralTx\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tx/swap-debt\n  method: post\n  operationId: buildSwapDebtTx\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tx/swap\n  method: post\n  operationId: buildWalletSwapTx\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tx/vault\n  method: post\n  operationId: buildVaultTx\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tx/order\n  method: post\n  operationId: buildOrderTx\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/tx/simulate\n  method: post\n  operationId: simulateTxs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n \
  \     - high-value\n    audit: required\n- path: /v1/tx/submit\n  method: post\n  operationId: submitSignedTxs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/notifications/sign-in\n  method: get\n  operationId: getNotificationsSignIn\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/notifications/session\n  method: post\n  operationId: createNotificationsSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/notifications\n  method: get\n  operationId: getNotifications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/notifications/read-all\n  method: post\n  operationId: markAllNotificationsRead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/notifications/{notification_id}/read\n  method: post\n  operationId: markNotificationRead\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/notifications/{notification_id}\n\
  \  method: delete\n  operationId: deleteNotification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/notifications/alerts\n  method: get\n  operationId: getNotificationAlerts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/notifications/alerts\n  method: post\n  operationId: createNotificationAlert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/notifications/alerts/preview\n  method: post\n  operationId:\
  \ previewNotificationAlert\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/notifications/alerts/{rule_id}\n  method: patch\n  operationId: updateNotificationAlert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/notifications/alerts/{rule_id}\n  method: delete\n  operationId: deleteNotificationAlert\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/notifications/alerts/{rule_id}/enable\n\
  \  method: post\n  operationId: enableNotificationAlert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/notifications/alerts/{rule_id}/disable\n  method: post\n  operationId: disableNotificationAlert\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/notifications/delivery\n  method: get\n  operationId: getNotificationDelivery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/notifications/delivery/telegram/link\n  method: post\n  operationId: linkNotificationTelegram\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/notifications/delivery/email/request\n  method: post\n  operationId: requestNotificationEmailCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/notifications/delivery/email/verify\n  method: post\n  operationId: verifyNotificationEmailCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/notifications/delivery/{channel}/unlink\n  method: post\n  operationId: unlinkNotificationChannel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/project/agentic-access/project-agentic-access.yml
summary_line: 44 operations · 27 acting · 3 human-in-the-loop
tags:
- Company
- DeFi
- Solana
- Lending
- Borrowing
- Prime Brokerage
- Cryptocurrency
- MCP
- x402
- Agents
---
