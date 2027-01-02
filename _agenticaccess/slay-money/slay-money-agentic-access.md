---
acting_count: 27
action_class_counts:
  acting: 27
  connected: 42
api_specs:
- filename: slay-money-account-api-openapi.yml
  format: yaml
  label: Slay Money Account API
  slug: slay-money-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slay-money/openapi/slay-money-account-api-openapi.yml
- filename: slay-money-deposits-api-openapi.yml
  format: yaml
  label: Slay Money Deposits API
  slug: slay-money-deposits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slay-money/openapi/slay-money-deposits-api-openapi.yml
- filename: slay-money-identity-provider-api-openapi.yml
  format: yaml
  label: Slay Money Identity provider API
  slug: slay-money-identity-provider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slay-money/openapi/slay-money-identity-provider-api-openapi.yml
- filename: slay-money-market-data-api-openapi.yml
  format: yaml
  label: Slay Money Market data API
  slug: slay-money-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slay-money/openapi/slay-money-market-data-api-openapi.yml
- filename: slay-money-markets-api-openapi.yml
  format: yaml
  label: Slay Money Markets API
  slug: slay-money-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slay-money/openapi/slay-money-markets-api-openapi.yml
- filename: slay-money-platform-api-openapi.yml
  format: yaml
  label: Slay Money Platform API
  slug: slay-money-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slay-money/openapi/slay-money-platform-api-openapi.yml
- filename: slay-money-polymarket-api-openapi.yml
  format: yaml
  label: Slay Money Polymarket API
  slug: slay-money-polymarket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slay-money/openapi/slay-money-polymarket-api-openapi.yml
- filename: slay-money-sign-in-api-openapi.yml
  format: yaml
  label: Slay Money Sign In API
  slug: slay-money-sign-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slay-money/openapi/slay-money-sign-in-api-openapi.yml
- filename: slay-money-social-api-openapi.yml
  format: yaml
  label: Slay Money Social API
  slug: slay-money-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slay-money/openapi/slay-money-social-api-openapi.yml
- filename: slay-money-trading-api-openapi.yml
  format: yaml
  label: Slay Money Trading API
  slug: slay-money-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slay-money/openapi/slay-money-trading-api-openapi.yml
- filename: slay-money-wallet-api-openapi.yml
  format: yaml
  label: Slay Money Wallet API
  slug: slay-money-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slay-money/openapi/slay-money-wallet-api-openapi.yml
- filename: slay-money-withdrawals-api-openapi.yml
  format: yaml
  label: Slay Money Withdrawals API
  slug: slay-money-withdrawals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slay-money/openapi/slay-money-withdrawals-api-openapi.yml
