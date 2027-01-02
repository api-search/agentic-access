---
acting_count: 23
action_class_counts:
  acting: 23
  connected: 45
api_specs:
- filename: finatic-dev-account-grants-api-openapi.yml
  format: yaml
  label: Finatic Account Grants API
  slug: finatic-dev-account-grants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finatic-dev/openapi/finatic-dev-account-grants-api-openapi.yml
- filename: finatic-dev-accounts-api-openapi.yml
  format: yaml
  label: Finatic Accounts API
  slug: finatic-dev-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finatic-dev/openapi/finatic-dev-accounts-api-openapi.yml
- filename: finatic-dev-integrations-api-openapi.yml
  format: yaml
  label: Finatic Integrations API
  slug: finatic-dev-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finatic-dev/openapi/finatic-dev-integrations-api-openapi.yml
- filename: finatic-dev-market-data-api-openapi.yml
  format: yaml
  label: Finatic Market Data API
  slug: finatic-dev-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finatic-dev/openapi/finatic-dev-market-data-api-openapi.yml
- filename: finatic-dev-portal-api-openapi.yml
  format: yaml
  label: Finatic Portal API
  slug: finatic-dev-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finatic-dev/openapi/finatic-dev-portal-api-openapi.yml
- filename: finatic-dev-realtime-api-openapi.yml
  format: yaml
  label: Finatic Realtime API
  slug: finatic-dev-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finatic-dev/openapi/finatic-dev-realtime-api-openapi.yml
- filename: finatic-dev-session-api-openapi.yml
  format: yaml
  label: Finatic Session API
  slug: finatic-dev-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finatic-dev/openapi/finatic-dev-session-api-openapi.yml
- filename: finatic-dev-sessions-api-openapi.yml
  format: yaml
  label: Finatic Sessions API
  slug: finatic-dev-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finatic-dev/openapi/finatic-dev-sessions-api-openapi.yml
- filename: finatic-dev-user-lifecycle-api-openapi.yml
  format: yaml
  label: Finatic User Lifecycle API
  slug: finatic-dev-user-lifecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finatic-dev/openapi/finatic-dev-user-lifecycle-api-openapi.yml
- filename: finatic-dev-webhooks-api-openapi.yml
  format: yaml
  label: Finatic Webhooks API
  slug: finatic-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finatic-dev/openapi/finatic-dev-webhooks-api-openapi.yml
