---
acting_count: 96
action_class_counts:
  acting: 96
  connected: 62
api_specs:
- filename: synci-io-accounts-api-openapi.yml
  format: yaml
  label: Synci Accounts API
  slug: synci-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-accounts-api-openapi.yml
- filename: synci-io-connections-api-openapi.yml
  format: yaml
  label: Synci Connections API
  slug: synci-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-connections-api-openapi.yml
- filename: synci-io-google-sheets-api-openapi.yml
  format: yaml
  label: Synci Google Sheets API
  slug: synci-io-google-sheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-google-sheets-api-openapi.yml
- filename: synci-io-imports-api-openapi.yml
  format: yaml
  label: Synci Imports API
  slug: synci-io-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-imports-api-openapi.yml
- filename: synci-io-institutions-api-openapi.yml
  format: yaml
  label: Synci Institutions API
  slug: synci-io-institutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-institutions-api-openapi.yml
- filename: synci-io-investments-api-openapi.yml
  format: yaml
  label: Synci Investments API
  slug: synci-io-investments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-investments-api-openapi.yml
- filename: synci-io-loans-api-openapi.yml
  format: yaml
  label: Synci Loans API
  slug: synci-io-loans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-loans-api-openapi.yml
- filename: synci-io-lunch-money-api-openapi.yml
  format: yaml
  label: Synci Lunch Money API
  slug: synci-io-lunch-money-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-lunch-money-api-openapi.yml
- filename: synci-io-manual-accounts-api-openapi.yml
  format: yaml
  label: Synci Manual accounts API
  slug: synci-io-manual-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-manual-accounts-api-openapi.yml
- filename: synci-io-notion-api-openapi.yml
  format: yaml
  label: Synci Notion API
  slug: synci-io-notion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-notion-api-openapi.yml
- filename: synci-io-rule-logs-api-openapi.yml
  format: yaml
  label: Synci Rule Logs API
  slug: synci-io-rule-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-rule-logs-api-openapi.yml
- filename: synci-io-rules-api-openapi.yml
  format: yaml
  label: Synci Rules API
  slug: synci-io-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-rules-api-openapi.yml
- filename: synci-io-simplefin-api-openapi.yml
  format: yaml
  label: Synci Simple FIN API
  slug: synci-io-simplefin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-simplefin-api-openapi.yml
- filename: synci-io-transactions-api-openapi.yml
  format: yaml
  label: Synci Transactions API
  slug: synci-io-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-transactions-api-openapi.yml
- filename: synci-io-transfer-links-api-openapi.yml
  format: yaml
  label: Synci Transfer Links API
  slug: synci-io-transfer-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-transfer-links-api-openapi.yml
- filename: synci-io-transfer-logs-api-openapi.yml
  format: yaml
  label: Synci Transfer Logs API
  slug: synci-io-transfer-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-transfer-logs-api-openapi.yml
- filename: synci-io-user-api-openapi.yml
  format: yaml
  label: Synci User API
  slug: synci-io-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-user-api-openapi.yml
- filename: synci-io-webhooks-api-openapi.yml
  format: yaml
  label: Synci Webhooks API
  slug: synci-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-webhooks-api-openapi.yml
- filename: synci-io-ynab-api-openapi.yml
  format: yaml
  label: Synci YNAB API
  slug: synci-io-ynab-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-ynab-api-openapi.yml
