---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 28
api_specs:
- filename: monerometrics-net-chain-api-openapi.yml
  format: yaml
  label: monerometrics-net Chain API
  slug: monerometrics-net-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monerometrics-net/openapi/monerometrics-net-chain-api-openapi.yml
- filename: monerometrics-net-mining-pools-api-openapi.yml
  format: yaml
  label: monerometrics-net Mining pools API
  slug: monerometrics-net-mining-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monerometrics-net/openapi/monerometrics-net-mining-pools-api-openapi.yml
- filename: monerometrics-net-network-api-openapi.yml
  format: yaml
  label: monerometrics-net Network API
  slug: monerometrics-net-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monerometrics-net/openapi/monerometrics-net-network-api-openapi.yml
- filename: monerometrics-net-price-and-haveno-api-openapi.yml
  format: yaml
  label: monerometrics-net Price and Haveno API
  slug: monerometrics-net-price-and-haveno-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monerometrics-net/openapi/monerometrics-net-price-and-haveno-api-openapi.yml
- filename: monerometrics-net-reorgs-and-orphans-api-openapi.yml
  format: yaml
  label: monerometrics-net Reorgs and orphans API
  slug: monerometrics-net-reorgs-and-orphans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monerometrics-net/openapi/monerometrics-net-reorgs-and-orphans-api-openapi.yml
- filename: monerometrics-net-service-api-openapi.yml
  format: yaml
  label: monerometrics-net Service API
  slug: monerometrics-net-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monerometrics-net/openapi/monerometrics-net-service-api-openapi.yml
consequence_counts:
  read: 28
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: monerometrics-net Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 29
overview: 'monerometrics-net exposes 29 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 28 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: monerometrics-net
provider_slug: monerometrics-net
slug: monerometrics-net-agentic-access
source_filename: monerometrics-net-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/monerometrics-net-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 29\n  by_action_class:\n    connected: 28\n    acting: 1\n  by_consequence:\n    read: 28\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /info\n  method: get\n  operationId: info_info_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /usage/external\n  method: get\n  operationId:\
  \ usage_external_usage_external_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chain/window\n  method: get\n  operationId: chain_window_chain_window_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reorgs\n  method: get\n  operationId: reorgs_reorgs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reorgs/stats\n  method: get\n  operationId: reorgs_stats_reorgs_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pools/distribution\n  method: get\n  operationId: pools_distribution_pools_distribution_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chain/block/{block_hash}\n  method: get\n  operationId: block_detail_chain_block__block_hash__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chain/search\n  method: post\n  operationId: chain_search_chain_search_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /chain/provenance\n  method: get\n  operationId: chain_provenance_chain_provenance_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /network/fees\n  method: get\n  operationId:\
  \ network_fees_network_fees_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /network/fees/history\n  method: get\n  operationId: network_fees_history_network_fees_history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /price\n  method: get\n  operationId: price_price_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /price/spread\n  method: get\n  operationId: price_spread_price_spread_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status\n  method: get\n  operationId: status_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /news\n  method: get\n  operationId: news_news_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /haveno/book\n  method: get\n  operationId: haveno_book_haveno_book_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /haveno/methods\n  method: get\n  operationId: haveno_methods_haveno_methods_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /haveno/liquidity\n  method: get\n  operationId: haveno_liquidity_haveno_liquidity_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /haveno/trades\n  method: get\n  operationId: haveno_trades_haveno_trades_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pools/latency\n  method: get\n  operationId: pools_latency_pools_latency_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pools/sources\n  method: get\n  operationId: pools_sources_pools_sources_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orphans/recent\n  method: get\n  operationId: orphans_recent_orphans_recent_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /network/info\n  method: get\n  operationId: network_info_network_info_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /network/hashrate\n  method: get\n  operationId: network_hashrate_network_hashrate_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /network/blocktime\n  method: get\n  operationId: network_blocktime_network_blocktime_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /network/mempool\n  method: get\n  operationId: network_mempool_network_mempool_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /network/emission\n  method: get\n  operationId: network_emission_network_emission_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /chain/fork-window\n  method: get\n  operationId: chain_fork_window_chain_fork_window_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/monerometrics-net/agentic-access/monerometrics-net-agentic-access.yml
summary_line: 29 operations · 1 acting
tags:
- Company
---