consequence_counts:
  physical: 3
  read: 45
  safety-critical: 3
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: Finatic Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/account-grants/batch-revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/account-grants/{grantId}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/webhooks/subscriptions/{subscriptionId}/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/accounts/{accountId}/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /api/v1/accounts/{accountId}/orders/{orderId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /api/v1/accounts/{accountId}/orders/{orderId}
operation_count: 68
overview: 'Finatic exposes 68 API operations that an AI agent could call, of which 23 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 45 read, 17 write, 3 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Finatic
provider_slug: finatic-dev
slug: finatic-dev-agentic-access
source_filename: finatic-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/finatic-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 68\n  by_action_class:\n    connected: 45\n    acting: 23\n  by_consequence:\n    read: 45\n    safety-critical: 3\n    write: 17\n    physical: 3\n  human_in_the_loop_required: 3\noperations:\n- path: /api/v1/account-grants\n  method: get\n  operationId: finaticV1GetAccountGrants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/account-grants/batch-revoke\n  method: post\n  operationId: finaticV1PostAccountGrantsBatchRevoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/account-grants/{grantId}\n  method: get\n  operationId: finaticV1GetAccountGrantsGrantId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/account-grants/{grantId}\n  method: patch\n  operationId: finaticV1PatchAccountGrantsGrantId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/account-grants/{grantId}/revoke\n  method: post\n  operationId: finaticV1PostAccountGrantsGrantIdRevoke\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/accounts\n  method: get\n  operationId: finaticV1GetAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/allocation\n  method: get\n  operationId: finaticV1GetAccountsAllocation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/analytics/behavior\n  method: get\n  operationId: finaticV1GetAccountsAnalyticsBehavior\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/accounts/analytics/concentration\n  method: get\n  operationId: finaticV1GetAccountsAnalyticsConcentration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/analytics/risk-adjusted\n  method: get\n  operationId: finaticV1GetAccountsAnalyticsRiskAdjusted\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/history\n  method: get\n  operationId: finaticV1GetAccountsHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/realized-pnl\n  method: get\n  operationId: finaticV1GetAccountsRealizedPnl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{accountId}\n  method: get\n  operationId: finaticV1GetAccountsAccountId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{accountId}/allocation\n  method: get\n  operationId: finaticV1GetAccountsAccountIdAllocation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{accountId}/analytics/behavior\n  method: get\n  operationId: finaticV1GetAccountsAccountIdAnalyticsBehavior\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{accountId}/analytics/concentration\n  method: get\n  operationId: finaticV1GetAccountsAccountIdAnalyticsConcentration\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{accountId}/analytics/risk-adjusted\n  method: get\n  operationId: finaticV1GetAccountsAccountIdAnalyticsRiskAdjusted\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{accountId}/balances\n  method: get\n  operationId: finaticV1GetAccountsAccountIdBalances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{accountId}/fills\n  method: get\n  operationId: finaticV1GetAccountsAccountIdFills\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{accountId}/history\n  method: get\n  operationId:\
  \ finaticV1GetAccountsAccountIdHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{accountId}/holdings\n  method: get\n  operationId: finaticV1GetAccountsAccountIdHoldings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{accountId}/holdings/changes\n  method: get\n  operationId: finaticV1GetAccountsAccountIdHoldingsChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{accountId}/order-schemas\n  method: get\n  operationId: finaticV1GetAccountsAccountIdOrderSchemas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1/accounts/{accountId}/orders\n  method: get\n  operationId: finaticV1GetAccountsAccountIdOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{accountId}/orders\n  method: post\n  operationId: finaticV1PostAccountsAccountIdOrders\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/accounts/{accountId}/orders/{orderId}\n  method: delete\n  operationId: finaticV1DeleteAccountsAccountIdOrdersOrderId\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n\
  \      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/accounts/{accountId}/orders/{orderId}\n  method: get\n  operationId: finaticV1GetAccountsAccountIdOrdersOrderId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{accountId}/orders/{orderId}\n  method: patch\n  operationId: finaticV1PatchAccountsAccountIdOrdersOrderId\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/accounts/{accountId}/orders/{orderId}/events\n  method: get\n  operationId: finaticV1GetAccountsAccountIdOrdersOrderIdEvents\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{accountId}/orders/{orderId}/fills\n  method: get\n  operationId: finaticV1GetAccountsAccountIdOrdersOrderIdFills\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{accountId}/positions\n  method: get\n  operationId: finaticV1GetAccountsAccountIdPositions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{accountId}/positions/{position_id}/do-not-exercise\n  method: post\n  operationId: finaticV1PostAccountsAccountIdPositionsPositionIdDoNotExercise\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n   \
  \   max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/accounts/{accountId}/positions/{position_id}/exercise\n  method: post\n  operationId: finaticV1PostAccountsAccountIdPositionsPositionIdExercise\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/accounts/{accountId}/realized-pnl\n  method: get\n  operationId: finaticV1GetAccountsAccountIdRealizedPnl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{accountId}/risk-status\n  method: get\n  operationId: finaticV1GetAccountsAccountIdRiskStatus\n  x-agentic-access:\n \
  \   action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{accountId}/transactions\n  method: get\n  operationId: finaticV1GetAccountsAccountIdTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/integrations\n  method: get\n  operationId: finaticV1GetIntegrations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/integrations/{broker}/order-schema\n  method: get\n  operationId: finaticV1GetIntegrationsBrokerOrderSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/market-data/availability\n  method: get\n  operationId: finaticV1GetMarketDataAvailability\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/market-data/availability/connections/{connection_id}\n  method: get\n  operationId: finaticV1GetMarketDataAvailabilityConnectionsConnectionId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/market-data/bars\n  method: get\n  operationId: finaticV1GetMarketDataBars\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/market-data/quotes\n  method: get\n  operationId: finaticV1GetMarketDataQuotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/market-data/sources\n  method: get\n  operationId: finaticV1GetMarketDataSources\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/portal/reauth-notification-opt-out\n  method: post\n  operationId: finaticV1PostPortalReauthNotificationOptOut\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/realtime/ticket\n  method: post\n  operationId: finaticV1PostRealtimeTicket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/session/init\n  method: post\n  operationId: finaticV1PostSessionInit\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/session/portal\n  method: get\n  operationId: finaticV1GetSessionPortal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/session/start\n  method: post\n  operationId: finaticV1PostSessionStart\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/session/{sessionId}/user\n  method: get\n  operationId: finaticV1GetSessionSessionIdUser\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sessions\n  method: post\n  operationId: finaticV1PostSessions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sessions/connect-links\n  method: post\n  operationId: finaticV1PostSessionsConnectLinks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sessions/{sessionId}\n  method: get\n  operationId: finaticV1GetSessionsSessionId\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sessions/{sessionId}/portal-links\n  method: post\n  operationId: finaticV1PostSessionsSessionIdPortalLinks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/sessions/{sessionId}/sync-status\n  method: get\n  operationId: finaticV1GetSessionsSessionIdSyncStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sessions/{sessionId}/user\n  method: get\n  operationId: finaticV1GetSessionsSessionIdUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /api/v1/users/{userId}/broker-connections/offboarding\n  method: post\n  operationId: finaticV1PostUsersUserIdBrokerConnectionsOffboarding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/users/{userId}/offboarding\n  method: post\n  operationId: finaticV1PostUsersUserIdOffboarding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/catalog\n  method: get\n  operationId: finaticV1GetWebhooksCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/payload-schema\n  method: get\n  operationId: finaticV1GetWebhooksPayloadSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/subscriptions\n  method: get\n  operationId: finaticV1GetWebhooksSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/subscriptions\n  method: post\n  operationId: finaticV1PostWebhooksSubscriptions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/subscriptions/{subscriptionId}\n\
  \  method: patch\n  operationId: finaticV1PatchWebhooksSubscriptionsSubscriptionId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/subscriptions/{subscriptionId}/redeliveries\n  method: get\n  operationId: finaticV1GetWebhooksSubscriptionsSubscriptionIdRedeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/subscriptions/{subscriptionId}/redeliveries\n  method: post\n  operationId: finaticV1PostWebhooksSubscriptionsSubscriptionIdRedeliveries\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/subscriptions/{subscriptionId}/redeliveries/{redelivery_id}\n  method: get\n  operationId: finaticV1GetWebhooksSubscriptionsSubscriptionIdRedeliveriesRedeliveryId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/subscriptions/{subscriptionId}/resume\n  method: post\n  operationId: finaticV1PostWebhooksSubscriptionsSubscriptionIdResume\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/subscriptions/{subscriptionId}/revoke\n  method: post\n  operationId: finaticV1PostWebhooksSubscriptionsSubscriptionIdRevoke\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/webhooks/subscriptions/{subscriptionId}/rotate-secret\n  method: post\n  operationId: finaticV1PostWebhooksSubscriptionsSubscriptionIdRotateSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/finatic-dev/agentic-access/finatic-dev-agentic-access.yml
summary_line: 68 operations · 23 acting · 3 human-in-the-loop
tags:
- Company
- Brokerage
- Fintech
- Trading
---