consequence_counts:
  physical: 15
  read: 62
  safety-critical: 3
  write: 78
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: Synci Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /destinations/simplefin/connections/{connectionId}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /finance/accounts/{accountId}/reset-config
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /finance/connections/{connectionId}/disable
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /finance/accounts/{accountId}/loan/dismiss-payment-change
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /finance/accounts/{accountId}/trades
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /finance/accounts/{accountId}/trades/{tradeId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /finance/accounts/{accountId}/trades/{tradeId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /rules/suggest
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /rules/{ruleId}/transfer-links/{transferLinkId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /rules/{ruleId}/transfer-links/{transferLinkId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /rules/{ruleId}/transfer-links/{transferLinkId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /transfer-links
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /transfer-links/retry-transfers
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /transfer-links/{transferLinkId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /transfer-links/{transferLinkId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /transfer-links/{transferLinkId}/retry-transfers
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /transfer-logs/undo-bulk
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /transfer-logs/{transferLogId}/undo
operation_count: 158
overview: 'Synci exposes 158 API operations that an AI agent could call, of which 96 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 62 read, 78 write, 15 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Synci
provider_slug: synci-io
slug: synci-io-agentic-access
source_filename: synci-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/synci-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 158\n  by_action_class:\n    connected: 62\n    acting: 96\n  by_consequence:\n    read: 62\n    write: 78\n    safety-critical: 3\n    physical: 15\n  human_in_the_loop_required: 3\noperations:\n- path: /finance/connections\n  method: get\n  operationId: financial.connections.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /finance/connections\n  method: post\n  operationId: financial.connections.store\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finance/connections/{connectionId}\n  method: get\n  operationId: financial.connections.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /finance/connections/{connectionId}\n  method: delete\n  operationId: financial.connections.destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finance/connections/{connectionId}/disable\n  method: put\n  operationId: financial.connections.disable\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /finance/connections/{connectionId}/reauthorize\n  method: put\n  operationId: financial.connections.reauthorize\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finance/connections/{connectionId}/setup/accounts\n  method: put\n  operationId: financial.connections.setup.accounts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n  \
  \    - high-value\n    audit: required\n- path: /finance/connections/{connectionId}/setup/complete\n  method: post\n  operationId: financial.connections.setup.complete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finance/accounts\n  method: get\n  operationId: financial.accounts.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /finance/accounts/{accountId}\n  method: get\n  operationId: financial.accounts.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /finance/accounts/{accountId}\n  method: put\n  operationId: financial.accounts.update\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finance/accounts/{accountId}\n  method: delete\n  operationId: financial.accounts.destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finance/accounts/bulk-delete\n  method: post\n  operationId: financial.accounts.bulk-delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /finance/accounts/{accountId}/sync\n  method: post\n  operationId: financial.accounts.sync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finance/accounts/{accountId}/reset-config\n  method: delete\n  operationId: financial.accounts.reset-config\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /finance/accounts/{accountId}/balances\n  method: get\n  operationId: financial.accounts.balances.index\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /finance/accounts/{accountId}/balances/{balanceId}\n  method: get\n  operationId: financial.accounts.balances.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /finance/accounts/{accountId}/holdings\n  method: get\n  operationId: financial.accounts.holdings.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /finance/accounts/{accountId}/holdings/{holdingId}\n  method: get\n  operationId: financial.accounts.holdings.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /finance/accounts/{accountId}/enrichment-status\n  method: get\n  operationId: financial.accounts.enrichment-status\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /finance/transactions\n  method: get\n  operationId: financial.transactions.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /finance/transactions\n  method: post\n  operationId: financial.transactions.store\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finance/transactions/{transactionId}\n  method: get\n  operationId: financial.transactions.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /finance/transactions/{transactionId}\n  method: put\n  operationId: financial.transactions.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finance/transactions/{transactionId}\n  method: delete\n  operationId: financial.transactions.destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finance/transactions/bulk-delete\n  method: post\n  operationId: financial.transactions.bulk-delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n \
  \   token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finance/transactions/{transactionId}/pairing-candidates\n  method: get\n  operationId: financial.transactions.pairing-candidates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /finance/accounts/manual\n  method: post\n  operationId: financial.accounts.manual.store\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finance/accounts/{accountId}/loan\n  method: put\n  operationId: financial.accounts.loan.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finance/accounts/{accountId}/loan/rate-periods\n  method: post\n  operationId: financial.accounts.loan.rate-periods.store\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finance/accounts/{accountId}/loan/rate-periods/{effectiveFrom}\n  method: delete\n  operationId: financial.accounts.loan.rate-periods.destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /finance/accounts/{accountId}/loan/checkpoints\n  method: post\n  operationId: financial.accounts.loan.checkpoints.store\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finance/accounts/{accountId}/loan/dismiss-payment-change\n  method: post\n  operationId: financial.accounts.loan.dismiss-payment-change\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finance/accounts/{accountId}/loan/candidate-payments\n  method:\
  \ get\n  operationId: financial.accounts.loan.candidate-payments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /finance/accounts/{accountId}/loan/balance\n  method: get\n  operationId: financial.accounts.loan.balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /finance/accounts/{accountId}/balance\n  method: get\n  operationId: financial.accounts.balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /finance/accounts/{accountId}/balance-checkpoints\n  method: post\n  operationId: financial.accounts.balance-checkpoints.store\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finance/accounts/{accountId}/positions\n  method: get\n  operationId: financial.accounts.positions.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /finance/accounts/{accountId}/positions\n  method: post\n  operationId: financial.accounts.positions.store\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finance/accounts/{accountId}/investment\n  method: put\n  operationId: financial.accounts.investment.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finance/accounts/{accountId}/investment/rebuild-history\n  method: post\n  operationId: financial.accounts.investment.rebuild-history\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finance/accounts/{accountId}/positions/{positionId}\n  method: put\n  operationId: financial.accounts.positions.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /finance/accounts/{accountId}/positions/{positionId}\n  method: delete\n  operationId: financial.accounts.positions.destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finance/accounts/{accountId}/trades\n  method: post\n  operationId: financial.accounts.trades.store\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finance/accounts/{accountId}/trades/{tradeId}\n  method: put\n  operationId: financial.accounts.trades.update\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finance/accounts/{accountId}/trades/{tradeId}\n  method: delete\n  operationId: financial.accounts.trades.destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finance/securities/search\n  method: get\n  operationId: securities.search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /finance/securities/filters\n  method: get\n  operationId: securities.filters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /finance/securities/resolve\n  method: post\n  operationId: securities.resolve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finance/accounts/{accountId}/imports\n  method: get\n  operationId: financial.accounts.imports.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /finance/accounts/{accountId}/imports\n  method: post\n  operationId: financial.accounts.imports.store\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finance/accounts/{accountId}/imports/{importId}\n  method: get\n  operationId: financial.accounts.imports.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /finance/accounts/{accountId}/imports/{importId}\n  method: delete\n  operationId: financial.accounts.imports.destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finance/accounts/{accountId}/imports/{importId}/rows\n  method: get\n  operationId:\
  \ financial.accounts.imports.rows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /finance/accounts/{accountId}/imports/{importId}/mapping\n  method: put\n  operationId: financial.accounts.imports.mapping.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finance/accounts/{accountId}/imports/{importId}/commit\n  method: post\n  operationId: financial.accounts.imports.commit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /finance/accounts/{accountId}/imports/{importId}/undo\n  method: post\n  operationId: financial.accounts.imports.undo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /finance/institutions/countries\n  method: get\n  operationId: financial.institutions.countries.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /finance/institutions\n  method: get\n  operationId: financial.institutions.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /finance/institutions/{institutionId}\n  method: get\n  operationId: financial.institutions.show\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /destinations/ynab/connections\n  method: get\n  operationId: destinations.ynab.connections.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /destinations/ynab/connections\n  method: post\n  operationId: destinations.ynab.connections.connect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /destinations/ynab/connections/{connectionId}\n  method: get\n  operationId: destinations.ynab.connections.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /destinations/ynab/connections/{connectionId}\n  method: delete\n  operationId: destinations.ynab.connections.destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /destinations/ynab/connections/{connectionId}\n  method: put\n  operationId: destinations.ynab.connections.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /destinations/ynab/connections/{connectionId}/refresh\n  method: post\n  operationId: destinations.ynab.connections.refresh\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /destinations/ynab/connections/{connectionId}/budgets\n  method: get\n  operationId: destinations.ynab.budgets.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /destinations/ynab/connections/{connectionId}/budgets/{budgetId}\n  method: get\n  operationId: destinations.ynab.budgets.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /destinations/ynab/connections/{connectionId}/budgets/{budgetId}\n  method: delete\n  operationId: destinations.ynab.budgets.destroy\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /destinations/ynab/connections/{connectionId}/budgets/{budgetId}\n  method: put\n  operationId: destinations.ynab.budgets.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /destinations/ynab/connections/{connectionId}/budgets/{budgetId}/accounts\n  method: get\n  operationId: destinations.ynab.budgets.accounts.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /destinations/ynab/connections/{connectionId}/budgets/{budgetId}/accounts\n\
  \  method: post\n  operationId: destinations.ynab.budgets.accounts.store\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /destinations/ynab/connections/{connectionId}/budgets/{budgetId}/accounts/{budgetAccountId}\n  method: get\n  operationId: destinations.ynab.budgets.accounts.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /destinations/ynab/connections/{connectionId}/budgets/{budgetId}/accounts/{budgetAccountId}\n  method: delete\n  operationId: destinations.ynab.budgets.accounts.destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /destinations/lunch-money/connections\n  method: get\n  operationId: destinations.lunch-money.connections.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /destinations/lunch-money/connections\n  method: post\n  operationId: destinations.lunch-money.connections.connect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /destinations/lunch-money/connections/{connectionId}\n  method: get\n  operationId: destinations.lunch-money.connections.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /destinations/lunch-money/connections/{connectionId}\n  method: delete\n  operationId: destinations.lunch-money.connections.destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /destinations/lunch-money/connections/{connectionId}\n  method: put\n  operationId: destinations.lunch-money.connections.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /destinations/lunch-money/connections/{connectionId}/refresh\n  method: post\n  operationId: destinations.lunch-money.connections.refresh\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /destinations/lunch-money/connections/{connectionId}/accounts\n  method: get\n  operationId: destinations.lunch-money.connections.accounts.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /destinations/lunch-money/connections/{connectionId}/accounts\n  method: post\n  operationId: destinations.lunch-money.connections.accounts.store\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /destinations/lunch-money/connections/{connectionId}/accounts/{accountId}\n  method: get\n  operationId: destinations.lunch-money.connections.accounts.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /destinations/lunch-money/connections/{connectionId}/accounts/{accountId}\n  method: delete\n  operationId: destinations.lunch-money.connections.accounts.destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /destinations/google-sheets/connections\n  method: get\n  operationId: destinations.google-sheets.connections.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /destinations/google-sheets/connections\n  method: post\n  operationId: destinations.google-sheets.connections.connect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /destinations/google-sheets/connections/{connectionId}\n  method: get\n  operationId: destinations.google-sheets.connections.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /destinations/google-sheets/connections/{connectionId}\n  method: delete\n  operationId: destinations.google-sheets.connections.destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /destinations/google-sheets/connections/{connectionId}\n  method: put\n  operationId: destinations.google-sheets.connections.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /destinations/google-sheets/connections/{connectionId}/refresh\n  method: post\n  operationId: destinations.google-sheets.connections.refresh\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n-\
  \ path: /destinations/google-sheets/connections/{connectionId}/sheets\n  method: get\n  operationId: destinations.google-sheets.connections.sheets.index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /destinations/google-sheets/connections/{connectionId}/sheets\n  method: post\n  operationId: destinations.google-sheets.connections.sheets.store\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /destinations/google-sheets/connections/{connectionId}/sheets/{sheetId}\n  method: get\n  operationId: destinations.google-sheets.connections.sheets.show\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /destinations/google-sheets/connections/{connectionId}/sheets/{sheetId}\n  method: put\n  operationId: destinations.google-sheets.connections.sheets.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /destinations/google-sheets/connections/{connectionId}/sheets/{sheetId}\n  method: delete\n  operationId: destinations.google-sheets.connections.sheets.destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (52 KB total) ---\n# Full source: https://artifacts.apis.io/synci-io/agentic-access/synci-io-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/synci-io/agentic-access/synci-io-agentic-access.yml
summary_line: 158 operations · 96 acting · 3 human-in-the-loop
tags:
- Company
- Fintech
- Banking
- Artificial Intelligence
- Integration
---
