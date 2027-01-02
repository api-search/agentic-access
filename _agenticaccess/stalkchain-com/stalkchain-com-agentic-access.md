---
acting_count: 125
action_class_counts:
  acting: 125
  connected: 130
api_specs:
- filename: stalkchain-com-account-status-api-openapi.yml
  format: yaml
  label: StalkChain Account & status API
  slug: stalkchain-com-account-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-account-status-api-openapi.yml
- filename: stalkchain-com-agent-wallet-api-openapi.yml
  format: yaml
  label: StalkChain Agent wallet API
  slug: stalkchain-com-agent-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-agent-wallet-api-openapi.yml
- filename: stalkchain-com-alerts-api-openapi.yml
  format: yaml
  label: StalkChain Alerts API
  slug: stalkchain-com-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-alerts-api-openapi.yml
- filename: stalkchain-com-catalog-api-openapi.yml
  format: yaml
  label: StalkChain Catalog API
  slug: stalkchain-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-catalog-api-openapi.yml
- filename: stalkchain-com-cross-chain-api-openapi.yml
  format: yaml
  label: StalkChain Cross Chain API
  slug: stalkchain-com-cross-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-cross-chain-api-openapi.yml
- filename: stalkchain-com-defi-api-openapi.yml
  format: yaml
  label: StalkChain De Fi API
  slug: stalkchain-com-defi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-defi-api-openapi.yml
- filename: stalkchain-com-leaderboards-boards-api-openapi.yml
  format: yaml
  label: StalkChain Leaderboards & boards API
  slug: stalkchain-com-leaderboards-boards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-leaderboards-boards-api-openapi.yml
- filename: stalkchain-com-live-activity-api-openapi.yml
  format: yaml
  label: StalkChain Live activity API
  slug: stalkchain-com-live-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-live-activity-api-openapi.yml
- filename: stalkchain-com-me-api-openapi.yml
  format: yaml
  label: StalkChain Me API
  slug: stalkchain-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-me-api-openapi.yml
- filename: stalkchain-com-perps-api-openapi.yml
  format: yaml
  label: StalkChain Perps API
  slug: stalkchain-com-perps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-perps-api-openapi.yml
- filename: stalkchain-com-quote-api-openapi.yml
  format: yaml
  label: StalkChain Quote API
  slug: stalkchain-com-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-quote-api-openapi.yml
- filename: stalkchain-com-solana-on-chain-api-openapi.yml
  format: yaml
  label: StalkChain Solana on-chain API
  slug: stalkchain-com-solana-on-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-solana-on-chain-api-openapi.yml
- filename: stalkchain-com-stonkfun-launchpad-api-openapi.yml
  format: yaml
  label: StalkChain StonkFun launchpad API
  slug: stalkchain-com-stonkfun-launchpad-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-stonkfun-launchpad-api-openapi.yml
- filename: stalkchain-com-theses-api-openapi.yml
  format: yaml
  label: StalkChain Theses API
  slug: stalkchain-com-theses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-theses-api-openapi.yml
- filename: stalkchain-com-tokens-api-openapi.yml
  format: yaml
  label: StalkChain Tokens API
  slug: stalkchain-com-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-tokens-api-openapi.yml
- filename: stalkchain-com-tools-api-openapi.yml
  format: yaml
  label: StalkChain Tools API
  slug: stalkchain-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-tools-api-openapi.yml
- filename: stalkchain-com-traders-api-openapi.yml
  format: yaml
  label: StalkChain Traders API
  slug: stalkchain-com-traders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-traders-api-openapi.yml
- filename: stalkchain-com-trades-api-openapi.yml
  format: yaml
  label: StalkChain Trades API
  slug: stalkchain-com-trades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stalkchain-com/openapi/stalkchain-com-trades-api-openapi.yml
