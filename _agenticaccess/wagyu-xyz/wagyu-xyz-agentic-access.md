---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 21
api_specs:
- filename: wagyu-xyz-activity-api-openapi.yml
  format: yaml
  label: Wagyu Swap Activity API
  slug: wagyu-xyz-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagyu-xyz/openapi/wagyu-xyz-activity-api-openapi.yml
- filename: wagyu-xyz-bridge-api-openapi.yml
  format: yaml
  label: Wagyu Swap Bridge API
  slug: wagyu-xyz-bridge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagyu-xyz/openapi/wagyu-xyz-bridge-api-openapi.yml
- filename: wagyu-xyz-coinflip-api-openapi.yml
  format: yaml
  label: Wagyu Swap Coinflip API
  slug: wagyu-xyz-coinflip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagyu-xyz/openapi/wagyu-xyz-coinflip-api-openapi.yml
- filename: wagyu-xyz-config-api-openapi.yml
  format: yaml
  label: Wagyu Swap Config API
  slug: wagyu-xyz-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagyu-xyz/openapi/wagyu-xyz-config-api-openapi.yml
- filename: wagyu-xyz-orders-api-openapi.yml
  format: yaml
  label: Wagyu Swap Orders API
  slug: wagyu-xyz-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagyu-xyz/openapi/wagyu-xyz-orders-api-openapi.yml
- filename: wagyu-xyz-points-api-openapi.yml
  format: yaml
  label: Wagyu Swap Points API
  slug: wagyu-xyz-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagyu-xyz/openapi/wagyu-xyz-points-api-openapi.yml
- filename: wagyu-xyz-stats-api-openapi.yml
  format: yaml
  label: Wagyu Swap Stats API
  slug: wagyu-xyz-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagyu-xyz/openapi/wagyu-xyz-stats-api-openapi.yml
- filename: wagyu-xyz-swaps-api-openapi.yml
  format: yaml
  label: Wagyu Swap Swaps API
  slug: wagyu-xyz-swaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wagyu-xyz/openapi/wagyu-xyz-swaps-api-openapi.yml
consequence_counts:
  physical: 8
  read: 21
  safety-critical: 1
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Wagyu Swap Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v2/orders/{id}/deposit-wait/close
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/bridges
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/coinflips
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v2/orders/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v2/orders/{id}/payout-address
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v2/orders/{id}/refund-address
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v2/orders/{id}/review
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/swaps
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v2/swaps/{id}/coinflip
operation_count: 35
overview: 'Wagyu Swap exposes 35 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read, 5 write, 8 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Wagyu Swap
provider_slug: wagyu-xyz
slug: wagyu-xyz-agentic-access
source_filename: wagyu-xyz-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/wagyu-xyz-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 35\n  by_action_class:\n    connected: 21\n    acting: 14\n  by_consequence:\n    read: 21\n    write: 5\n    physical: 8\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v2/bridges/terms\n  method: get\n  operationId: getBridgeTerms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/swaps/terms\n  method: get\n  operationId: getSwapTerms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v2/notice\n  method: get\n  operationId: getSiteNotice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/nodes\n  method: get\n  operationId: listNodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/bridges/quote\n  method: get\n  operationId: quoteBridge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/swaps/assets\n  method: get\n  operationId: getSwapAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/swaps/assets/tokens\n  method: get\n  operationId: getSwapAssetTokens\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/swaps/quote\n  method: post\n  operationId: quoteSwap\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/swaps\n  method: post\n  operationId: createSwapOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/bridges\n  method: post\n  operationId: createBridgeOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/coinflips/{id}/bets\n  method: post\n  operationId: placeCoinflipBet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/coinflips/{id}/cashout\n  method: post\n  operationId: cashOutCoinflip\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/coinflips/{id}/presence\n  method: post\n  operationId:\
  \ coinflipPresence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/coinflips/{id}/reopen\n  method: post\n  operationId: reopenCoinflip\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/coinflips/recent\n  method: get\n  operationId: getRecentCoinflipRounds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coinflips/terms\n  method: get\n  operationId: getCoinflipTerms\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coinflips\n  method: post\n  operationId: createCoinflipOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/points/{address}\n  method: get\n  operationId: getPoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/points/leaderboard\n  method: get\n  operationId: getPointsLeaderboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/stats/daily\n  method: get\n\
  \  operationId: getProtocolStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/swaps/route-stats\n  method: get\n  operationId: getSwapRouteStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/recent-swaps\n  method: get\n  operationId: getRecentSwaps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/bridges/recent\n  method: get\n  operationId: getRecentBridgeOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/swaps/{id}\n  method: get\n  operationId: getSwapOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/swaps/{id}/fills\n  method: get\n  operationId: getSwapFills\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/coinflips/{id}\n  method: get\n  operationId: getCoinflipOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/orders/{id}\n  method: delete\n  operationId: deleteOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/swaps/{id}/coinflip\n  method: put\n  operationId: resolveCoinflip\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/bridges/{id}\n  method: get\n  operationId: getBridgeOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/orders\n  method: get\n  operationId: listSessionOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/orders/{id}/review\n  method: get\n  operationId: getOrderReview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/orders/{id}/review\n\
  \  method: put\n  operationId: submitOrderReview\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/orders/{id}/refund-address\n  method: put\n  operationId: submitRefundAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/orders/{id}/deposit-wait/close\n  method: post\n  operationId: continueOnArrivedDeposit\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v2/orders/{id}/payout-address\n  method: put\n  operationId: submitPayoutAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/wagyu-xyz/agentic-access/wagyu-xyz-agentic-access.yml
summary_line: 35 operations · 14 acting · 1 human-in-the-loop
tags:
- Finance
- Cryptocurrency
- Decentralized
- Swap
- Privacy
---
