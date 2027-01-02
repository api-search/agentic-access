---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 37
api_specs:
- filename: vybenetwork-com-markets-api-openapi.yml
  format: yaml
  label: Vybe Network Markets API
  slug: vybenetwork-com-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vybenetwork-com/openapi/vybenetwork-com-markets-api-openapi.yml
- filename: vybenetwork-com-oracle-pyth-api-openapi.yml
  format: yaml
  label: Vybe Network Oracle (Pyth) API
  slug: vybenetwork-com-oracle-pyth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vybenetwork-com/openapi/vybenetwork-com-oracle-pyth-api-openapi.yml
- filename: vybenetwork-com-programs-api-openapi.yml
  format: yaml
  label: Vybe Network Programs API
  slug: vybenetwork-com-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vybenetwork-com/openapi/vybenetwork-com-programs-api-openapi.yml
- filename: vybenetwork-com-reference-metadata-api-openapi.yml
  format: yaml
  label: Vybe Network Reference (Metadata) API
  slug: vybenetwork-com-reference-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vybenetwork-com/openapi/vybenetwork-com-reference-metadata-api-openapi.yml
- filename: vybenetwork-com-tokens-api-openapi.yml
  format: yaml
  label: Vybe Network Tokens API
  slug: vybenetwork-com-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vybenetwork-com/openapi/vybenetwork-com-tokens-api-openapi.yml
- filename: vybenetwork-com-trades-transfers-api-openapi.yml
  format: yaml
  label: Vybe Network Trades & Transfers API
  slug: vybenetwork-com-trades-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vybenetwork-com/openapi/vybenetwork-com-trades-transfers-api-openapi.yml
- filename: vybenetwork-com-trading-api-openapi.yml
  format: yaml
  label: Vybe Network Trading API
  slug: vybenetwork-com-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vybenetwork-com/openapi/vybenetwork-com-trading-api-openapi.yml
- filename: vybenetwork-com-utilities-api-openapi.yml
  format: yaml
  label: Vybe Network Utilities API
  slug: vybenetwork-com-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vybenetwork-com/openapi/vybenetwork-com-utilities-api-openapi.yml
- filename: vybenetwork-com-wallets-api-openapi.yml
  format: yaml
  label: Vybe Network Wallets API
  slug: vybenetwork-com-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vybenetwork-com/openapi/vybenetwork-com-wallets-api-openapi.yml
consequence_counts:
  physical: 1
  read: 37
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Vybe Network Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v4/wallets/util/withdraw-mev
operation_count: 43
overview: 'Vybe Network exposes 43 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 37 read, 5 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Vybe Network
provider_slug: vybenetwork-com
slug: vybenetwork-com-agentic-access
source_filename: vybenetwork-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/vybenetwork-com-solana-api-websocket-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 43\n  by_action_class:\n    connected: 37\n    acting: 6\n  by_consequence:\n    read: 37\n    write: 5\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v4/markets\n  method: get\n  operationId: get_markets_v4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/markets/{marketAddress}\n  method: get\n  operationId: get_market_v4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v4/markets/{marketAddress}/candles\n  method: get\n  operationId: get_market_filtered_ohlcv_v4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/oracle/pyth/pricefeeds\n  method: get\n  operationId: get_pyth_price_product_pairs_v4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/oracle/pyth/pricefeeds/{priceFeedAddress}/candles\n  method: get\n  operationId: get_pyth_price_ohlc_v4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/oracle/pyth/pricefeeds/{priceFeedAddress}/price\n  method: get\n  operationId: get_pyth_price_v4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /v4/oracle/pyth/pricefeeds/{priceFeedAddress}/price-ts\n  method: get\n  operationId: get_pyth_price_ts_v4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/oracle/pyth/products/{productAddress}\n  method: get\n  operationId: get_pyth_product_v4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/programs/labeled-program-accounts\n  method: get\n  operationId: get_known_program_accounts_v4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/reference/dexes\n  method: get\n  operationId: get_programs_v4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v4/reference/instruction-names\n  method: get\n  operationId: get_token_instruction_names_v4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/tokens\n  method: get\n  operationId: get_tokens_summary_v4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/tokens/{mintAddress}\n  method: get\n  operationId: get_token_details_v4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/tokens/{mintAddress}/candles\n  method: get\n  operationId: get_token_trade_ohlc_v4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/tokens/{mintAddress}/holders-count-ts\n\
  \  method: get\n  operationId: get_token_holders_time_series_v4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/tokens/{mintAddress}/liquidity\n  method: get\n  operationId: get_token_liquidity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/tokens/{mintAddress}/top-holders\n  method: get\n  operationId: get_top_holders_v4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/tokens/{mintAddress}/top-pnl-traders\n  method: get\n  operationId: get_top_pnl_traders_by_token_v4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/tokens/{mintAddress}/trade-volume-ts\n\
  \  method: get\n  operationId: get_trade_aggregated_timeseries_v4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/tokens/{mintAddress}/trader-activity\n  method: get\n  operationId: get_trades_tokens_activity_summary_v4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/trades\n  method: get\n  operationId: get_trade_data_program_v4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/trading/swap\n  method: post\n  operationId: do_swap_proxy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v4/trading/swap-quote\n  method: get\n  operationId: get_swap_quote_proxy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/transfers\n  method: get\n  operationId: get_token_transfers_v4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/wallets/batch/dust-accounts\n  method: post\n  operationId: get_dust_accounts_many_v4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/wallets/batch/empty-accounts\n  method: post\n  operationId: get_empty_accounts_many_v4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/wallets/batch/token-accounts-balance-ts\n\
  \  method: post\n  operationId: post_wallet_tokens_ts_raw_many_v4\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/wallets/batch/token-balances\n  method: post\n  operationId: post_wallet_tokens_many_v4\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/wallets/batch/token-balances-ts\n  method: post\n  operationId: post_wallet_tokens_ts_many_v4\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/wallets/labeled-accounts\n  method: get\n  operationId: get_known_accounts_v4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/wallets/top-traders\n  method: get\n  operationId: get_top_traders_v4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/wallets/util/close-token-accounts\n  method: post\n  operationId: close_token_accounts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/wallets/util/withdraw-mev\n  method: post\n  operationId:\
  \ withdraw_mev\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/wallets/{ownerAddress}/counterparties\n  method: get\n  operationId: get_wallet_counterparties_v4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/wallets/{ownerAddress}/defi-positions\n  method: get\n  operationId: get_defi_accounts_v4_proxy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/wallets/{ownerAddress}/dust-accounts\n  method: get\n  operationId: get_wallet_dust_accounts_v4\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/wallets/{ownerAddress}/empty-accounts\n  method: get\n  operationId: get_empty_accounts_v4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/wallets/{ownerAddress}/pnl\n  method: get\n  operationId: get_wallet_pnl_v4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/wallets/{ownerAddress}/pnl-ts\n  method: get\n  operationId: get_pnl_timeseries_v4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/wallets/{ownerAddress}/token-accounts-balance-ts\n  method: get\n  operationId: get_wallet_tokens_ts_raw_v4\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/wallets/{ownerAddress}/token-balance\n  method: get\n  operationId: get_wallet_tokens_v4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/wallets/{ownerAddress}/token-balance-ts\n  method: get\n  operationId: get_wallet_tokens_ts_v4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/wallets/{ownerAddress}/transfer-volume-usd\n  method: get\n  operationId: get_transfer_volume_usd_v4\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/vybenetwork-com/agentic-access/vybenetwork-com-agentic-access.yml
summary_line: 43 operations · 6 acting
tags:
- Solana
- Blockchain
- Data
- Finance
---