consequence_counts:
  physical: 14
  read: 130
  safety-critical: 1
  write: 110
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: StalkChain Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/tools/stalkchain_agent_order_place
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/tools/stalkchain_agent_order_cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/tools/stalkchain_agent_order_quote
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/tools/stalkchain_agent_order_status
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/tools/stalkchain_agent_orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/tools/stalkchain_fomo_trade_comments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/tools/stalkchain_fomo_trade_detail
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/tools/stalkchain_fomo_trader_spotlight
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/tools/stalkchain_perps_wallet
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/tools/stalkchain_solana_wallet_transfers
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/tools/stalkchain_token_deployer
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/tools/stalkchain_token_liquidity
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/tools/stalkchain_wallet_trades
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/tools/stalkchain_wallet_transfers
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/tools/stonk_launch_status
operation_count: 255
overview: 'StalkChain exposes 255 API operations that an AI agent could call, of which 125 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 130 read, 110 write, 14 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: StalkChain
provider_slug: stalkchain-com
slug: stalkchain-com-agentic-access
source_filename: stalkchain-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/stalkchain-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 255\n  by_action_class:\n    connected: 130\n    acting: 125\n  by_consequence:\n    read: 130\n    write: 110\n    physical: 14\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v1/tools\n  method: get\n  operationId: listTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/me\n  method: get\n  operationId: me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1/me/spend-cap\n  method: post\n  operationId: setSpendCap\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/catalog/search\n  method: get\n  operationId: catalogSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/quote\n  method: post\n  operationId: quote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_health\n  method: post\n  operationId: stalkchain_health\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_health\n  method: get\n  operationId: stalkchain_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stalkchain_fomo_wallet_owner\n  method: post\n  operationId: stalkchain_fomo_wallet_owner\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_fomo_wallet_owner\n  method: get\n  operationId: stalkchain_fomo_wallet_owner_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stalkchain_fomo_trader_wallets\n  method: post\n  operationId: stalkchain_fomo_trader_wallets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_fomo_trader_wallets\n  method: get\n  operationId: stalkchain_fomo_trader_wallets_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stalkchain_fomo_search\n  method: post\n  operationId: stalkchain_fomo_search\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_fomo_search\n  method: get\n  operationId: stalkchain_fomo_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stalkchain_fomo_resolve_trader\n  method: post\n  operationId: stalkchain_fomo_resolve_trader\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_fomo_resolve_trader\n  method: get\n  operationId: stalkchain_fomo_resolve_trader_get\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stalkchain_fomo_trader_positions\n  method: post\n  operationId: stalkchain_fomo_trader_positions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_fomo_trader_positions\n  method: get\n  operationId: stalkchain_fomo_trader_positions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stalkchain_fomo_trader_swaps\n  method: post\n  operationId: stalkchain_fomo_trader_swaps\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_fomo_trader_swaps\n  method: get\n  operationId: stalkchain_fomo_trader_swaps_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stalkchain_fomo_trader_balances\n  method: post\n  operationId: stalkchain_fomo_trader_balances\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_fomo_trader_balances\n  method: get\n  operationId: stalkchain_fomo_trader_balances_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stalkchain_fomo_trader_following\n  method: post\n  operationId: stalkchain_fomo_trader_following\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_fomo_trader_following\n  method: get\n  operationId: stalkchain_fomo_trader_following_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stalkchain_fomo_trader_followers\n  method: post\n  operationId: stalkchain_fomo_trader_followers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_fomo_trader_followers\n  method: get\n  operationId: stalkchain_fomo_trader_followers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stalkchain_fomo_trader_spotlight\n  method: post\n  operationId: stalkchain_fomo_trader_spotlight\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_fomo_trader_spotlight\n  method: get\n  operationId: stalkchain_fomo_trader_spotlight_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stalkchain_fomo_leaderboard\n  method: post\n  operationId: stalkchain_fomo_leaderboard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_fomo_leaderboard\n  method: get\n  operationId: stalkchain_fomo_leaderboard_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stalkchain_fomo_token_board\n  method: post\n  operationId: stalkchain_fomo_token_board\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_fomo_token_board\n  method: get\n  operationId: stalkchain_fomo_token_board_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stalkchain_fomo_token_holders\n  method: post\n  operationId: stalkchain_fomo_token_holders\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_fomo_token_holders\n  method: get\n  operationId: stalkchain_fomo_token_holders_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stalkchain_fomo_token_devs\n  method: post\n  operationId: stalkchain_fomo_token_devs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_fomo_token_devs\n  method: get\n  operationId: stalkchain_fomo_token_devs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stalkchain_fomo_token_stats\n  method: post\n  operationId: stalkchain_fomo_token_stats\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_fomo_token_stats\n  method: get\n  operationId: stalkchain_fomo_token_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stalkchain_fomo_token_warnings\n  method: post\n  operationId: stalkchain_fomo_token_warnings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_fomo_token_warnings\n  method: get\n  operationId: stalkchain_fomo_token_warnings_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stalkchain_fomo_token_candles\n  method: post\n  operationId: stalkchain_fomo_token_candles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_fomo_token_candles\n  method: get\n  operationId: stalkchain_fomo_token_candles_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stalkchain_fomo_coordinated_activity\n  method: post\n  operationId: stalkchain_fomo_coordinated_activity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_fomo_coordinated_activity\n  method: get\n  operationId: stalkchain_fomo_coordinated_activity_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stalkchain_fomo_theses_recent\n  method: post\n  operationId: stalkchain_fomo_theses_recent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_fomo_theses_recent\n  method: get\n  operationId: stalkchain_fomo_theses_recent_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/tools/stalkchain_fomo_theses_for_token\n  method: post\n  operationId: stalkchain_fomo_theses_for_token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_fomo_theses_for_token\n  method: get\n  operationId: stalkchain_fomo_theses_for_token_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stalkchain_fomo_theses_by_trader\n  method: post\n  operationId: stalkchain_fomo_theses_by_trader\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_fomo_theses_by_trader\n  method: get\n  operationId: stalkchain_fomo_theses_by_trader_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stalkchain_fomo_trade_detail\n  method: post\n  operationId: stalkchain_fomo_trade_detail\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_fomo_trade_detail\n  method: get\n  operationId: stalkchain_fomo_trade_detail_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stalkchain_fomo_trade_comments\n  method: post\n  operationId: stalkchain_fomo_trade_comments\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_fomo_trade_comments\n  method: get\n  operationId: stalkchain_fomo_trade_comments_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stalkchain_fomo_alerts\n  method: post\n  operationId: stalkchain_fomo_alerts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_fomo_alerts\n  method: get\n  operationId: stalkchain_fomo_alerts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stalkchain_fomo_watch_stream\n  method: post\n  operationId: stalkchain_fomo_watch_stream\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_fomo_watch_stream\n  method: get\n  operationId: stalkchain_fomo_watch_stream_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stalkchain_fomo_holder_quality\n  method: post\n  operationId: stalkchain_fomo_holder_quality\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_fomo_holder_quality\n  method: get\n  operationId: stalkchain_fomo_holder_quality_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stalkchain_fomo_kol_holders\n  method: post\n  operationId: stalkchain_fomo_kol_holders\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_fomo_kol_holders\n  method: get\n  operationId: stalkchain_fomo_kol_holders_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stalkchain_fomo_token_conviction\n  method: post\n  operationId: stalkchain_fomo_token_conviction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_fomo_token_conviction\n  method: get\n  operationId: stalkchain_fomo_token_conviction_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/tools/stalkchain_fomo_multi_trader_entries\n  method: post\n  operationId: stalkchain_fomo_multi_trader_entries\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_fomo_multi_trader_entries\n  method: get\n  operationId: stalkchain_fomo_multi_trader_entries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stalkchain_fomo_kol_sell_pressure\n  method: post\n  operationId: stalkchain_fomo_kol_sell_pressure\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_fomo_kol_sell_pressure\n  method: get\n  operationId: stalkchain_fomo_kol_sell_pressure_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stalkchain_fomo_analyze_token\n  method: post\n  operationId: stalkchain_fomo_analyze_token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_fomo_analyze_token\n  method: get\n  operationId: stalkchain_fomo_analyze_token_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/tools/stalkchain_fomo_trending_analysis\n  method: post\n  operationId: stalkchain_fomo_trending_analysis\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_fomo_trending_analysis\n  method: get\n  operationId: stalkchain_fomo_trending_analysis_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stalkchain_fomo_top_traders_for_tokens\n  method: post\n  operationId: stalkchain_fomo_top_traders_for_tokens\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_fomo_top_traders_for_tokens\n  method: get\n  operationId: stalkchain_fomo_top_traders_for_tokens_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stalkchain_fomo_token_launch_research\n  method: post\n  operationId: stalkchain_fomo_token_launch_research\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_fomo_token_launch_research\n  method: get\n  operationId: stalkchain_fomo_token_launch_research_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stalkchain_fomo_token_snapshot\n  method: post\n  operationId: stalkchain_fomo_token_snapshot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_fomo_token_snapshot\n  method: get\n  operationId: stalkchain_fomo_token_snapshot_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stalkchain_fomo_compare_snapshots\n  method: post\n  operationId: stalkchain_fomo_compare_snapshots\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_fomo_compare_snapshots\n  method: get\n  operationId: stalkchain_fomo_compare_snapshots_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stalkchain_fomo_trader_report\n  method: post\n  operationId: stalkchain_fomo_trader_report\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_fomo_trader_report\n  method: get\n  operationId: stalkchain_fomo_trader_report_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stalkchain_fomo_compare_traders\n  method: post\n  operationId: stalkchain_fomo_compare_traders\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stalkchain_fomo_compare_traders\n  method: get\n  operationId: stalkchain_fomo_compare_traders_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stonk_tokens\n  method: post\n  operationId: stonk_tokens\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stonk_tokens\n  method: get\n  operationId: stonk_tokens_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stonk_token\n  method: post\n  operationId: stonk_token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stonk_token\n  method: get\n  operationId: stonk_token_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stonk_token_burns\n  method: post\n  operationId: stonk_token_burns\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stonk_token_burns\n  method: get\n  operationId: stonk_token_burns_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stonk_token_rewards\n  method: post\n  operationId: stonk_token_rewards\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stonk_token_rewards\n  method: get\n  operationId: stonk_token_rewards_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stonk_token_airdrop\n  method: post\n  operationId: stonk_token_airdrop\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stonk_token_airdrop\n  method: get\n  operationId: stonk_token_airdrop_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stonk_token_fees\n  method: post\n  operationId: stonk_token_fees\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stonk_token_fees\n  method: get\n  operationId: stonk_token_fees_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stonk_token_backing\n  method: post\n  operationId: stonk_token_backing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stonk_token_backing\n  method: get\n  operationId: stonk_token_backing_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stonk_launches\n  method: post\n  operationId:\
  \ stonk_launches\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stonk_launches\n  method: get\n  operationId: stonk_launches_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stonk_launch_status\n  method: post\n  operationId: stonk_launch_status\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stonk_launch_status\n\
  \  method: get\n  operationId: stonk_launch_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/stonk_pairs\n  method: post\n  operationId: stonk_pairs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/stonk_pairs\n  method: get\n  operationId: stonk_pairs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated at 32 KB (77 KB total) ---\n# Full source: https://artifacts.apis.io/stalkchain-com/agentic-access/stalkchain-com-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/stalkchain-com/agentic-access/stalkchain-com-agentic-access.yml
summary_line: 255 operations · 125 acting · 1 human-in-the-loop
tags:
- Company
- Cryptocurrency
- Data
- Artificial Intelligence
- Blockchain
- Analytics
---