consequence_counts:
  physical: 13
  read: 42
  write: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Slay Money Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api-keys/webhooks/{id}/test
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /auth/start
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /card/order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /crossmint/webhook
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /swapped/url
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /swapped/webhook
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /trade/buy
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /trade/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /trade/order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /trade/sell
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /withdraw/addresses
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /withdraw/authorize
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /withdraw/quote
operation_count: 69
overview: 'Slay Money exposes 69 API operations that an AI agent could call, of which 27 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 42 read, 14 write, and 13 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Slay Money
provider_slug: slay-money
slug: slay-money-agentic-access
source_filename: slay-money-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: generated\nsource: openapi/slay-money-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 69\n  by_action_class:\n    acting: 27\n    connected: 42\n  by_consequence:\n    physical: 13\n    write: 14\n    read: 42\n  human_in_the_loop_required: 0\noperations:\n- path: /auth/start\n  method: post\n  operationId: startSignIn\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/upgrade\n  method: post\n  operationId:\
  \ upgradeSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/logout\n  method: post\n  operationId: logout\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/verify\n  method: post\n  operationId: verifySignIn\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/social\n\
  \  method: post\n  operationId: socialSignIn\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profile\n  method: post\n  operationId: createProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fills/sync\n  method: post\n  operationId: syncFills\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n   \
  \ subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profile/edit\n  method: post\n  operationId: editProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /profile/photo\n  method: post\n  operationId: uploadProfilePhoto\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /outcomes\n  method: get\n  operationId: outcomesById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /settled\n  method:\
  \ get\n  operationId: settledMarkets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wallets/magic\n  method: post\n  operationId: linkMagicWallet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /magic/token\n  method: get\n  operationId: getMagicToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deposits\n  method: get\n  operationId: listDeposits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /funding\n  method: get\n  operationId:\
  \ fundingOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deposit-networks\n  method: get\n  operationId: depositNetworks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /swapped/webhook\n  method: post\n  operationId: swappedWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi.json\n  method: get\n  operationId: openapi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /csp-report\n  method: post\n  operationId: cspReport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /withdraw/enabled\n  method: get\n  operationId: withdrawEnabled\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /withdraw/quote\n  method: post\n  operationId: withdrawQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /withdraw/authorize\n  method: post\n\
  \  operationId: withdrawAuthorize\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /withdraw/addresses\n  method: get\n  operationId: savedAddresses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /withdraw/addresses\n  method: post\n  operationId: rememberAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /withdrawals\n  method: get\n  operationId: listWithdrawals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /volumes\n  method: get\n  operationId: getVolumes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deposit-address/{network}\n  method: get\n  operationId: depositAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deposit-address/{network}/activity\n  method: get\n  operationId: depositActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /swapped/url\n  method: post\n  operationId: swappedUrl\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /swapped/orders/latest\n  method: get\n  operationId: latestSwappedOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /card/order\n  method: post\n  operationId: createCardOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /card/orders/{id}\n  method: get\n  operationId: getCardOrder\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /crossmint/webhook\n  method: post\n  operationId: crossmintWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /leaderboard\n  method: get\n  operationId: getLeaderboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /handles/{handle}\n  method: get\n  operationId: checkHandle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profiles/{handle}\n  method: get\n  operationId:\
  \ getProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /people\n  method: get\n  operationId: searchPeople\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /holders\n  method: get\n  operationId: marketHolders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profiles/{handle}/followers\n  method: get\n  operationId: listFollowers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profiles/{handle}/following\n  method: get\n  operationId: listFollowing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /follow/{handle}\n  method: post\n  operationId: follow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /follow/{handle}\n  method: delete\n  operationId: unfollow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oidc/.well-known/openid-configuration\n  method: get\n  operationId: oidcDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oidc/jwks.json\n  method: get\n\
  \  operationId: oidcJwks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/markets\n  method: get\n  operationId: dataMarkets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/book\n  method: get\n  operationId: dataBook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data/history\n  method: get\n  operationId: dataHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pm/markets\n  method: get\n  operationId: pmCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /pm/search\n  method: get\n  operationId: pmSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pm/browse\n  method: get\n  operationId: pmBrowse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pm/event\n  method: get\n  operationId: pmEvent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pm/open\n  method: get\n  operationId: pmOpenPrice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trade/buy\n  method: post\n  operationId: tradeBuy\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /trade/sell\n  method: post\n  operationId: tradeSell\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /trade/balance\n  method: get\n  operationId: tradeBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trade/order/{id}\n  method: get\n  operationId: tradeOrderStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /trade/find\n  method: get\n  operationId: tradeFind\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trade/quote\n  method: get\n  operationId: tradeQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trade/account\n  method: get\n  operationId: tradeAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trade/order\n  method: post\n  operationId: tradeOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /trade/cancel\n  method: post\n  operationId: tradeCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /trade/orders\n  method: get\n  operationId: tradeOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trade/stream\n  method: get\n  operationId: tradeStream\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-keys/webhooks\n  method: post\n  operationId: webhookCreate\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-keys/webhooks\n  method: get\n  operationId: webhookList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-keys/webhooks/{id}\n  method: delete\n  operationId: webhookDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-keys/webhooks/{id}/test\n  method: post\n  operationId: webhookTest\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-keys/webhooks/{id}/resume\n  method: post\n  operationId: webhookResume\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/slay-money/agentic-access/slay-money-agentic-access.yml
summary_line: 69 operations · 27 acting
tags:
- Company
- Prediction-Market
- Cryptocurrency
- Trading
---
